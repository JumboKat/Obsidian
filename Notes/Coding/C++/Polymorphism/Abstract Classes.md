An **abstract class** is one that cannot instantiate objects of its own type. It simply exists for its members to be inherited by other derived classes. We can create an abstract class by declaring a **pure virtual function**, which are functions with **zero definition**; they aren't just empty.

As an example, the `Shape` class is abstract, it defines a pure virtual function `draw()` from which all derived classes inherit to facilitate drawing different shapes:
```cpp
class Shape {
	public:
		virtual void draw() = 0;
};
```

A class with at least one pure virtual function is considered an abstract class; it is no longer possible to declare an object of its type.

A pure virtual function in a base class *must* be redefined in a derived class or declared `pure virtual` again, meaning the derived class is also abstract.