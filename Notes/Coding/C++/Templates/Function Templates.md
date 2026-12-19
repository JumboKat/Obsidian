A **function template**, also called a **generic function** or **model function**, allows for a function to be defined once with a placeholder type, allowing the compiler to adapt the function body to several different data types. For example, take a min function, which would normally require a unique definition for handling each data type:
```cpp
int min(int a, int b) {return a < b ? a : b;}
double min(double a, double b) { return a < b ? a : b;}
char min(char a, char b) { return a < b ? a : b;}
```
The bodies of these functions are identical. The only differences are the argument and return types.

Instead, we can define a single template to handle all types:
```cpp
template <typename T> T min(T a, T b) {
	return a < b ? a : b;
}
```
We only change the header here. `T` is a **type parameter**, representing an arbitrary type. `template <typename T>` or `template <class T>` specifies that this is a template. The rest of the header, `T max(T a, T b)` indicates that `max` is a function that receives two T-type arguments and returns the same type. The keywords `class` and `typename` (the more modern standard) indicates *any* type, class or not. The compiler deduces the type T based on the provided arguments.

For a template function to work on user-defined classes, the operation performed must be defined by the user within the class definition:
```cpp
class Vect {
	int x, y;
	public:
		Vect(int abs = 0, int ord = 0) { x = abs; y = ord;}
		void display(){...}
		friend int operator < (Vect, Vect);
};
int operator <(Vect a, Vect b){
	return a.x*a.x + a.y * a.y < b.x*b.x + b.y*b.y;
}

int main(){
	Vect u(3, 2), v(4, 1), w;
	w = min(u, v); //w = (3,2)
}
```

Template functions may also apply to a [[Class Templates||template class]]. Template definitions are placed in a .h extension file.
### Type Parameters
A template function may have one or more type parameters, each preceded by either the `class` or `typename` keyword. The following example defines two type parameters `T` and `U`:
```cpp
template <class T, class U> T fct(T a, T* b, U c){
	T x; //local variable x of T type
	U* addr; //local variable adr of U* type
	adr = new U[10]; //array allocation of 10 items of U type
} 
```
Within the function, these type parameters can be used in any way that a type is used in the definition of the template.

Each type parameter can only substitute for one type, so it is important that the supplemented arguments exactly match the function's specified parameters:
```cpp
template <typename T> T min(T a, T b) {
	return a < b ? a : b;
}

int n; char c; unsigned int q;
const int ci1 = 10, ci2 = 12;
int t[10];
int* adi;

min(n, c); //error, T cannot match to both an int and a char
min(n, q); //error, int and unsigned int are different types
min(n, ci1); //error, int and const int are different
min(ci1, ci2); // ok
min(t, adi); // ok, since t converts to an int*
```

We can avoid errors by specifying one or more type settings at the time of the template's call:
```cpp
min<int>(c, n); //forces parameters to convert to an int before call
min<char>(q, n) // forces conversion to a char
```

We can force multiple types when necessary:
```cpp
template <class T, class U> T fct(T x, U y, T z) {
	return x + y + z;
}

int main(){
	int n = 1, p = 2, q = 3;
	float x = 2.5, y = 5.0;
	
	cout << fct(n,x,p) // displays 5 (int)
	cout << fct(x, n, y) //displays 8.5 (float)
	cout << fct(n, p, q) //displays 6 (int); T and U can be the same
	cout << fct(n, p, x) // error, T cannot be both an int and a float
	
	// force conversions
	cout << fct<int, float>(n, p, x) // forces T as an int and U as a float, so p is converted to a float
	cout << fct<float>(n, p, x) // forces T to be a float, so n is converted. U is not specified, so it is deduced from the argument's type.
}
```

The mode of transmission (by value or by reference) plays no role in identifying the parameters' type. The compiler only looks at the type passed, not the method of passing. Also, conversion has no meaning in the deduction step; the compiler does not try to convert the arguments to make them fit. This means a compiler cannot decide between a reference and a reference to a constant.
#### Initializing Standard Variable Types
A template can initialize an object of type parameter T using constructor-style syntax. This works for both class types and standard types:
```cpp
template <class T> void fct(T a){
	T x(3);
}
```
If `T` is a class, `T x(3)` creates an object `x` by calling its constructor. If `T` is a built-in type like `int`, the compiler recognizes this line as `int x = 3`. This language rule allows both class-type and standard-type variables to be created with the same line. We can also use this substitute in any C++ instruction, not just templates:
```cpp
double x(3.5); // instead of double x = 3.5
char c('e'); //instead of char c = 'e'
```
#### Limits on Template Function Calls
When defining a template class, a type parameter can match any type, standard or class. The compiler has no way of prohibiting certain types. So, type parameter `T` can correspond to an int, float, int*, int**, t, t*, or t** (with t being a class type).

To require that a type parameter corresponds to a pointer, we use the notation:
```cpp
template <class T> void fct(T*)
```
Any call with an argument that is not a pointer results in a compilation error.

