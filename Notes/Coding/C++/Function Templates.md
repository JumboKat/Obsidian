A **function template**, also called a **generic function** or **model function**, allows for a function to be defined once with a placeholder type, allowing the compiler to adapt the function body to several different data types. For example, take a max function, which would normally require a unique definition for handling each data type:
```cpp
int max(int a, int b) {return a > b ? a : b;}
double max(double a, double b) { return a > b ? a : b;}
char max(char a, char b) { return a > b ? a : b;}
```
The bodies of these functions are identical. The only differences are the argument and return types.

Instead, we can define a single template to handle all types:
```cpp
template <typename T> T max(T a, T b) {
	return a > b ? : b;
}
```
We only change the header here. `T` is a **type parameter**, representing an arbitrary type. `template <typename T>` or `template <class T>` specifies that this is a template. The rest of the header, `T max(T a, T b)` indicates that `max` is a function that receives two T-type arguments and returns the same type. The keywords `class` and `typename` (the more modern standard) indicates *any* type, class or not. The compiler deduces the type T based on the provided arguments.

For user-defined classes, it is neces

