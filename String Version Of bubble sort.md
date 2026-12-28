	#include <iostream>
	#include <stdio.h>
	#include <string>
	using namespace std;
	//String Version Of bubble sort
	int main(void)
	{
    string s_array[3] = {};
    cout << "Please Enter Three Strings (divided by blank) : ";
    cin >> s_array[0] >> s_array[1] >> s_array[2];
    for (int i = 0;i < 2;i++) {
        for (int j = 0;j < 2 - i;j++) {
            if (s_array[j] > s_array[j + 1]) {
                string temp = s_array[j];
                s_array[j] = s_array[j + 1];
                s_array[j + 1] = temp;
            }
        }
    }
    //output strings sorted in ascending order
    cout <<"strings sorted in ascending order : " 
         << s_array[0] <<" , " << s_array[1] <<" , " << s_array[2] << "\n";
    
    return 0;
	}