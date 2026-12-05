Quantization is a technique of storing values in 8 bits instead of 16 or 32. This means we only need to move half or a quarter of the bytes. This includes storing even 32-bit floating point numbers as integers. Fewer bits means less storage and less data movement. Hardware built for low precision can also fit more MACs per mm$^2$. 
### Scaling
A tensor is an array of numbers, like a 4096 x 4096 weight matrix. instead of storing each value as FP32, we pick one real number, the **scale s**, which is calculated by dividing the largest value in the array by 127 (the max value held by 8 bits): $s=\frac{max|x|}{127}$. 

We then divide every value in the array and store it as a small integer q. The largest value always comes out to +/- 127. The scale s is the only extra thing we need to save, since q alone has no unit.
### Dequantizing
To recover the value, simply multiply $s\times q$. 