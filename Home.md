#pragma once
#include <string>
#include <regex>
#include <iostream>

class Location {
public:
    Location() = default;
    virtual ~Location() = default;

    // Factory method to create Location instances based on the input format
    static Location* create(const std::string& lat, const std::string& lon);
    
    // Method to perform conversion, calls the protected convert() method
    void performConversion() { convert(); }

protected:
    enum LocationType {
        DegreeDecimal = 1,
        DMS = 2
    } input_type = DegreeDecimal;

    // Pure virtual function for conversion to be defined in derived classes
    virtual void convert() = 0;

    // Static function to check the input format
    static void checkInputFormat(const std::string& lat, const std::string& lon);
};


#include "location.h"
#include "locationDd.h"
#include "locationDms.h"

// Create method to determine the format and instantiate the appropriate class
Location* Location::create(const std::string& lat, const std::string& lon) {
    checkInputFormat(lat, lon); // Validate input format

    // Determine if the input is in Decimal Degrees or DMS format
    if (std::regex_match(lat, std::regex("^-?\\d+\\.\\d+$")) && std::regex_match(lon, std::regex("^-?\\d+\\.\\d+$"))) {
        return new LocationDD(lat, lon); // Decimal Degrees format
    } else {
        return new LocationDMS(lat, lon); // DMS format
    }
}

// Check the input format and throw an exception if invalid
void Location::checkInputFormat(const std::string& lat, const std::string& lon) {
    std::regex ddPattern("^-?\\d+\\.\\d+$"); // Regex for Decimal Degrees
    std::regex dmsPattern(R"(^\d+°\d+'\d+(\.\d+)?\"[NSEW]$)"); // Regex for DMS

    if (!(std::regex_match(lat, ddPattern) || std::regex_match(lat, dmsPattern)) || 
        !(std::regex_match(lon, ddPattern) || std::regex_match(lon, dmsPattern))) {
        throw std::invalid_argument("Invalid latitude or longitude format.");
    }
}


#pragma once
#include "location.h"

class LocationDD : public Location {
public:
    LocationDD(const std::string& lat, const std::string& lon);
    void convert() override;

private:
    std::string latitude;
    std::string longitude;
    std::string decimalToDMS(double decimal, const std::string& positive, const std::string& negative);
};


#include "locationDd.h"
#include <iostream>
#include <cmath>

LocationDD::LocationDD(const std::string& lat, const std::string& lon) : latitude(lat), longitude(lon) {}

void LocationDD::convert() {
    std::cout << "Converting Decimal Degrees to DMS..." << std::endl;

    std::string latDMS = decimalToDMS(std::stod(latitude), "N", "S");
    std::string lonDMS = decimalToDMS(std::stod(longitude), "E", "W");

    std::cout << "Converted Latitude: " << latDMS << "\n";
    std::cout << "Converted Longitude: " << lonDMS << "\n";
}

std::string LocationDD::decimalToDMS(double decimal, const std::string& positive, const std::string& negative) {
    int degrees = static_cast<int>(decimal);
    double fractionalPart = std::abs(decimal - degrees);
    int minutes = static_cast<int>(fractionalPart * 60);
    double seconds = (fractionalPart * 60 - minutes) * 60;

    std::string dStr = std::to_string(std::abs(degrees)) + "° ";
    std::string mStr = std::to_string(minutes) + "' ";
    std::string sStr = std::to_string(seconds) + "\" ";

    std::string direction = (decimal >= 0) ? positive : negative;
    return dStr + mStr + sStr + direction;
}


#pragma once
#include "location.h"

class LocationDMS : public Location {
public:
    LocationDMS(const std::string& lat, const std::string& lon);
    void convert() override;

private:
    std::string latitude;
    std::string longitude;
    double dmsToDecimal(const std::string& dms);
};

#include "locationDms.h"
#include <iostream>
#include <sstream>
#include <cmath>

LocationDMS::LocationDMS(const std::string& lat, const std::string& lon) : latitude(lat), longitude(lon) {}

void LocationDMS::convert() {
    std::cout << "Converting DMS to Decimal Degrees..." << std::endl;

    double latDecimal = dmsToDecimal(latitude);
    double lonDecimal = dmsToDecimal(longitude);

    std::cout << "Converted Latitude: " << latDecimal << "\n";
    std::cout << "Converted Longitude: " << lonDecimal << "\n";
}

double LocationDMS::dmsToDecimal(const std::string& dms) {
 int degrees = 0, minutes = 0;
    double seconds = 0.0;
    char direction;

    // Using string literals for special characters
    std::string degSymbol = "°";
    std::string minSymbol = "'";
    std::string secSymbol = "\"";

    // Find the position of degrees, minutes, seconds, and direction
    size_t degPos = dms.find(degSymbol);
    size_t minPos = dms.find(minSymbol, degPos);
    size_t secPos = dms.find(secSymbol, minPos);
    size_t dirPos = dms.find_last_of("NSEW");

    if (degPos != std::string::npos) {
        degrees = std::stoi(dms.substr(0, degPos));
    }
    if (minPos != std::string::npos) {
        minutes = std::stoi(dms.substr(degPos + 1, minPos - degPos - 1));
    }
    if (secPos != std::string::npos) {
        seconds = std::stod(dms.substr(minPos + 1, secPos - minPos - 1));
    }
    if (dirPos != std::string::npos) {
        direction = dms[dirPos];  // Get the direction character
    }


    // Calculate the decimal value
    double decimal = degrees + (minutes / 60.0) + (seconds / 3600.0);

    // Negate if the direction is South or West
    if (direction == 'S' || direction == 'W') {
        decimal = -decimal;
    }

    return decimal;
}


#include "location.h"
#include <iostream>

int main(int argc, char* argv[]) {
    if (argc != 3) {
        std::cerr << "Usage: " << argv[0] << " <latitude> <longitude>" << std::endl;
        return 1;
    }

    std::string latitude = argv[1];
    std::string longitude = argv[2];

    try {
        Location* location = Location::create(latitude, longitude);
        location->performConversion(); // Perform conversion based on the derived type
        delete location; // Clean up dynamically allocated memory
    } catch (const std::invalid_argument& e) {
        std::cerr << "Error: " << e.what() << std::endl;
        return 1;
    }

    return 0;
}