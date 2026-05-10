# Destructor-in-C-
This C++ code for beginners that start to learn C++ language . In this code we use Two function that is opposite to each other Constructor and Destructor . 
COde is Here:
#include <iostream>
using namespace std;
class Car {
public:
    Car() {
        cout << "Car created" << endl;
    }

    ~Car() {
        cout << "Car destroyed" << endl;
    }
};
int main() {
    Car myCar;

    return 0;
}
