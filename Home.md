Welcome to the simplebank wiki!
Object construction: During Inheritance when instance of  child class is created than:
1. Constructors will execute from base to child(base class is first constructed than the child class
2. Destructors will execute in reverse order i.e, from child to base class
3. Data member of base class become part of child object

Banking Application:
1. Manage accounts
2.Customers can perform common operations.
3. Represent account through Account class


Project Structure:
Coordinate.h - Base class declaration.
DecimalDegree.h - Derived class for Decimal Degrees.
DMS.h - Derived class for Degrees Minutes Seconds.
Coordinate.cpp - Base class implementation (if needed).
DecimalDegree.cpp - Implementation of the DecimalDegree class.
DMS.cpp - Implementation of the DMS class.
main.cpp - Main driver file.

#ifndef COORDINATE_H
#define COORDINATE_H

// Abstract base class for coordinates
class Coordinate {
public:
    virtual void input() = 0;  // Pure virtual function for input
    virtual void toDecimal() = 0;  // Pure virtual function to convert to decimal
    virtual void toDMS() = 0;  // Pure virtual function to convert to DMS
    virtual ~Coordinate() {}  // Virtual destructor for cleanup
};

#endif // COORDINATE_H

#ifndef DECIMALDEGREE_H
#define DECIMALDEGREE_H

#include "Coordinate.h"

// Derived class for decimal degrees
class DecimalDegree : public Coordinate {
private:
    double latitude, longitude;
public:
    void input() override;
    void toDMS() override;
    void toDecimal() override;
    void convertToDMS(double decimalDegree, const std::string& directionPositive, const std::string& directionNegative);
};

#endif // DECIMALDEGREE_H

#ifndef DMS_H
#define DMS_H

#include "Coordinate.h"
#include <string>

// Derived class for DMS coordinates
class DMS : public Coordinate {
private:
    int latDegrees, latMinutes, longDegrees, longMinutes;
    double latSeconds, longSeconds;
    std::string latDirection, longDirection;
public:
    void input() override;
    void toDecimal() override;
    void toDMS() override;
    double DMS_to_decimal(int degrees, int minutes, double seconds, const std::string& direction);
};

#endif // DMS_H

#include "DecimalDegree.h"
#include <iostream>
#include <cmath>

// Input function for decimal degrees
void DecimalDegree::input() {
    std::cout << "Enter latitude in decimal degrees: ";
    std::cin >> latitude;
    std::cout << "Enter longitude in decimal degrees: ";
    std::cin >> longitude;
}

// Convert to DMS and print
void DecimalDegree::toDMS() {
    std::cout << "Latitude (DMS): ";
    convertToDMS(latitude, "N", "S");
    std::cout << "Longitude (DMS): ";
    convertToDMS(longitude, "E", "W");
}

// Print in decimal (no conversion needed)
void DecimalDegree::toDecimal() {
    std::cout << "Latitude (Decimal): " << latitude << std::endl;
    std::cout << "Longitude (Decimal): " << longitude << std::endl;
}

// Helper function to convert decimal to DMS format
void DecimalDegree::convertToDMS(double decimalDegree, const std::string& directionPositive, const std::string& directionNegative) {
    int degrees = static_cast<int>(decimalDegree);  // Integer part
    double fractionalPart = std::abs(decimalDegree - degrees);
    int minutes = static_cast<int>(fractionalPart * 60);  // Minutes
    double seconds = (fractionalPart * 60 - minutes) * 60;  // Seconds

    std::string direction = (decimalDegree >= 0) ? directionPositive : directionNegative;

    std::cout << std::abs(degrees) << "° " << minutes << "' " << seconds << "\" " << direction << std::endl;
}

#include "DMS.h"
#include <iostream>
#include <cmath>

// Input function for DMS values
void DMS::input() {
    std::cout << "Enter latitude (degrees minutes seconds direction [N/S]): ";
    std::cin >> latDegrees >> latMinutes >> latSeconds >> latDirection;
    std::cout << "Enter longitude (degrees minutes seconds direction [E/W]): ";
    std::cin >> longDegrees >> longMinutes >> longSeconds >> longDirection;
}

// Convert DMS to decimal and print
void DMS::toDecimal() {
    double decimalLat = DMS_to_decimal(latDegrees, latMinutes, latSeconds, latDirection);
    double decimalLong = DMS_to_decimal(longDegrees, longMinutes, longSeconds, longDirection);

    std::cout << "Latitude (Decimal): " << decimalLat << std::endl;
    std::cout << "Longitude (Decimal): " << decimalLong << std::endl;
}

// Print DMS format (no conversion needed)
void DMS::toDMS() {
    std::cout << "Latitude (DMS): " << latDegrees << "° " << latMinutes << "' " << latSeconds << "\" " << latDirection << std::endl;
    std::cout << "Longitude (DMS): " << longDegrees << "° " << longMinutes << "' " << longSeconds << "\" " << longDirection << std::endl;
}

// Helper function to convert DMS to decimal degrees
double DMS::DMS_to_decimal(int degrees, int minutes, double seconds, const std::string& direction) {
    double decimal = std::abs(degrees) + (minutes / 60.0) + (seconds / 3600.0);
    if (direction == "S" || direction == "W") {
        decimal = -decimal;
    }
    return decimal;
}

#include <iostream>
#include "Coordinate.h"
#include "DecimalDegree.h"
#include "DMS.h"

int main() {
    Coordinate* coordinate = nullptr;
    int choice;

    std::cout << "Choose input format: " << std::endl;
    std::cout << "1. Decimal Degrees" << std::endl;
    std::cout << "2. Degrees Minutes Seconds (DMS)" << std::endl;
    std::cin >> choice;

    if (choice == 1) {
        coordinate = new DecimalDegree();  // Create DecimalDegree object
    } else if (choice == 2) {
        coordinate = new DMS();  // Create DMS object
    } else {
        std::cout << "Invalid choice." << std::endl;
        return 1;
    }

    // Input the values
    coordinate->input();

    // Convert to the desired output format
    int convertChoice;
    std::cout << "Convert to: " << std::endl;
    std::cout << "1. Decimal Degrees" << std::endl;
    std::cout << "2. Degrees Minutes Seconds (DMS)" << std::endl;
    std::cin >> convertChoice;

    if (convertChoice == 1) {
        coordinate->toDecimal();
    } else if (convertChoice == 2) {
        coordinate->toDMS();
    } else {
        std::cout << "Invalid conversion choice." << std::endl;
    }

    // Clean up dynamically allocated memory
    delete coordinate;

    return 0;
}
