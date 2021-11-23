# C#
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