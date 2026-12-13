#include <iostream>
#include <fstream>
#include <string>
#include <iomanip>
using namespace std;
const int GROUPS = 8;
string bloodGroups[GROUPS] = {
    "A+", "A-", "B+", "B-",
    "AB+", "AB-", "O+", "O-"
};
int stock[GROUPS] = {0};
int findGroup(string group) {
    for (int i = 0; i < GROUPS; i++) {
        if (bloodGroups[i] == group) {
            return i;
        }
    }
    return -1;
}
void loadStock() {
    ifstream file("stock.txt");
    if (file.is_open()) {
        for (int i = 0; i < GROUPS; i++) {
            file >> stock[i];
        }
        file.close();
    }
}
void saveStock() {
    ofstream file("stock.txt");
    for (int i = 0; i < GROUPS; i++) {
        file << stock[i] << endl;
    }
    file.close();
}
void addDonor() {
    string name, group, contact;
    cin.ignore();
    cout << "\nEnter Donor Name: ";
    getline(cin, name);
    cout << "Enter Blood Group: ";
    cin >> group;
    cout << "Enter Contact Number: ";
    cin >> contact;
    int index = findGroup(group);
    if (index == -1) {
        cout << "\nInvalid Blood Group!\n";
        return;
    }
    ofstream file("donors.txt", ios::app);
    file << name << "|" << group << "|"
         << contact << endl;
    file.close();
    int units;
    cout << "Enter donated units: ";
    cin >> units;
    if (units <= 0) {
        cout << "Invalid number of units!\n";
        return;
    }
    stock[index] += units;
    saveStock();
    cout << "\nDonor Added Successfully!\n";
}
void displayDonors() {
    ifstream file("donors.txt");
    string line;
    cout << "\n========== DONOR RECORDS ==========\n";
    if (!file.is_open()) {
        cout << "No donor records found.\n";
        return;
    }
    while (getline(file, line)) {
        cout << line << endl;
    }
    file.close();
}
void displayStock() {
    cout << "\n========== BLOOD STOCK ==========\n";
    cout << left << setw(15) << "Blood Group"
         << "Units Available\n";
    for (int i = 0; i < GROUPS; i++) {
        cout << left << setw(15)
             << bloodGroups[i]
             << stock[i] << endl;
    }
}
void searchBlood() {
    string group;
    cout << "\nEnter Blood Group to Search: ";
    cin >> group;
    int index = findGroup(group);
    if (index == -1) {
        cout << "Invalid Blood Group!\n";
        return;
    }
    cout << "\nBlood Group: " << group;
    cout << "\nAvailable Units: " << stock[index];
    if (stock[index] > 0) {
        cout << "\nStatus: Available\n";
    } else {
        cout << "\nStatus: Out of Stock\n";
    }
}
void issueBlood() {
    string patient, group;
    int units;
    cin.ignore();
    cout << "\nEnter Patient Name: ";
    getline(cin, patient);
    cout << "Enter Required Blood Group: ";
    cin >> group;
    int index = findGroup(group);
    if (index == -1) {
        cout << "Invalid Blood Group!\n";
        return;
    }
    cout << "Enter Units Required: ";
    cin >> units;
    if (units <= 0) {
        cout << "Invalid number of units!\n";
        return;
    }
    if (stock[index] < units) {
        cout << "\nInsufficient Blood Stock!\n";
        cout << "Available Units: "
             << stock[index] << endl;
        return;
    }
    stock[index] -= units;
    saveStock();
    ofstream file("issued.txt", ios::app);
    file << patient << "|"
         << group << "|"
         << units << endl;
    file.close();
    cout << "\nBlood Issued Successfully!\n";
}
int main() {
    loadStock();
    int choice;
    do {
        cout << "\n\n";
        cout << "====================================\n";
        cout << "       BLOOD MANAGEMENT SYSTEM      \n";
        cout << "====================================\n";
        cout << "1. Add Donor Details\n";
        cout << "2. Display All Donors\n";
        cout << "3. Display Blood Stock\n";
        cout << "4. Search Available Blood\n";
        cout << "5. Issue Blood to Patient\n";
        cout << "6. Exit\n";
        cout << "====================================\n";
        cout << "Enter Your Choice: ";
        cin >> choice;
        switch (choice) {
            case 1:
                addDonor();
                break;
            case 2:
                displayDonors();
                break;
            case 3:
                displayStock();
                break;
            case 4:
                searchBlood();
                break;
            case 5:
                issueBlood();
                break;
            case 6:
                cout << "\nThank You for Using "
                     << "Blood Management System!\n";
                break;
            default:
                cout << "\nInvalid Choice! Try Again.\n";
        }
    } while (choice != 6);
    return 0;
}
