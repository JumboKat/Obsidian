The standard library provides specific [[Exceptions||exception]] class types that can be used. Some are triggered by functions or operators in the standard library. All [[Simple Inheritance||derive]] from a base class called `exception`. Here are seven common exceptions to be triggered by functions or operators in the standard library:
- `bad_alloc`: memory allocation failure triggered by `new`.
- `bad_cast`: a `dynamic_cast`fail.
- `bad_typeid`: a `typeid` fail.
- `bad_exception`: exception-specific error. Can be triggered by `unexpected`.
- `out_of_range`: index error, triggered numerous functions, including the `[]` operator.
- `invalid_argument`: triggered by the container instructor.
- `overflow_error`: triggered by `to_ulong`.

Standard exceptions can be used for user-raised exceptions as well, either as-is or as derived classes. The right exception type should be used for the right kind of problem. The base class `exception` has a function `what()` that returns a C-style string describing the error. It is [[Virtual Functions||virtual]] in the base class, so it must be redefined in all exception types deriving from `exception`. These classes also have a constructor that takes a string message. This string message is what is returned by `what()`:
```cpp
int main(){
	try {
		throw range_error("anomaly 1");
	} catch (range_error& re){
		cout << re.what() << "\n"; exit(-1); // prints anomaly 1
	}
}
```
### Handling Memory Overflows
#### *new (nothrow)*
Normally, the `new` command throws a `bad_alloc` on failure. However, historically it returned a null pointer instead. We can still do this by using the command `new (std::nothrow)`. When memory runs out, instead of throwing a `bad_alloc` exception, it instead returns a null pointer, which can be handled with an `if` check:
```cpp
using namespace std;
int main(){
	long size;
	int* adr;
	int nbloc;
	cout << "Desired size? ";
	cin >> size;
	for(nbloc = 1; nbloc < size; nbloc++){
		adr = new (nothrow) int[size];
		//prints lack of memory instead of sending to an exception handler
		if(adr == 0) { cout << "lack of memory\n"; exit(-1);}
		cout << "Block alloc number: " << nbloc << "\n";
	}
}
```
#### *set_new_handler*
Another alternative to `bad_alloc` is to define another function to handle a memory overflow triggered by `new`. We can do this with `set_new_handler(MyFunc)`, providing the desired handler function's address as an argument:
```cpp
using namespace std;
int main(){
	void overflow(); //handler function statement
	set_new_handler(overflow); //set to our desired function
	...
}

void overflow() { //will be called in memory overflow
	cout << "Insufficient memory\n";
	cout << "Stopping execution\n";
	exit(-1);
}
```
### Creating Exceptions Derived from the *exception* Class
Defining custom exception classes from the `std::exception` class provides the following benefits:
- One handler catches the whole `exception` family: `catch (exception& e){...} 
- We can use `what()` to easily print the type of exception in a generic handler, as long as it is redefined in each of the derived classes.
- The handler accepts a [[Transmission by Reference||reference]], not a value. Catching by value would reduce the object to a plain `exception`, and `what()` would call the basic version instead of the user-defined one.

