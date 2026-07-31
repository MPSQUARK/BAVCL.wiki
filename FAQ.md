# FAQ

## 1. How to fix `KernelNotCompiledException`?

Check the 'Module' of the function you are trying to call. Make sure that you run `KernelModuleLoader.Load<T>(gpu, [domains/workloads])` for the Type `T` and the Domain corresponding to the 'Module'.
Example:
```csharp
GPU gpu = GPUManager.Default;

Vector3 vec1 = new(gpu, [1,2,3,4,5,6]);
Vector3 vec2 = new(gpu, [7,8,9,10,11,12]);
Vector dotProduct = vec1.Dot(vec2); // <-- This will throw `KernelNotCompiledException`
```
The `Dot` product method belongs in the GeometricModule, which is not loaded by default. You must either load the Geometric 'Workload' or 'Domain' onto your gpu.
Example:
```csharp
GPU gpu = GPUManager.GetGPU();
KernelModuleLoader.Load<float>(gpu, [..KernelWorkloads.Default, ..KernelWorkloads.Geometry] );

Vector3 vec1 = new(gpu, [1,2,3,4,5,6]);
Vector3 vec2 = new(gpu, [7,8,9,10,11,12]);
Vector dotProduct = vec1.Dot(vec2);
```

## 2. What is the difference between a 'Domain' and 'Workload'?

Domains define bundles of gpu kernels, so that ONLY the ones you need get compiled. 
Workloads are collections of Domains which come bundled together by field of use.
Examples:
Default Workload -> Includes typical general use kernels for Vector, like Arithmetic and Masking
Geometric Workload -> Includes kernels useful for graphics rendering, processing, and geometries.

