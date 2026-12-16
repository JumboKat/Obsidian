We can declare which [[exceptions||exception]] types a function is allowed to throw:
```cpp
void f() throw(A, B) {...}
```
This is a contract that tells the program to expect that any raised exceptions in f will be of type A or B. When f throws an exception of a type not specified in the header, it is passed to a special implicit function called `unexpected()`. So, the line above is equivalent to:
```cpp
void f(){
	try{...}
	catch (A a) {throw;}
	catch (B b) {throw;}
	catch(...) {unexpected();}
}
```

The default behavior of `unexpected()` isn't fully defined by the standard. It can either call the `terminate()` function, which by default calls `abort()`, or throw an exception that is specified in the function's header. Mainly though, it is used for throwing `std::bad_exception`. We can manually define it using `set_unexpected(MyFunc)`. It still can't return, but it can throw an exception instead of terminating.

- `unexpected()` can never be called explicitly. 
- An empty specification (e.g. `void f() throw()`) allows no exceptions. All exceptions call unexpected.
- If a member function is redefined in a derived class, its specification cannot name any new exception types; only all, some, or none.
