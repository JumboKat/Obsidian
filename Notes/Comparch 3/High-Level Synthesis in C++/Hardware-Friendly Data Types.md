One of the cheapest optimizations HLS can make is using smaller data types. Ideally, use the narrowest type that still contains your values. You must still ensure that the type isn't too narrow, else you run into overflow or precision loss.
### Integers
While C++ only lets you choose between 8, 16, 32, or 64 bits (short, int, long, etc), HLS lets you choose the exact width since every bit is real wires and logic (between 1 to 1024 bits). 
### Fixed Point
An ordinary integer is used to store fractions like floats. With W bits in total, I of them (including the sign) before the imaginary binary point. As an integer, addition takes 1 cycle and a multiply fits in a DSP.

