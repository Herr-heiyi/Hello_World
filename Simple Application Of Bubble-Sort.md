	#include <iostream>
	#include <stdio.h>
	#include <math.h>
	using namespace std;
	//One Simple Application Of Bubble-Sort
	int main(void)
	{
    int value_array[3] = {};
    cout << "Please Enter Three Integers (Divided by blank) : ";
    cin >> value_array[0] >> value_array[1] >> value_array[2];
    //using bubble-sort to sort these integers in ascending order
    for (int i = 0;i < 2;i++) {
        for (int j = 0;j < 2 - i;j++) {
            if (value_array[j] > value_array[j + 1]) {
                int temp = value_array[j];
                value_array[j] = value_array[j + 1];
                value_array[j + 1] = temp;
            }
        }
    }
    //output sorted integers
    cout << "Integers sorted in ascending order : "
        << value_array[0] << " , " << value_array[1] << " , " << value_array[2] << "\n";

    return 0;
	}