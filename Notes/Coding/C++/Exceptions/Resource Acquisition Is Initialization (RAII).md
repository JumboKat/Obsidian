A program can continue to run after an [[Exceptions||exception]] is handled. Automatic objects that were constructed within the block the exception occurred are deleted by a destructor, dynamically-allocated objects are not automatically deleted in the same way. 
```cpp
void f(int) {
	try { Vect* v1 = new Vect(5);
		v1[n] = 0;
		delete v1;
	} catch (Vect_limit vl) {...}
}
```
In this example if an exception is raised, the line that deletes v1 will not be executed, and so v1 is not destroyed and is left hanging in memory. It is possible to handle its deletion in the immediate handler, or to another exception handler via a re-throw, but it is difficult in practice to know which items to destroy.
### Resource Acquisition Is Initialization 
A resource is anything acquired that must later be released in memory. This includes the following:
- Dynamic object creation.
- Dynamic allocation of a memory location.
- Opening a file.
- Locking a file for writing.
- Establishing a connection, e.g. with a website.
- Opening a communication session with a remote user.
The RAII approach makes use of a specially-designed class to acquire a resource, and defining its destructor to delete the object and release its resource(s). Then, making a local instance of this variable within a try block means that when an exception occurs, the destructor is automatically called to delete the object and its resources. 
#### Smart Pointer
The standard C++ library provides another tool called **smart pointers** via the `auto_ptr` [[Class Templates||class template]] that implements RAII. An `auto_ptr<T>` object is given the address of a `T`-type object. The smart pointer is an automatic object, and when it goes out of scope, its destructor also deletes the object it points to. 
```cpp
double* add;

auto_ptr<double> apd1(add); //auto_ptr on the double pointed by add
auto_ptr<double> apd2(new double); //on a dynamically-allocated double
```

The unique problem that must be addressed is that an object must only have one smart pointer associated with it at a time. Two smart pointers owning the same object would lead to a double delete. Thus, the class guarantees only one owner at a time by having a copy or assignment move object ownership:
```cpp
auto_ptr<double> a(new double(3.5));
auto_ptr<double> b = a; //b now owns the double, a is null
```

We can also create an uninitialized smart pointer:
```cpp
auto_ptr<double> apd;
```
Though this holds nothing and can only be given a value when assigned to another `auto_ptr<double>` object that *does* hold something, in which case the ownership will be transferred.

To use the `auto_ptr` class, we must include the line `#include <memory>` in the header of the file.
##### Example 1
```cpp
#include <iostream>
#include <memory>
#include <vector>
using namespace st;

int main(){
	auto_ptr<vector<int>> apvi2; //uninitialized
	{
		int v[] = {1, 2, 3, 4, 5};
		auto_ptr<vector<int>> apvi1(new vector<int>(v, v + 5));
		(*apvi1)[2] = 12;
		cout << (*apvi1)[1] << " " << (*apvi1)[2] << "\n"; // prints 2 12
		apvi2 = apvi1; //apvi2 is now the owner of the vector
		(*apvi2)[2] = 20;
		cout << (*apvi2)[1] << " " << (*apvi2)[2] << "\n"; // prints 2 20
	}
	// apvi1 is now destroyed, calling it now would be a compile error
	cout << (*apvi2)[1] << " " << (*apvi2)[2] << "\n"; // prints 2 20
} // apvi2 is destroyed here, along with the vector it points to.
```