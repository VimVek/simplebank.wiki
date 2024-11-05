\
```cpp
#ifndef SOCKET_H
#define SOCKET_H
#include <string>
#include <netinet/in.h>
#include <mavlink.h> // MAVLink header from c_library_v2
class Socket {
protected:
    int sockfd;
    struct sockaddr_in addr;
    std::string signing_key;
    void signMessage(mavlink_message_t &message);
public:
    Socket(const std::string &ip, int port, const std::string &key);
    virtual ~Socket();

    virtual void connectSocket() = 0;

    int getSocket() const { return sockfd; }
    const sockaddr_in& getAddress() const { return addr; }
};
#endif
//socket.cpp
#include "Socket.h"
#include <arpa/inet.h>
#include <unistd.h>
#include <iostream>

Socket::Socket(const std::string &ip, int port, const std::string &key) : signing_key(key) {
    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0) {
        std::cerr << "Failed to create socket." << std::endl;
        exit(EXIT_FAILURE);
    }

    addr.sin_family = AF_INET;
    addr.sin_port = htons(port);
    inet_pton(AF_INET, ip.c_str(), &addr.sin_addr);
}

Socket::~Socket() {
    close(sockfd);
}

void Socket::signMessage(mavlink_message_t &message) {
    message.signature[0] = signing_key[0];
    std::cout << "Message signed." << std::endl;
}
//Sender.h
#ifndef SENDER_H
#define SENDER_H

#include "Socket.h"

class Sender : public Socket {
public:
    Sender(const std::string &ip, int port, const std::string &key);
    void connectSocket() override;
    void sendMessage(const mavlink_message_t &message);
};

#endif // SENDER_H
//sender.cpp
#include "Sender.h"
#include <iostream>

Sender::Sender(const std::string &ip, int port, const std::string &key) : Socket(ip, port, key) {}

void Sender::connectSocket() {
    std::cout << "Sender connected to socket." << std::endl;
}

void Sender::sendMessage(const mavlink_message_t &message) {
    mavlink_message_t signed_message = message;
    signMessage(signed_message);

    uint8_t buffer[MAVLINK_MAX_PACKET_LEN];
    int len = mavlink_msg_to_send_buffer(buffer, &signed_message);

    if (sendto(sockfd, buffer, len, 0, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
        std::cerr << "Failed to send message." << std::endl;
    } else {
        std::cout << "Message sent." << std::endl;
    }
}
//receiver.h
#ifndef RECEIVER_H
#define RECEIVER_H

#include "Socket.h"

class Receiver : public Socket {
public:
    Receiver(const std::string &ip, int port, const std::string &key);
    void connectSocket() override;
    void receiveMessage();
};

#endif // RECEIVER_H
//reciver.cpp
#include "Receiver.h"
#include <iostream>

Receiver::Receiver(const std::string &ip, int port, const std::string &key) : Socket(ip, port, key) {}

void Receiver::connectSocket() {
    if (bind(sockfd, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
        std::cerr << "Failed to bind socket." << std::endl;
        exit(EXIT_FAILURE);
    }
    std::cout << "Receiver connected and bound to socket." << std::endl;
}

void Receiver::receiveMessage() {
    uint8_t buffer[MAVLINK_MAX_PACKET_LEN];
    socklen_t addrlen = sizeof(addr);
    int len = recvfrom(sockfd, buffer, sizeof(buffer), 0, (struct sockaddr*)&addr, &addrlen);

    if (len < 0) {
        std::cerr << "Failed to receive message." << std::endl;
    } else {
        mavlink_message_t message;
        mavlink_status_t status;

        if (mavlink_parse_char(MAVLINK_COMM_0, buffer[0], &message, &status)) {
            std::cout << "Message received with ID: " << message.msgid << std::endl;
        }
    }
}
//main.cpp
#include "Sender.h"
#include "Receiver.h"

int main() {
    std::string ip = "127.0.0.1";
    int port = 14550;
    std::string signing_key = "example_key";

    Sender sender(ip, port, signing_key);
    Receiver receiver(ip, port, signing_key);

    sender.connectSocket();
    receiver.connectSocket();

    mavlink_message_t message;
    mavlink_msg_heartbeat_pack(1, 200, &message, MAV_TYPE_QUADROTOR, MAV_AUTOPILOT_GENERIC, MAV_MODE_GUIDED_ARMED, 0, MAV_STATE_ACTIVE);

    sender.sendMessage(message);
    receiver.receiveMessage();

    return 0;
}
```