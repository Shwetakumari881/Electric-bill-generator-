# Electricity-bill-generator-
Calculate an electricity bill using the number of units consumed and sample rates.

#include <iostream>
using namespace std;

int main() {
    int units;
    float bill;

    cout << "ELECTRICITY BILL GENERATOR\n";

    cout << "Enter electricity units: ";
    cin >> units;

    if (units < 0) {
        cout << "Invalid units!";
        return 0;
    }

    if (units <= 100)
        bill = units * 3;
    else if (units <= 200)
        bill = 100 * 3 + (units - 100) * 5;
    else
        bill = 100 * 3 + 100 * 5 + (units - 200) * 7;

    cout << "\nElectricity Units: " << units;
    cout << "\nTotal Bill: Rs. " << bill;

    return 0;
}
