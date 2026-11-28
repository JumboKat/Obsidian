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