Welcome to the OPI6 wiki!
#include "iostream" 
#include "math.h"

using namespace std;

int main ()
{
	int a=2, b=4;
	double y, x, h=0.2;
	x = a;

	while (x <= b)
	{
		y = pow(x, 5) + 2 * pow(x, 2) - 3;
		cout << "X= " << x << endl;
		cout << "Y= " << y << endl;
		x += h;
		
	}
	system("pause");
	return 0;
}
