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
		Poin(int abs=0, int ord=0) {x=abs; y=ord;}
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
If a virtual function has been over-defined, the functions with different signatures are considered different functions. Each can be declared `virtual` or not. For simplicity and legibility, it is recommended to avoid over-defining virtual fuc