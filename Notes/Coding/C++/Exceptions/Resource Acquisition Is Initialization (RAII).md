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