When dealing with classes, an error occurs if the template attempts an operation that has not been over-defined, like `>`. An error also occurs if it tries to call a constructor signature that has not been defined:
```cpp
template <class T> void fct(T){
	//fails if the class does not define a 2-operator constructor
	T x(2, 5); 
}
```

A template can also define ordinary parameters alongside type parameters:
```cpp
template <class T> int count(T* tab, int n){
	int i, nz = 0;
	for (i = 0; i < n; i++) if (!tab[i]) nz++;
	return nz;
}
```
### Over-definition of Templates
We can over-define template functions, i.e. define several templates with different arguments:
```cpp
template <class T> T min(T a, T b) {...}
template <class T> T min(T a, T b, T c) {...}
```
We can avoid ambiguity as long as the arguments do not match (e.g. different number, different positions of type parameters, different ordinary parameters, pointers or not). The following are all distinct definitions of the min function:

```cpp
template <class T> T min( T a, T b) { // pattern I 
	if ( a < b) return a; else return b; } 
template <class T> T min( T* a, T b) { // pattern II 
	if (* a < b) return *a; else return b; } 
template <class T> T min( T a, T* b) { // pattern III 
	if ( a < * b) return a; else return *b; }
```
However, a call such as `min(&n, &p)` breaks the logic, since pointer comparisons simply compare the addresses rather than the values they point to. We can define another function with the header `template T min(T*, T*)` that compares the pointed values:
```cpp
template <class T> T min( T* a, T* b) { // patter IV
	if (* a < * b) return *a; 
	else return *b; 
}
```
This now introduces ambiguity, since the call `min(&n, &p)` matches both pattern I and pattern IV. This does still work for *some* compilers; In standard C++, the compiler applies partial ordering when two templates match, choosing the more specialized one (so pattern IV would be chosen here).

Since the mode of transmission has no effect on the chosen type parameters, it also has no role in resolving multiple matching templates:
```cpp
template <class T> void f(T a) {...}
template <class T> void f(T& a) {...}
int main(){
	int n;
	f(n); //ambiguity
}
```
In this example, a template that accepts parameters by value and a template that accepts parameters by reference both match to the same call.
### Specialization of Function Templates
In some cases, a template may not perform the intended function for certain types. For example, the `min` function as-is when given a string (pointer) as arguments, will simply compare their addresses rather than the content of the strings. To solve this, we can define a non-template version of the function to handle specific cases:
```cpp
#include <iostream>
#include string.h>
using namepspace std;
template <class T> T min(T a, T b) {
	if (a < b) return a; else return b;
}

const char* min(const char* cha, const char* chb) { //ordinary function
	if (strcmp(cha, chb) < 0) return cha;
	else return chb;
}
```

Here we define the second function as an ordinary function, not a template. When a function's template and non-template versions both match a call equally well, C++ chooses the non-template version. So in the example above, if a call is made providing two strings, the specialized version is called over the generic template version. This is technically called a **non-template overload**.
#### Partial Specializations
We can make partial specializations through overloading by changing type parameters:
```cpp
template<class T, class U> void fct(T a, U b) {...}
template<class T> void fct(T a, T b){...}
```
The second definition is more specialized than the first, and is called when both arguments are of the same type.

Specialization is especially useful when requiring special treatment for pointer types:
```cpp
template<class T> void f(T, t) {...}
template<class T> void f(T* t) {...}
```
Again, the more specialized template will be called depending on the supplied arguments.

We can also distinguish between constant references/pointers and non-constant references/pointers.
```cpp
template<class T> void f(T& t){...} //pattern I
template<class T> void f(const T& t){...} //pattern II

int n; const int cn = 12;
f(n); //calls pattern I
f(cn); // calls pattern II
```
### Algorithm to Instantiate a Function Template
When a call to a function is made, the algorithm checks for the following possible functions to call in this order:
- Ordinary functions with the exact name and type match. If one exact match is found, call it. If there are multiple, there is ambiguity (compilation error). 
- All templates with a matching name and type parameters. If only one exact match is found, call it.
- Among matching templates, choose the most specialized one. 
- If no function template is suitable, re-examine all ordinary functions as simple over-defined functions.
#### Examples
```cpp
template<class T> void f(T t, int n){...} //pattern 1
template<class T> void f(T t, float x){...} //pattern 2

int main(){
	double y = 10.0;
	f(y,10); //OK, calls pattern 1
	f(y, 1.25); //ambiguous, a double can either convert to a float or int, so both calls are equally valid
	f(y, 1.25f); //Ok
}
```

```cpp
template <class T> void f(T t, float x){...} //pattern 1
template <class T> void f(T t, U u){...}     //pattern 2

int main(){
	double y;
	float x;
	f(x,y); // OK, calls pattern 2
	f(y,x); // calls pattern 1
}
```

```cpp
template <class T> void f(T t, float x){...}

int main(){
	double y;
	float x;
	f(x, y); //OK, T=float and y converts to a float
	f(y, x): // OK, T=double
	f(x, "hello"); //invalid, char* cannot convert into a float
}
```