An **exception** is a unexpected condition that can occur during runtime that can jeopardize a program's continued execution. It is rare for a program to be detected and fixed in the same code. C++ instead uses **exception handling**, where the detection of an exception is separate from its treeatmment.

When an exception occurs, a `throw` statement triggers a sequence break, branching to an exception handler and passes it the type of exception. Every exception has a type, and the choice of handelrr depends on the type provided by `throw`.
### The *throw* Instruction
To throw an exception, we must use an exception type (class or not). It is best use a class type, defined specifically to represent an exception. In this example, we define the class `Vect_limit` for this purpose, used to throw an exception in case of an index overflow:
```cpp
class Vect{
	int nelem;
	int* adr;
	public:
		Vect(int);\
		~Vect();
		int& operator[] (int);
};
class Vect_limit {}; //empty for now
...

int& Vect::operator[](int i){
	if (i<0 || i>nelem){
		Vect_limit l;
		throw (l); //throw exception of Vect_limit type
	}
	return adr[i];
}
```
### The *try* and *catch* Block
We include in a `try` block instructions that may encounter an exception. After this block we include one or more `catch` blocks, each of which defines an exception handler for a specific exception type. Continuing from the previous program:

```cpp
int main(){
	try{
		Vect v(10);
		v[11] = 5; //index too large
	}
	}
	catch (Vect_limit l){//argument name here
		cout << "Exception limit \n";
		exit(-1);
		//display a message and exit the program
	}
}
```
Without the exit statement, the program would try to continue otherwise. C++ does not allow you to resume execution from the instruction that threw the execution. Without the try block, the exception would cause the program to crash (stop).
### Handling Two Different Exceptions
Continuing from the previous program, we now define two different exception types, now with an integer field that stores the index that triggered them. Each exception type is handled by a separate catch block:
```cpp
class Vect {
	int nelem;
	int* adr;
	public:
		Vect(int);
		~Vect();
		int& operator[] (int);
};
class Vect_limit {
	public:
		int out;
		Vect_limit(int i) {out = 1;} // constructor
};
class Vect_creation {
	public:
	int nb;
	Vect_creation(int i){nb = i;} //constructor
};

//Definition of Vect class
Vect::Vect(int n) {
	if (n <= 0){
		Vect_creation c(n);
		throw c;
	}
	adr = new int[nelem = n];
}
Vect::~Vect() {
	delete adr;
}
int& Vect::operator[](int i){
	if (i<0 || i>nelem){
		Vect_limit l(i);
		throw l;
	}
	return adr[i];
}

int main(){
	try {
		Vect v(-3); //Vect_creation exception
		v[11] = 5; //Vect_limit exception
	}
	catch(Vect_limit l){
		cout << "Exception index" << l.out << " off-limits \n";
		exit(-1);
	}
	catch(Vect_creation c){
		cout << "Exception creation Vect nb elem = " << c.nb << "\n";
		exit(-1);
	}
}
```
Since the `Vect_creation` handler is called first, it exits the program before the second line is executed, so only its output is seen.

We could also pass other parameters. For example, the expected limits to `Vect_limit` so it can be displayed on an exception. Any function can raise an exception anywhere, not just members of the `Vect` class, as long as it has access to the definition of the exception types.
### Exception Handling Mechanism
In addition to simply calling `exit` (or `abort`), we can also choose to continue the program's execution. If `exit` is not called, we simply continue after the `try` block. In other words, the first instruction following the last handler.

If an automatic object is created within a try block that raises an exception, the exception handler calls the destructor on those objects (as they are no longer in-scope).
### Handler Calls
Exception handlers always receive a copy of any information passed to it by a throw expression, even if pass-by-reference was used. This is because of the change of context, as mentioned previously. If the information passed is a pointer, the pointer survives after the handler, but the object it points to does not (if the object was created in the try block).
#### Rules for Choosing a Handler
When an exception is thrown and there are multiple catch blocks, we match it to one by following these steps:
1. Find a handler with an exact type match. `const` has no effect here, since info is always passed by value. So, if an expression thrown is of type T, the following handlers will match:
```cpp
catch(T t)
catch(T& t)
catch(const T t)
catch(const T& t)
```
2. Find a handler corresponding to a base class of the thrown exception's type. This is useful for exceptions that can be treated very similarly. For example, if two exceptions derive from a single base class, a catch on the base class will catch and handle both of them:
```cpp
class Vect_error {...};
class Vect_creation : public Vect_error {...};
class Vect_limit : public Vect_error {...};

void f(){
	throw Vect_creation();
	throw Vect_limit();
}
int main(){
	try{
		f();
	}
	catch (Vect_error e){} //catches both exception types
}
// of course, we can handle both individually as well.
```
3. Search for a handler corresponding to a pointer to a derived class of the throw exception's type (when the type itself is a pointer).
4. Search for a handler corresponding to any type represented in catch.
As soon as a handler matches, it executes, regardless of the existence of other handlers:
```cpp
catch (truc){} //handler 1
catch(..){} //generic handler
catch (thing){} //handler 3
```
Here, handler 3 has no chance of being executed, since any exceptions not handled by 1 are caught by handler 2.
#### Nested Exception Handlers
When an exception is thrown by a function, we first search for a handler in the try block associated with that function. If no handlers match (or there is no try block), we continue searching for one in the calling function:
```cpp
int main(){
	try{
		void f1();
		f1();
	}
	catch (Vect_limit l){...} //checked second and matches, so it executes
}
void f1(){
	try{
		Vect v(10); v[12]=0;
		Vect v1(-1);
	}
	catch (Vect_creation v){...} //checked first, but doesn't match
}
```
If no handler is found after an exhaustive search, the `terminate` function is called, which calls the `abort` function by default. Any exceptions not detected crash the program.

This rule applies in general to nested `try` blocks. Once a suitable handler is found, the search stops, even if there is a handler with a better type match.
#### Retriggering an Exception
As a rule, `throw` throws an exception at the enclosing level. An exception can use a bare `throw` to pass the same exception to the next level handler. This allows a general handler to be defined, with specific additional handling defined at the closer level:
```cpp
int main(){
	try{
		void f();
		f();
	}
	catch(int){cout << "Exception int in main\n";
		exit(-1);
	}
}
void f(){
	try{
		int n = 2;
		throw n;
	}
	catch(int){cout << "Exception int in f\n";
		throw;
	}
}

```
Here, the exception handler defined in f runs first, then uses `throw` to pass the same exception to the handler in main. The output here is:
```cpp
Exception int in f
Exception int in main
```

A raw `throw` is only valid *inside* a handler, rethrowing the original expression. `throw n` would instead throw a new copy. The re-thrown exception is not caught by other handlers in the same try statement. It goes outward to the enclosing level only. This property is especially useful if a handler deals with a whole family of exception types, since a bare throw preserves the exact type. Take the following example:
```cpp
catch (A a) {...}
throw a; 
throw; 
```
`throw a` throws only a type A exception. Even if the exception was really a type B, the B parts are deleted, and only the A part is thrown. With `throw`, the original exception is re-thrown, so a B is still seen as a B by the outer handler.

Handlers inside constructors/destructors auto re-throw. Normally, once a handler finishes, execution continues after the try statement. In a constructor/destructor, the handler instead re-throws at the end automatically. This is because code cannot be safely resumed in the event of an exception, especially in a constructor. The caller needs to know the object wasn't built,
### Exception Specifications
