Benchmark results:

``` ini

BenchmarkDotNet=v0.12.1, OS=ubuntu 18.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET Core SDK=3.1.101
  [Host]     : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT
  Job-YQTPNA : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT

Runtime=.NET Core 3.1  IterationTime=110.0000 ms  

```
|        Method |  N |      Mean |     Error |    StdDev | Ratio | RatioSD |
|-------------- |--- |----------:|----------:|----------:|------:|--------:|
|     **Iterative** |  **1** |  **1.498 ns** | **0.0765 ns** | **0.0850 ns** |  **0.49** |    **0.04** |
|     Recursive |  1 |  3.023 ns | 0.1078 ns | 0.1440 ns |  1.00 |    0.00 |
| TailRecursive |  1 |  2.740 ns | 0.1021 ns | 0.1648 ns |  0.90 |    0.08 |
|               |    |           |           |           |       |         |
|     **Iterative** |  **4** |  **3.300 ns** | **0.1142 ns** | **0.1674 ns** |  **0.43** |    **0.03** |
|     Recursive |  4 |  7.610 ns | 0.1999 ns | 0.2866 ns |  1.00 |    0.00 |
| TailRecursive |  4 |  5.886 ns | 0.1676 ns | 0.2238 ns |  0.78 |    0.04 |
|               |    |           |           |           |       |         |
|     **Iterative** | **16** |  **7.672 ns** | **0.1944 ns** | **0.2161 ns** |  **0.30** |    **0.01** |
|     Recursive | 16 | 25.449 ns | 0.5617 ns | 0.7688 ns |  1.00 |    0.00 |
| TailRecursive | 16 |  8.901 ns | 0.2254 ns | 0.3232 ns |  0.35 |    0.02 |
|               |    |           |           |           |       |         |
|     **Iterative** | **32** | **14.263 ns** | **0.3353 ns** | **0.5510 ns** |  **0.19** |    **0.01** |
|     Recursive | 32 | 75.746 ns | 1.5282 ns | 2.5109 ns |  1.00 |    0.00 |
| TailRecursive | 32 | 14.789 ns | 0.3405 ns | 0.5200 ns |  0.20 |    0.01 |
