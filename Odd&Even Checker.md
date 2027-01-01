
	#include <iostream>
	#include <stdio.h>
	#include <string>
	using namespace std;
	//Odd/Even Checker
	int main(void)
	{
	    int value;
	    cout << "Please enter an integer : ";
	    cin >> value;
		if (value % 2 == 0)      cout << "The value " << value << " is an even number"<<endl;
	    else    cout << "The value " << value << " is an odd number"<<endl;
    
	    return 0;
	}