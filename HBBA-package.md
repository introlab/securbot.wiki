# HBBA
[HBBA](https://github.com/francoisferland/HBBA) is a tool used in the project to control the behavior of the robot. This wiki page explains how to install it and how to use it. 

## Installing HBBA
The installation process of HBBA is describe on the [HBBA git page](https://github.com/francoisferland/HBBA). 

However, if you are using a ARM64 processor, two libraries used by HBBA will cause problems because they are not supported on this architecture type. The first is v8, a JavaScript engine, and the second one is Google OR-Tools.

### V8
The standard installation procedure for v8 uses a debian package with version 3.14. This package is not available for ARM64 and we have not been able to compile it. However, we were able to compile version 3.28. **To use HBBA with v8 3.28, you must checkout the branch v8_328 out of the HBBA repo**.

### Google Or-Tools


## Usage of HBBA in the SecurBot project