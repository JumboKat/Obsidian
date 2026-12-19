Similar to [[Function Templates||function templates]], C++ allows for the definition of generic 'pattern' classes that, once written, can be adapted to different types by the compiler.
### Creating a Class Template
We can define a class template with its data members replaced by a type parameter:
```cpp
template <class T> class Point {
	T x; T y; //coordinates can be any type rather than just int
	public:
		Point(T abs = 0, T ord = 0);
		void display();
};
```

How we define [[Member Functions||member functions]] of a class template depends on whether they are defined inline or not. For an inline function, the convention remains the same:
```cpp
Point(T abs = 0, T ord = 0) { x = abs; y = ord; }
```

If a member function is defined outside of the class definition, we need to specify the type parameters used by the function using `template <class T>`. Additionally, the name of the function will be prefixed with the name of the class (as with ordinary functions), but with the type parameter specified like so: `Point <T>::display()`. Altogether, the header for the display function defined outside the class is written as:
```cpp
template <class T> void Point<T>::display()
```
- `template <class T>` introduces the type parameter `T`.
- `Point<T>` states that the function is a member of the class `Point<T>`.
- The keyword `class` is interchangeable with the keyword `typename`.
### Using a Class Template
Once a template has been defined, we can create an object with a statement like: 
```cpp
Point<int> ai;
```
From this, the compiler instantiates a definition of the Point class with `T` taking on the `int` type, as if we had provided a new definition of the class. We can provide arguments to the constructor like so:
```cpp
Point<int> ai(3, 5);
Point<double> ad(3.5, 2.3);
```

Class templates can't be precompiled; each typed version is only generated when a call is made for it. The user needs the source of all member functions so that the compiler can generate whatever version they request. With ordinary functions, class declarations are placed in a `.h` file, with the member function definitions placed in a `.cpp`. With class templates, the class declaration and all of its member function definitions are placed in the `.h` file.

Sometimes, a class and its functions may not behave as intended for certain types. For example:
```cpp
Point<char> pc(4, 9);
pc.display(); //4 and 9 are control characters; prints garbage instead of the digits
```
We can use specialization to fix this, which defines a specialized class for a specific type.

The template is not limited to basic types. `T` can also be adapted to a user-defined class, but with some restrictions:
1. The constructor of  `Point` has default arguments `T abs = 0, T ord = 0`. Since 0 is an int, the class type must have a constructor that accepts an int to use it. Otherwise, a compile error occurs.
2. The line `x = abs` is an assignment of T, and passing `T` by value copies it. If `T` is a class that manages resources (e.g. owns a pointer), it needs a correct copy constructor and `operator=`, else you run into bugs like double deletion.

