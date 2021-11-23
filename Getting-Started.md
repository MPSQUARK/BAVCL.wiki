# The GPU class

To use almost anything in this library you will need to create an instance of a GPU class. Example below (C#).  
`` GPU gpu = new GPU(); `` 
 
Creating an instance with no input parameters will auto-magically pick what the code deems your 'best' GPU available on your device which is supported by ILGPU. 

The code determines the "Best" GPU in the order;
1) Cuda devices
2) OpenCL devices
3) Integrated GPU
4) CPU

Note: Cuda devices are preferred over OpenCL because ILGPU is more optimised for Cuda.

While you can instantiate an instance of a GPU without specifying parameters, the class provides optional parameters for customisation. These include:

- `memorycap`

Sets a maximum allowed memory usage by the GPU class instance as a fraction of the maximum available memory. This is a safety feature, to ensure there is enough memory left on the GPU to run another process such as rendering webpages or the OS rendering desktop icons or various windows. By default, this value is set to 80% meaning any given time the GPU can use up to a maximum of 80% of its available memory. 
While in testing, it was found that 85% is also a fairly safe memory cap to use if you do not expect sudden spikes in memory usage from other applications/processes, it was decided to default to the safer 80%.

WARNING: If you set the memory cap to be too high, it will cause a crash and your computer to restart. 

- `forceCPU`

This boolean parameter is very self-explanatory. It is disabled by default. It forces the GPU class constructor to create a CPU accelerator device instead of a GPU accelerator device. This option can be useful for debugging.

The GPU class constructor also exposes two additional optimisation parameters provided by ILGPU. These include:

- `flags`

- `optimizationLevel`


# The Vector Class

This library has currently 2 types of vectors, with more to come. Creating any Vector object will require you to pass a GPU object as an input parameter and any calculations performed on the vector will be performed on that GPU device.

What is a Vector?

Vectors in this library are highly specialised objects intended for massively parallel compute on graphical processing units, via the use of ILGPU. In practice, they are an array of a specific data type, with an associated GPU device, which is used in all computations involving the particular vector.

Why is the `GPU` an input param for Vectors and not vice-versa?

I personally believe this approach is:

1. More flexible

This is because each Vector or even ICacheable (more on that later) is independent to a greater extent from the GPU object. This has several benefits, one of which is traffic reduction to/from the GPU object. 
A HUGE benefit of this choice is since the GPU does not handle object creation, i.e. Vector creation, it can be completely agnostic with respect to data types that can be stored on the GPU. 
This means that in practice, **almost** any user-defined class which inherits the ICachable interface can be managed via the GPU object without having to mess with the internal GPU class code or write extensions methods for the GPU class.

2. More Logical

For me it is more logical that the Vector being created is told "here, this is where you reside" hence ```new Vector(gpu, ...)``` instead of "hey gpu, can you make me a vector, thanks?" e.g. ```gpu.MakeVector(...)``` or the alternative "hey gpu, hold this vector a sec?" e.g. ```gpu.Add2VectorsList(new Vector(...))```

This same logic goes for any other classes in this library which store data on a GPU. At instantiation, you tell it what hardware the data should reside in. 


# Sample Code (C#)
1. Generating an Arange
In this sample code, we will generate a vector of a series of numbers of equal increments between a lower and upper bound.  
```
// Generates an instance of a GPU device on which calculations will be performed 
GPU gpu = new GPU();

// Vector containing our series of numbers from -5 to 6 (up to but excluding 6) with +1 increments
Vector vector = Vector.Arange(gpu, -5, 6, 1);

// To display the vector in the console/terminal you can simply call
// Not recommended for vectors larger than 200 numbers
vector.Print();
```  
The output should look like this;  
![](https://github.com/MPSQUARK/DataScience/blob/LRU_Test_Branch/Wiki_Images/sample01.png)  




