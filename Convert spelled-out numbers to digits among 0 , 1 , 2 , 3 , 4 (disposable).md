
	#include <iostream>
	#include <stdio.h>
	#include <string>
	#include <algorithm>		//function transform in <algorithm>
	#include <cctype>				//function tolower and so on in <cctype>		
	using namespace std;
	void string_transform();
	//Convert spelled-out numbers to digits (0 , 1 , 2 , 3 , 4)
	int main(void) {
	string s;
	cout << "Please spell out your chosen number (between zero and four) : ";
	cin >> s;
	//Transform string to lower
	transform(
		s.begin(), s.end(), s.begin(), [](unsigned char c) {
			return static_cast<char>(tolower(c));
		}
	);
	//Use lower string to figure out the number the user has chosen
	if (s == "zero")		cout << "the number is 0" << endl;
	else if (s == "one")		cout << "the number is 1" << endl;
	else if (s == "two")		cout << "the number is 2" << endl;
	else if (s == "three")		cout << "the number is 3" << endl;
	else if (s == "four")		cout << "the number is 4" << endl;
	else cout << "not a number I know" << endl;

	return 0;
	
	}