Within an ordinary class, a member function template can be defined in the same way a standard [[Function Templates||function templates]] are:
```cpp
class A{
	template <class T> void fct(T a){...}
};
```

The same is also true for a member function of a template class:
```cpp
template <class T> class A{
	template <class U> void fct(U x, T y) {...}
};
```
In this case, the instantiation of the template member function will be based both on the class (`T`) and the nature of its first argument (`U`).

