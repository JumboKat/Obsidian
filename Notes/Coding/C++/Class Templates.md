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

How we define member functions of a class template depends on whether they are defined inline or not. For an inline function, the convention remains the same:
```cpp
Point(T abs = 0, T or = 0) { x = abs; y = ord; }
```

If a member function is defined outside of the class definition, we need to specify the type parameters used by the function using `template <class T>`. Additionally, the name of the function will be prefixed with the name of the class (as with ordinary functions), but with the type parameter specified like so: `Point <T>::display()`. Altogether, the header for the display function defined outside the class is written as:
```cpp
template <class T> void Point<T>::display()
```
- `template <class T>` introduces the type parameter `T`.
- `Point<T>` states that the function is a member of the class `Point<T>`.
- The keyword `class` is interchangeable with the keyword `typename`.
### Using a Class Template
Once a template has been defined, we can create an object with a statement like": `Point<int> ai;`