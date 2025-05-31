[Home](home) > [Model Development Topics](Model-Development-Topics) > **Floating Point Exceptions**

This topic is under construction, just a stub.

How to activate hardware floating point exceptions to identify model bugs.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 

### Introduction and outline

Content to follow.

[[back to topic contents]](#topic-contents)

```
Warning : model will fault on division by zero with fp_exceptions = on
```

```
C:\Development\X\ompp\models\RiskPaths_extra\ompp\bin\RiskPaths_extra.exe (process 64420) exited with code -1073741682 (0xc000008e).
```


Windows (cmd or ps):
```
C:\Development\X\ompp\models\RiskPaths_extra\ompp\bin>RiskPaths_extra
2025-05-30 22:13:22.677 RiskPaths_extra
2025-05-30 22:13:22.684 Model version  : 3.0.0.0
2025-05-30 22:13:22.686 Model created  : 2025-05-30 21:41:32.533
2025-05-30 22:13:22.687 Model digest   : 652f1e74e727a20fc803ce928a75b3bc
2025-05-30 22:13:22.689 OpenM++ version: Development version (build from source code)
2025-05-30 22:13:22.690 OpenM++ build  : Windows 64 bit Release
2025-05-30 22:13:22.691 OM_ROOT=C:/Development/X/ompp
2025-05-30 22:13:22.692 Model build    : Windows 64 bit Release
2025-05-30 22:13:22.693 Prepare fixed and missing parameters
2025-05-30 22:13:22.694 Run: 2025_05_30_22_13_22_632
2025-05-30 22:13:22.708 Run: 104 RiskPaths_extra_Default
2025-05-30 22:13:22.710 Warning : model can expose microdata at run-time with output_microdata = on
2025-05-30 22:13:22.711 Warning : model will fault on division by zero with fp_exceptions = on
2025-05-30 22:13:22.712 Get scenario parameters for process
2025-05-30 22:13:22.714 member=0 Bind scenario parameters
2025-05-30 22:13:22.716 member=0 Predicted memory required = 0 MB per parallel sub and 0 MB per instance
2025-05-30 22:13:22.718 member=0 Compute derived parameters
2025-05-30 22:13:22.719 member=0 Prepare for simulation
2025-05-30 22:13:22.721 member=0 Simulation progress=0% cases=0
2025-05-30 22:13:22.722 Welcome to the RiskPaths model!
```

Visual Studio:
```
2025-05-30 22:18:13.902 RiskPaths_extra
2025-05-30 22:18:13.910 Model version  : 3.0.0.0
2025-05-30 22:18:13.912 Model created  : 2025-05-30 22:17:59.802
2025-05-30 22:18:13.913 Model digest   : 652f1e74e727a20fc803ce928a75b3bc
2025-05-30 22:18:13.914 OpenM++ version: Development version (build from source code)
2025-05-30 22:18:13.915 OpenM++ build  : Windows 64 bit Release
2025-05-30 22:18:13.916 OM_ROOT=C:/Development/X/ompp
2025-05-30 22:18:13.917 Model build    : Windows 64 bit Release
2025-05-30 22:18:13.918 Prepare fixed and missing parameters
2025-05-30 22:18:13.919 Run: 2025_05_30_22_18_13_860
2025-05-30 22:18:13.930 Run: 102 RiskPaths_extra_Default
2025-05-30 22:18:13.931 Warning : model can expose microdata at run-time with output_microdata = on
2025-05-30 22:18:13.932 Warning : model will fault on division by zero with fp_exceptions = on
2025-05-30 22:18:13.934 Get scenario parameters for process
2025-05-30 22:18:13.937 member=0 Bind scenario parameters
2025-05-30 22:18:13.938 member=0 Predicted memory required = 0 MB per parallel sub and 0 MB per instance
2025-05-30 22:18:13.939 member=0 Compute derived parameters
2025-05-30 22:18:13.940 member=0 Prepare for simulation
2025-05-30 22:18:13.942 member=0 Simulation progress=0% cases=0
2025-05-30 22:18:13.944 Welcome to the RiskPaths model!

C:\Development\X\ompp\models\RiskPaths_extra\ompp\bin\RiskPaths_extra.exe (process 26972) exited with code -1073741682 (0xc000008e).
Press any key to close this window . . .
```



Linux (gcc):
```
$ ./RiskPaths_extra
2025-05-30 22:10:53.941 RiskPaths_extra
2025-05-30 22:10:53.973 Model version  : 3.0.0.0
2025-05-30 22:10:53.973 Model created  : 2025-05-30 21:32:30.476
2025-05-30 22:10:53.975 Model digest   : 652f1e74e727a20fc803ce928a75b3bc
2025-05-30 22:10:53.976 OpenM++ version: Development version (build from source code)
2025-05-30 22:10:53.977 OpenM++ build  : Linux Release 
2025-05-30 22:10:53.978 OM_ROOT=/mnt/hgfs/X/ompp
2025-05-30 22:10:53.979 Model build    : Linux Release 
2025-05-30 22:10:53.980 Prepare fixed and missing parameters
2025-05-30 22:10:53.983 Run: 2025_05_30_22_10_53_928
2025-05-30 22:10:54.023 Run: 103 RiskPaths_extra_Default
2025-05-30 22:10:54.024 Warning : model can expose microdata at run-time with output_microdata = on
2025-05-30 22:10:54.025 Warning : model will fault on division by zero with fp_exceptions = on
2025-05-30 22:10:54.026 Get scenario parameters for process
2025-05-30 22:10:54.034 member=0 Bind scenario parameters
2025-05-30 22:10:54.035 member=0 Predicted memory required = 0 MB per parallel sub and 0 MB per instance
2025-05-30 22:10:54.037 member=0 Compute derived parameters
2025-05-30 22:10:54.037 member=0 Prepare for simulation
2025-05-30 22:10:54.038 member=0 Simulation progress=0% cases=0
2025-05-30 22:10:54.039 Welcome to the RiskPaths model!
Floating point exception
```




![Example debug session](./images/model_development/floating-point-exceptions_1_2025-05-30.png "Example debug session")

