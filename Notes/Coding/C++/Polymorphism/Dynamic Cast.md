A **dynamic cast** is a cast from a base pointer to a derived pointer that is only verified at runtime instead of than compile time. 

While [[Virtual Functions||virtual functions]] let you act on an object according to its real type, the pointer's own type is itself normally fixed at compile time.

With a C-style cast (e.g. `(Pointcol*) adp`, the compiler trusts that `adp` points to a valid object type (e.g. a descendent class). However, if `adp` points to a `Point`, you get undefined behaviour. A `dynamic_cast` checks the object's real type at the time of execution. 

There are two stages of checking:
1. **At compile time**: the compiler only checks if the conversion is plausible, i.e. `Pointcol` is derived from `Point`. Casting to an unrelated class would be rejected.
2. **At runtime**: checks whether `adp` points to an object of type `Pointcol` (or its descendent). 

`dynamic_cast` only succeeds if the pointed object exactly matches the target type, or is a type derived from it. If it fails, it returns 0 or `nullptr` for pointers, and throws `std::bad_cast` exception for references (there is no such thing as a null reference). A dynamic cast only works when the base class is polymorphic (has at least one virtual function). 

```cpp
class A {
	public:
		virtual void display() {}
};

class B : public A {
	public:
		void display() {}
};

class C: public B {
	public: 
		void display(){}
};

int main(){
	A a; B b; C c;
	A* ada, *ada1;
	B *adb, *adb1;
	C *adc;
	
	ada = &a; //ada is of A* type and points to an A
	adb = dynamic_cast<B*>(ada); // silently fails, adb's address is now 0
	cout << adb << "\n"; // prints 00000000
	ada = &b; // ada of A* type, points on a B
	adb = dynamic_cast<B*>(ada); // ada points to a B, cast works
	cout << adb << "\n"; // prints non-zero address 0077F9B0
	
	//upcast; ada points to a B, which derives from A
	ada1 = dynamic_cast<A*>(ada) // every B is also an A
	cout << ada1; // prints non-zero address
	adc = dynamic_cast<C*>(ada) // downcast, adc's address is 0
	cout << adc; // prints 0 as the address
	
	adb = &b; // adb of B* type points to a B
	ada1 = dynamic_cast<A*>(adb); // upcast, will always work
}
```

