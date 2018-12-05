This manual is for **END USERS**.  
For **DEVELOPERS**, more documentation works need to be done.

# Get the code

To get the code, go the `ydvr` github page and find [release](https://github.com/zhaiyusci/ydvr/releases).  Download the latest version (currently [v1.0.0](https://github.com/zhaiyusci/ydvr/archive/v1.0.0.tar.gz)).  

# Installation
## Pre-request
+ C++ compiler support C++14 standard, like [GCC](https://www.gnu.org/software/gcc/) 5 or higher.

## Untar the file
```bash
tar xzf ydvr-x.y.z.tar.gz
```

## Build the binary file
```bash
make
```

Done. You can add the binary file contained directory to `PATH`.

## Input file
The current version of `ydvr`'s input file is an XML file.  Please use the `dvr.xml` in the directory as an example.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dvrinput>
  <title> CO </title>
  <primitive>100</primitive>
  <podvr>10</podvr>
  <mass massunit="dalton"> 6.856208638000723</mass>
  <a lengthunit="bohr">1.33</a>
  <b lengthunit="bohr">4.3</b>
  <potential number="35" lengthunit="angstrom" energyunit="cm-1">
    0.70000000 278832.975335
    0.75000000 189250.203456
    0.80000000 123037.106674
    0.85000000  76534.087261
    0.90000000  44786.236793
    ...
  </potential>
</dvrinput>
```

Most of them are self-described.  At present, the supported units are `cm-1` and `hartree` for energy and `bohr` and `angstrom` for length.  `primitive` is the number of primitive basis set, which should be large enough(generally 100 is good).  `a` and `b` is the integral range.

After prepare the input file, run
```bash
./ydvr dvr.xml
``` 
and get the result on screen. 

You can use
```bash
./ydvr dvr.xml >output
``` 
to re-direct the output to a text file.