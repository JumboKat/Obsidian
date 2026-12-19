A pointer on a type of object can also point to a derived class of that object type. However, that pointer will [[Conversion of Base and Derived Types#Limitations Involving Static Typing of Objects||only call methods corresponding to the type of the pointer]], not to the actual type of the object being pointed to. This is due to a feature of C++ known as **static binding (or static typing)**. The type of an object and the functions it calls are determined at compile time. To call the function that belongs to the actual object pointed to, the object's typing needs to be determined at runtime, a feature known as **dynamic binding**, or more notably, **polymorphism**. In C++, polymorphism can be achieved through the use of **virtual functions**.
### Virtual Functions
Normally, a pointer with a type corresponding to the base class can only call functions belonging to the base class, even if it points to a derived class object:
```cpp
Point p(1,2);
Pointcol pc(3, 4, 5);

Point* adp;
adp = &p;
adp->display(); // Point::display(), as expected

adp = &pc;
adp->display(); // still calls Point::display()
```

The compiler looks only at the declared type of the pointer, not the type of the object it points to. This is static binding.

If we assign the `virtual` keyword to `Point`'s `display()` function, the compiler instead generates code that checks the real object at the moment the line executes:
```cpp
class Point {
	public:
		virtual void display();
}
```

We only need to use `virtual` in the functions of the base class; any function with the same signature in the derived class is automatically virtual too. Writing it again in the derived class is allowed but redundant.
### Reducing Redundant Code
We can use virtual functions to reduce redundant function definitions in derived classes. For instance,  the `display()` function is only defined in `Point` and displays information used by all derived classes, but also makes use of a `virtual identify()` function that displays information specific to the object's class:
```cpp
class Point {
	int x, y;
	public:
		Point(int abs=0, int ord=0) {x=abs; y=ord;}
		virtual void identify(){cout << "I am in Point\n";}
		void display(){
			identify();
			cout << "Coordinates are: " << x << " " << y << "\n";
		}
};
class Pointcol : public Point{
	short col;
	public:
		Pointcol(int abs=0, int ord=0, int cl=1):Point)(abs, ord){col=cl;}
		void identify(){ cout << "My colour is: " << col << "\n";
		}
};

int main(){
	Point p(3, 4); 
	Pointcol pc(5, 9, 5);
	p.display(); //calls Point::display() and Point::identify()
	pc.display(); //calls Point::display() and Pointcol::identify()
	
	Point* adp = &p;
	Pointcol* adpc = &pc;
	adp->display();  //calls Point::display() and Point::identify()
	adpc->display(); //calls Point::display() and Pointcol::identify()
	
	adp = adpc; // Point* type points to Pointcol type
	adp->display(); //calls Point::display() and Pointcol::identify()
}

```
### Properties of Virtual Function
The `virtual` status propagates to all descendants, not just direct derivations. This allows old code to call new code that didn't exist previously. It is possible for a new derived class can still use a virtual function belonging to the base class without altering the original function's code, as demonstrated in the previous example. In this way, virtual functions increase the reusability of base code.
#### Over-definition of Virtual Functions
If a virtual function has been over-defined, the functions with different signatures are considered different functions. Each can be declared `virtual` or not. For simplicity and legibility, it is recommended to avoid over-defining virtual functions. If it is necessary, it is best that all functions of the same name have the same `virtual` status.
#### Return Type of a Redefined Virtual Function
Changing the return type in a redefined non-virtual function poses no issues, since the return type is known at compile time. However, changing the return type of a `virtual` function leads to a compilation error. Dynamic binding requires that both derived and base versions of the function be interchangeable from the perspective of the caller, which includes the return type. The *exception* to this rule is when the return value is **covariant** (a pointer or reference on a class):
```cpp
class Shape {
	public:
		virtual Shape* clone();
};

class Circle : public Shape {
	public:
		Circle* clone();
};
```
This is allowed; the caller of `Shape::clone` expects a `Shape*`. A `Circle*` implicitly converts to a `Shape*`. This only works for pointers or references to classes derived from the original expected class; returning an unrelated type like an `int` or `double` breaks it.
#### A Virtual Function can be Declared in any Class
A virtual function can be declared in a class that was derived from another. If the function declared `virtual` had already been defined in an ancestor class with the same arguments, it is now considered a new function, as if it was an over-defined version of the function. Every descendent class that redefines the function calls this virtual function, though the original function can still be called using the range operator (and will be statically bound).
### Restrictions on Virtual
The following are restrictions on the use of virtual functions.
#### Only Member Functions can be Virtual
Since dynamic binding is the act of choosing which version of a function to call based on the type of object calling it, this does not apply to ordinary functions not belonging to a class (even if they are a [[Friend Functions||friend]] of a class).
#### Constructors Cannot be Virtual
Dynamic binding does not apply to normal constructors. The constructor is responsible for creating the object, so there does not yet exist an object who's type would determine the choice to call it. Additionally, the exact class is always named when calling its constructor (`Point p(1,2);` or `new Pointcol()`), so nothing is to be decided dynamically.

However, an issue can arise involving the [[Copy Constructor||copy constructor]]. Take the example below:
```cpp
class A {...}
class B: public A{...}

void g(A a){...} // takes its argument by value
 
void f(A* adp){ 
	g(*adp); //pass *adp by value
}
int main(){
	B b;
	f(& b); //adp points to B, but adp is of type A*
}
```
The inside f, the call `g(*adp)` occurs. Since it is passed by value, the copy constructor is invoked. However, although the object passed is of type B, the compiler only knows `adp` as an `A*` type, so it calls A's copy constructor. Since we can't make constructors (including the copy constructor) virtual, we cannot fix this. The parameter a in g is a copy of type A, having lost the members unique to B.

To avoid this, always pass objects by reference instead of by value. Or, define a virtual clone() function:
```cpp
class A{
	public:
		virtual A* clone() const { return new A(*this);}
		virtual ~A() {}
};

class B : public A {
	public:
		B* clone() const { return new B(*this);}
};
```
`Clone()` is just a regular member function, so it can be virtual. Each version calls the constructor of its own class, where the exact type is known. 
#### A Destructor can be Virtual
Not only is it possible to declare a destructor as `virtual`, it is recommended; if a destructor of a base class is called to handle an object of a derived class, it will not delete dynamically-allocated data members, if the derived class has any. Thus, it is recommended to make the base class destructor virtual, even if it is empty.

In summary, we can avoid the issue by providing, in the base class, one of the following:
- No destructors.
- A private or protected destructor.
- A public and virtual destructor.
#### The Assignment Operator
Although we can declare `operator=` as `virtual`, it does not give real polymorphism, because the base and derived assignment operators do not have the same signature:
```cpp
class A {
	public:
		virtual A& operator=(const A& a);
};

class B: public A {
	public:
		B& operator=(const B& b)
};
```

Since the two accept different arguments and have different return types, the `operator=` in B is not considered an override of the same function in A. Hence, the `virtual` keyword here does nothing.