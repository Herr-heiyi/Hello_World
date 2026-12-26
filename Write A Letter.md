	#include <iostream>
	#include <string>
	using namespace std;
	//write a letter
	int main(void)
	{
        cout << "(Enter the name of the person you want to write to)：";
        string first_name;                      // first_name is a variable of type string
        cin >> first_name;                     // read characters into first_name
        cout << "Dear " << first_name << ",\n";         
        //greeting

        cout << "\t" << "How are you? I'm fine. I miss you so much! "
                 << "Both of our friends and I miss you badly,we're looking forward to your letters.";                      
        //first paragraph

        cout << "\t(Enter the name of another friend)：";
        string another_name;
        cin >> another_name;
        cout<< "\tHave you seen " << another_name << " lately?"       
        //second paragraph
        
        cout << "\t(Enter the age of the person you write to)：";
        int age;
        cin >> age;
        cout << "\tI hear you just had a birthday and you are " << age << " years old now.";
        if (age <= 0 || age >= 110)   cout << "You're kidding!";
        else if (age < 12)    cout << "Next year you will be " << age + 1 << ".";
	    else if (age == 17)   cout << "Next year you will be able to vote.";       
		else if (age > 70)     cout << "Are you retired?";
	    //third paragraph

        string myname;
        cout << "\t(write down your name)：";
        cin >> myname;
        cout << "Yours sincerely,\n";
        cout << myname<<"\n";           
        //signature
        
        return 0;
    }