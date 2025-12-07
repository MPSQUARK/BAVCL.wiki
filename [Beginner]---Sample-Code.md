# Creating a predefined Vector

In this sample code, we will simply construct a vector using hardcoded values. 
This can be useful for creating a default Vector.
```C#
using BAVCL;
using BAVCL.Services;

// Generates an instance of a GPU device on which calculations will be performed 
GPU gpu = GPUManager.Default;

// To construct a vector with default params, pass in the GPU object and 
// the T[] where T, in this case, is of type float
Vector deafultVector = new Vector(gpu, new float[9] { 1f, 1f, 2f, 3f, 5f, 8f, 13f, 21f, 34f });

// To display the vector in the console/terminal you can simply call
vector.Print();
```
The output should look something like this;  

![Predefined Vector Sample](https://github.com/MPSQUARK/BAVCL/blob/master/Wiki_Images/predefinedSample.png)


# Generating an Arange

In this sample code, we will generate a vector of a series of numbers of equal increments between a lower and upper bound.  
```C#
using BAVCL;
using BAVCL.Services;

// Generates an instance of a GPU device on which calculations will be performed 
GPU gpu = GPUManager.Default;

// Vector containing our series of numbers from -5 to 6 (up to but excluding 6) with +1 increments
Vector vector = Vector.Arange(gpu, -5, 6, 1);

// To display the vector in the console/terminal you can simply call
// Not recommended for vectors larger than 200 numbers
vector.Print();
```  
The output should look something like this;

![Arange Sample](https://github.com/MPSQUARK/BAVCL/blob/master/Wiki_Images/ArangeSample.png)