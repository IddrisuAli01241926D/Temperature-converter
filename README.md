# Temperature-converter
Temperature converter
#include <iostream>
using namespace std;

int main() {
    // 1. Ask the user to input a temperature in Celsius.
    double celsius;
    cout << "Enter temperature in Celsius: ";
    cin >> celsius;

    // 2. Convert it to Fahrenheit using the formula: F = (C × 1.8) + 32.
    double fahrenheit = (celsius * 1.8) + 32;

    // 3. Output the result.
    cout << celsius << "°C is " << fahrenheit << "°F" << endl;

    // 4. Bonus: check temperature conditions.
    if (celsius < 0) {
        cout << "Freezing!" << endl;
    } else if (celsius > 30) {
        cout << "Hot!" << endl;
    }

    return 0;
}
