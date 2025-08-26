#include <iostream>
using namespace std;
#include <cmath>

//Declaring variables
char op;
double num1,num2;
int ans;


int main() {

cout << "******BASIC CALCULATOR******" << endl;

//Accepting values
cout << "Which operation do you want to use (+,-,*,)?" << endl;
cin >>op;

cout << "Enter first num: " <<endl;
    cin >> num1;
    cout << "Enter second num: " <<endl;
    cin >> num2;

if(op=='+') {
    ans = num1 + num2;
    cout << "Your answer is: " << ans <<endl;
}
    else if (op=='-'){
        ans = num1 + num2;
        cout << "Your answer is: " << ans <<endl;
    }
    else if (op=='/'){
        ans = num1 / num2;
        cout << "Your answer is: " << ans <<endl;
    }
    else if (op=='*'){
        ans = num1 * num2;
        cout << "Your answer is: " << ans <<endl;
    }
    else{
        cout << "Wrong Operation!" <<endl;
        }
return 0;

}

