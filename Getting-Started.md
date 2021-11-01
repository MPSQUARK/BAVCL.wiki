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
- Memory Cap : Which 


# Getting Started - Vectors

This library has currently 2 types of vectors, with more to come. Creating any Vector class will require you to pass a GPU object as an input parameter and any calculations performed on the vector will be performed on that GPU device.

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




