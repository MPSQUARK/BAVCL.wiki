# Generating a 2D Vector

In this sample code, we will construct a 2D vector using hardcoded values. 
```
using BAVCL;

GPU gpu = new GPU();

// Create a predefined 2D vector with 4 columns
Vector vector2D = new Vector(gpu, new float[12] {1f,2f,3f,4f,5f,6f,7f,8f,9f,10f,11f,12f}, 4);

vector2D.Print();
```
![Simple 2D Vector](https://github.com/MPSQUARK/BAVCL/blob/master/Wiki_Images/simple2Dvector.png)