These requirements are only checked when a class is instantiated. The template itself will compile fine, and an error only occurs when a call is made for `Point<ClassType>`, and the class does not support what the template does with it.
### Instantiation of a Class Template
A class template has type parameters and expression parameters, which work the same way they do for [[Function Templates#Type Parameters||function parameters]]. 

A class template instance is declared by providing the number of effective arguments equal to the number of parameters in the template list (the `template <...>` part):
```cpp
template <class T, class U, class V> class Test {...}

Test <int, float, int> ce1;
Test <char*, int, obj> ce2; // obj is a user-defined class
```
We can even use a template class as an effective parameter:
```cpp
Test <Point<int>, Point<float>, char*> ce3;
```
#### Type Matching
Class templates do not run into the problem of type matching that [[Function Templates||template functions]] do. With a function template, the compiler has to deduce `T` from the types of the arguments passed to it. With a class template, type parameters are stated explicitly, so there is nothing to be deduced.

An exception to this is when a template function takes a template class as a parameter:
```cpp
template <class T> void fct(Point<T> p){...}

Point<int> ai(3, 5);
fct(ai); //compiler deduces that T is an int, instantiates fct<int>(Point<int>)
```
The compiler matches `Point<T>` with the argument `Point<int>` and deduces that `T` is an `int`. To instantiate `fct<int>`, the compiler also requires `Point<int>` to exist, so it instantiates it as well, if it has not been already. A template instantiation can trigger others.
#### Initializing Local Variables
Within a template, creating local variables is complicated since it is not known whether type parameter T is a basic type or user-class type. For example, if we wanted to create a local variable with a 'zero' value:
```cpp
T v = 0; //fails for a class with no int conversion
T v(0); // same
```

The new standard initialization syntax uses curly braces to fix this: `T v{}`. This initializes basic types to 0 and calls the default constructor for class types. We can also use it to rewrite the constructor's default values:
```cpp
Point(T abs = T{}, T ord = T{}) { x = abs; y = ord;}
```
It also means that whatever class replacing `T` does not need to be constructible from an int value.
#### Static Members
Static members exist per instantiation. So, `Point<int>` and `Point<double>` are unrelated classes and have their own static members, while all objects of `Point<int>` type will share the same static members.
### Expression Parameters
Alongside type parameters, a class template can define an expression parameter, which is supplied as a constant on instantiation:
```cpp
template <class T, int n> class Table {
	T tab[n];
	...
};

// T = int, n = 4
Table <int, 4> ti;
/* this corresponds to the following statement:
class Ti {
	int tab[4];
	...
};
*/
```

A class template can have as many expression parameters used anywhere in the definition. The corresponding effective parameters must be of the same type, with trivial conversions (between basic types is fine, but no user-defined conversions); otherwise no conversion is possible. 

Unlike with a [[Function Templates#Over-definition of Templates||function template]], it is not possible to over-define a class template. We *cannot* create several templates of the same name but with a different list of parameters (type or expressions):
```cpp
template <class T> class Table {...};
template <class T, int n> class Table {...}; //illegal
```
Only one template is permitted per name, though specializations are the same template are allowed.

It is a design choice on whether to use expression parameters or to specify them as arguments to the constructor. There are subtle differences depending on which choice is made. Take the two definitions as an example:
```cpp 
// A
template <class T, int n> class Table { // size is an expression parameter
	T tab[n]
	public: 
		Table(){...}
};

Table<int, 4> t; // instantiation

// B
template <class T> class Table {
	T* tab;
	int size;
	public:
		Table(int n) : tab(new T[n]), size(n) { }
		~Table() { delete[] tab;}
};
Table<int> t(4);

```
- Memory: In A, the array is part of the object, so it lives wherever the object lives. It is fixed at compile time. In B, the array is dynamically allocated on the heap at run time by the constructor.
- Flexibility: B allows the size to come from the user at run time, while A's size must be constant.
- Type identity: with A, `Table<int, 4>` and `Table<int, 5>` are different classes; we cannot assign one to another or pass one to a function that expects another. With B, all objects belong to the same class, regardless of size.
- Cost: A has no heap allocation and does not require defining a destructor; B requires a destructor, copy constructor, and `operator=` to handle its dynamic parts.
### Specialization
Specialization works slightly differently for class templates compared to [[Function Templates#Specialization of Function Templates||function templates]].
#### Specializing a Member Function
We can specialize a specific member function rather than the entire class:
```cpp
#include <iostream>
using namespace std;
template<class T> class Point {
	T x; T y;
	public:
		Point(T abs = 0, T or = 0) { x = abs; y = ord;}
		void display();
};
template <class T> void Point<T>::display(){
	cout << x << " " << y << "\n";
}
void Point<char>::display(){
	cout << (int)x << " " << (int)y << "\n";
}

int main(){
	Point<int> ai(3, 5); ai.display() // prints 3 5
	Point<char> ac('d', 'y'); ac.display() // prints 100 121
}
```

Here, `void Point<char>::display()` tells the compiler that a `Point<char>` object must use this specific function definition over the generic one.
#### Specializing a Member Function for all Parameters
We can specialize a member function based on several type parameters, as well as specific values for expression parameters:
```cpp
template <class T, int n> class Table {
	T tab[n];
	public:
	Table() {...}
};
// specialized constructor for arrays of 10 Point-type elements.
Table<Point, 10>::Table(...){...}
```
#### Specializing a Class
While it is more common to specialize one or more member functions, we can also specialize the class itself, which may also include specializing certain member functions. For example, we can specialize the template class `Point` for the char type with `class Point<char>{...}`. A specialized class is treated as a brand-new class that does not inherit anything from the primary template. All functions must be explicitly included in the definition (and possibly redefined) if they are to be used.

A class with multiple type/expression parameters can be partially specialized; fixing only some of its parameters to a specific type:
```cpp
template <class T, class U> class A{...} //pattern A
template <class T> class A <T, T*> {...} //pattern B

A<int, float> a1; // uses pattern A
A<int, int*> a2; // uses pattern B which is more specialized
```
Here, the `<T, T*>` that comes after the class name `A` tells the compiler the pattern to match that specialization to (second parameter is a pointer on the first parameter's type).
### Default Parameters
Defaults can be defined for certain parameters in the same way that function parameter defaults are defined:
```cpp
template<class T, class U = float> class A {...};
template<class T, int n = 3> class B {...};

A<int> a; // equivalent to A<int, float> a;
B<int> b; // equivalent to B<int, 3> b;
```
Function templates have no use for default parameters, since function parameter types are automatically deduced from the call arguments.
### Identity of Class Templates
Objects whose type is an instance of a class template are only considered the same type if their type parameters and expression parameters are an exact match:
```cpp
Table<int, 12> t1;
Table<float, 12> t2;

t2 = t1; //error, these are not the same type, first parameter doesn't match

Table<int, 15> ta;
Table<int, 20> tb;
ta = tb; //error, second parameter does not match
```

The compiler also cannot convert the types to allow assignment (like float-> int in the first example), because the two are still of unrelated classes. To convert one to the other, the compile would have to inspect the contents to ensure:
1. that `Table<int,10>` contains only int members and `Table<float,10>` contains only float members.
2. Both have the same number of data members.
3. Members correspond one to one, in the same order, so that every int can map to every float member.
This is something the compiler cannot do. In essence, these are two completely different classes. To convert one type to the other would require a user-defined conversion in either of two classes.
### Friendships
#### Non-Template Friendships
A template class can define ordinary classes or functions as friends; nothing changes here:
```cpp
template<class T> class Test{
	T x;
	public:
		friend class A;
		friend int fct(float)
}
```
A friendly function or class of a template is a friend of any instance of that class template.
#### Friendships with Template Instances
A template instance can be made a friend as well, with either effective parameters or type parameters:
```cpp
template<class T> class Point{...} // Point template
template<class T> int fct(T x){...} // fct template

template <class T, class U> class Test1{
	T x; U y;
	public:
		// Point<int> is a friend class to all Test1 instances
		friend class Point<int> 
		
		// int fct(double) function is a friend to all Test1 instances
		friend int fct(double)
}
```
In this case, effective parameters were provided, and all `Test1` instances will be friends with the same exact class and function.

```cpp
template<class T, class U> class Test2 {
	T x;
	U y;
	public:
		friend class Point<T>;
		friend int fct(U);
};
```
In this case, the friend instances depend on the class instance. They change with each instance of `Test2`, so each will have its own distinct friend classes/functions.

For example, the instance `Test2<int, double>` has the compiler substitute `T=int` and `U=double`, so the declarations become:
```cpp
friend class Point<int>;
friend int fct(double);
```

`Test2<char, float>` gives:
```cpp
friend class Point<char>;
friend int fct(float);
```
This means that:
- `Point<int>` can access private members of `Test2<int, double>`, but `Point<char>` cannot.
- `Test2<int, double>` is *not* friends with `Point<double>` nor `fct(int)`, only the exact substituted versions.
- Two instances with the same T type will have the same friend class `Point<T>`.
#### Friendships with Other Templates
A template can be friends with the template of another class or function:
```cpp
template <class T, class U> class Test2 {
	T x; U y;
	public:
		template<class X> friend class Point;
		template<class X> friend int fct(Point<X>);
};
```
All instances of the `Point` template are friends with any instance of the `Test2` template. Similarly, all instances of the template function `fct` are friends with any instance of `Test2`.
### Class Templates and Inheritance
#### Ordinary Class Derived from a Class Template Instance
If A is a class pattern defined as:
```cpp
template<class T> class A{...};
class B :public A<int>
```
Then `B` is a class derived from `A<int>`.
#### Class Template Derived from an Ordinary Class
If A is an ordinary class, then template class B is defined as:
```cpp
template<class T> class B : public A
```
All instances of `B` inherit from `A`.
#### Class Template Derived from a Class Template
There are two variations to this, depending on whether the derived class template introduces new parameters or not.
##### Same Parameters
```cpp
template<class T> class A{...}
template<class T> class B : public A<T> {...}
```
The `T` from A is directly inherited from A. Each instance of `B` inherits from its matching instance of `A` (e.g. `B<int>` derives from `A<int>`, `B<char>` derives from `A<char>`, etc.). No two instances of `B` share the same base instance `A`.
##### New Parameters
```cpp
template<class T, class U> class B : public A<T> {...}
```
`B` has two parameters but only one matches the base. `U` is new and belongs to `B` alone. All instances of `B`with the same `T` will derive from the same base class `A<T>`, but can be different derived classes (e.g. `B<int, char>`, `B<int, double>`, and `B<int, float>` all derive from `A<int>`).

We can also introduce or remove parameters as we like in the derived class:
```cpp
template <class T, class U> class A {...};
template <class T> class B : public A<T, int>{...}; 
```
Here, `B` has fewer parameters than `A` because one of `A`'s arguments is fixed to `int`. We can mix fixing some arguments, passing some through, and adding new ones as we wish.
#### Examples
##### Ordinary Class Derived from a Class Template
```cpp
#include <iostream>
using namespace std;
tem
```