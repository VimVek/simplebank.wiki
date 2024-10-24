Welcome to the simplebank wiki!
Object construction: During Inheritance when instance of  child class is created than:
1. Constructors will execute from base to child(base class is first constructed than the child class
2. Destructors will execute in reverse order i.e, from child to base class
3. Data member of base class become part of child object

Banking Application:
1. Manage accounts
2.Customers can perform common operations.
3. Represent account through Account class

#include <iostream>
#include <cmath>
#include <iomanip>

// Abstract base class (interface) for coordinate conversion
class ICoordinateConverter {
public:
    virtual void convertToDMS(double decimalDegree, int& degrees, int& minutes, double& seconds) = 0;
    virtual void printDMS(double decimalDegree, const std::string& directionPositive, const std::string& directionNegative) = 0;
    virtual ~ICoordinateConverter() {}  // Virtual destructor for proper cleanup
};

// Concrete class implementing the interface
class CoordinateConverter : public ICoordinateConverter {
public:
    // Implement the convertToDMS function
    void convertToDMS(double decimalDegree, int& degrees, int& minutes, double& seconds) override {
        degrees = static_cast<int>(decimalDegree);  // Get the integer part for degrees
        double fractionalPart = std::abs(decimalDegree - degrees);  // Get the fractional part

        minutes = static_cast<int>(fractionalPart * 60);  // Multiply by 60 to get minutes
        seconds = (fractionalPart * 60 - minutes) * 60;   // Multiply remainder by 60 to get seconds
    }

    // Implement the printDMS function
    void printDMS(double decimalDegree, const std::string& directionPositive, const std::string& directionNegative) override {
        int degrees, minutes;
        double seconds;

        convertToDMS(decimalDegree, degrees, minutes, seconds);

        // Determine direction
        std::string direction = (decimalDegree >= 0) ? directionPositive : directionNegative;

        // Display result in DMS format
        std::cout << std::abs(degrees) << "° " << minutes << "' " << std::fixed << std::setprecision(2) << seconds << "\" " << direction << std::endl;
    }
};

int main() {
    // Create a pointer to an ICoordinateConverter interface and assign a CoordinateConverter instance
    ICoordinateConverter* converter = new CoordinateConverter();

    // Input latitude and longitude in decimal degrees
    double latitude, longitude;

    std::cout << "Enter latitude in decimal degrees: ";
    std::cin >> latitude;
    std::cout << "Enter longitude in decimal degrees: ";
    std::cin >> longitude;

    std::cout << "Latitude: ";
    converter->printDMS(latitude, "N", "S");

    std::cout << "Longitude: ";
    converter->printDMS(longitude, "E", "W");

    // Clean up the dynamically allocated memory
    delete converter;

    return 0;
}
