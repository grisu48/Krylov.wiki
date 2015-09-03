# Installation

You will need the NumMatrix library (not included in the repo) and a current OpenCL SDK.
The Software has been tested with the AMD OpenCL SDK 2.9.1, 3.0 BETA and 3.0 and with the Intel SDK intel-opencl-1.2-4.6.0.92.

## OpenCL SDK

I suggest you use the AMD SDK (also if you are using Intel Hardware) for this project. I had less issues using this package on my Intel i7 processor than with the Intel SDK.

You can download the latest AMD SDK on the AMD Heterogeneous computing website http://developer.amd.com/tools-and-sdks/heterogeneous-computing/

## BiCGStab Solver with OpenCL

The BiCGStab solver (source) is located in the BiCGStab3D_CL/ directory

    cd BiCGStab3D_CL/

All the following instructions take place in that directory.

### Edit the SDK location

Edit the Makefile in the BiCGStab3D_CL/ directory:

    vim Makefile

and edit the AMDSDK_PATH variable. Also use this variable if you are using the Intel OpenCL SDK. This will be edited in a upcoming release.
Some examples or suggestions are already as comments in the makefile

    # This is the path where your AMD OpenCL SDK is located
    AMDSDK_PATH=/opt/AMDAPPSDK-3.0
    # Choose the path that matches you. The follwoing lines are some examples:
    #AMDSDK_PATH=/opt/AMDAPP
    #AMDSDK_PATH=/opt/intel-opencl-sdk
    #AMDSDK_PATH=/opt/AMDAPPSDK
    #AMDSDK_PATH=/opt/AMDAPP

# Compile

Run a make to compile the project

    make -j4

