
	#include <iostream>
	#include <string>
	using namespace std;
	//translate mile into kilometers
	int main(void)
	{
    double mile;
    cout << "please enter the Mileage：";
    cin >> mile;
    cout << mile << " mile is equal to " << 1.609 * mile << " kilometers";
    return 0;

    }