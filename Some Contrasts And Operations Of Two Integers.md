
	#include <iostream>
	#include <stdio.h>
	#include <math.h>
	using namespace std;
	//the bigger one , smaller one , sum , difference , product , ratio of two integers
	int main(void)
	{
    int val1, val2;
    cout << "Please Enter Two Integers : ";
    cin >> val1 >> val2;
    cout << "the bigger one is : " << max(val1, val2) << "\n"
        << "the smaller one is : " << min(val1, val2) << "\n"
        << "their sum is : " << val1 + val2 << "\n"
        << "their difference is : " << val1 - val2 << "\n"
        << "their product is : " << val1 * val2 << "\n"
        << "their ratio is : " << (double)val1 / val2 << "\n";

    return 0;
	}