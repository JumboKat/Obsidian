One of the cheapest optimizations HLS can make is using smaller data types. 
### Integers
While C++ only lets you choose between 8, 16, 32, or 64 bits (short, int, long, etc), HLS lets you choose the exact width since every bit is real wires and logic (between 1 to 1024 bits). 
### Fixed Point
An ordinary integer is used to store fractions like floats. With W bits in total,