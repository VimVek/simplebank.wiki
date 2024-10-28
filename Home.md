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


#pragma once
#include <string>

class Location {
protected:
    std::string latitude;
    std::string longitude;
    Location(const std::string& lat, const std::string& lon) : latitude(lat), longitude(lon) {}
public:
    virtual void input() = 0;      
    virtual void convert() = 0;   
    virtual ~Location(){};
};


#pragma once
#include "location.h"

class LocationDD : public Location {
private:
    std::string decimalToDMS(double decimal, const std::string& positive, const std::string& negative);
public:
    LocationDD(const std::string& lat, const std::string& lon);
    void input() override;
    void convert() override;
};

#include "locationDd.h"
#include <iostream>
#include <cmath>
#include <sstream>

LocationDD::LocationDD(const std::string& lat, const std::string& lon) : Location(lat, lon) {}

void LocationDD::input() {
    std::cout << "Input is in Decimal Degrees format: " << latitude << ", " << longitude << std::endl;
}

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
private:
    double dmsToDecimal(const std::string& dms);
public:
    LocationDMS(const std::string& lat, const std::string& lon);
    void input() override;
    void convert() override;
};

#include "locationDms.h"
#include <iostream>
#include <sstream>
#include <cmath>

LocationDMS::LocationDMS(const std::string& lat, const std::string& lon) : Location(lat, lon) {}

void LocationDMS::input() {
    std::cout << "Input is in DMS format: " << latitude << ", " << longitude << std::endl;
}

void LocationDMS::convert() {
    std::cout << "Converting DMS to Decimal Degrees..." << std::endl;

    double latDecimal = dmsToDecimal(latitude);
    double lonDecimal = dmsToDecimal(longitude);

    std::cout << "Converted Latitude: " << latDecimal << "\n";
    std::cout << "Converted Longitude: " << lonDecimal << "\n";
}

double LocationDMS::dmsToDecimal(const std::string& dms) {
    int degrees, minutes;
    double seconds;
    char direction;

    std::istringstream iss(dms);
    iss >> degrees >> direction >> minutes >> direction >> seconds >> direction;

    double decimal = degrees + (minutes / 60.0) + (seconds / 3600.0);
    if (direction == 'S' || direction == 'W') {
        decimal = -decimal;
    }

    return decimal;
}

#include <iostream>
#include <string>
#include "locationDms.h"
#include "locationDd.h"

Location* detectFormat(const std::string& lat, const std::string& lon) {
    if (lat.find("deg") != std::string::npos || lon.find("deg") != std::string::npos) {
        return new LocationDMS(lat, lon);
    }
    return new LocationDD(lat, lon);
}

int main(int argc, char* argv[]) {
    if (argc != 3) {
        std::cerr << "Usage: " << argv[0] << " <latitude> <longitude>" << std::endl;
        return 1;
    }

    std::string latitude = argv[1];
    std::string longitude = argv[2];

    Location* location = detectFormat(latitude, longitude);

    location->input();
    location->convert();

    delete location;
    return 0;
}












bool isWithinRange(double value, bool isLatitude) {
    return isLatitude ? (value >= -90.0 && value <= 90.0) : (value >= -180.0 && value <= 180.0);
}

// Updated detectFormat function with format detection and range validation
Location* detectFormat(const std::string& lat, const std::string& lon) {
    // Regular expression to match DMS format (e.g., "12° 34' 56.7\" N")
    std::regex dmsRegex(R"(\d+°\s*\d+'\s*\d+(\.\d+)?\"\s*[NSWE]?)");
    
    bool isLatDMS = std::regex_match(lat, dmsRegex);
    bool isLonDMS = std::regex_match(lon, dmsRegex);

    if (isLatDMS && isLonDMS) {
        // If DMS format, parse to decimal for validation
        LocationDMS latDMS(lat, lon);
        double latDecimal = latDMS.dmsToDecimal(lat);
        double lonDecimal = latDMS.dmsToDecimal(lon);

        if (!isWithinRange(latDecimal, true) || !isWithinRange(lonDecimal, false)) {
            std::cerr << "Error: Latitude must be between -90° and +90°; Longitude must be between -180° and +180°." << std::endl;
            exit(1);
        }
        
        return new LocationDMS(lat, lon);
    }

    try {
        // Convert strings to decimal values to validate the range
        double latDecimal = std::stod(lat);
        double lonDecimal = std::stod(lon);

        if (!isWithinRange(latDecimal, true) || !isWithinRange(lonDecimal, false)) {
            std::cerr << "Error: Latitude must be between -90 and +90 degrees; Longitude must be between -180 and +180 degrees." << std::endl;
            exit(1);
        }

        return new LocationDD(lat, lon);
    } catch (...) {
        std::cerr << "Error: Invalid input format. Provide latitude and longitude in either decimal or DMS format." << std::endl;
        exit(1);
    }
}