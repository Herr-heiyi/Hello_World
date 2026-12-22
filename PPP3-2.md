# 2.5.1 An example : detect repeated words

	#include <iostream>
	#include <string>
	using namespace std;
	int main(void)
	{
	string previous;
	string current;
	cout << "Please enter your text to this repeated word checker：\n";
	while (cin >> current) {			//A	Repeated Word Checker
		if (previous == current) {
			cout << "repeated word：" << current << '\n';
			}
		previous = current;
	}
	}