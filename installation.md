## Installation manual

`vol2bird` has been tested on Linux (Ubuntu) and Mac OSX (Yosemite). There is no support for Windows.

`vol2bird` has two dependencies:
* the library `RAVE`, which contains functions to read/write files in OPERA HDF5 formate (ODIM_h5). `RAVE`  is part of the Baltrad toolbox software package.
* the library `confuse`, which takes care of reading configuration files of `vol2bird`.

### Installing RAVE from source
To install RAVE as a stand-alone library, clone two baltrad repositories:

```
git clone git://git.baltrad.eu/rave.git
git clone git://git.baltrad.eu/hlhdf.git
```

Follow the installation instructions of each of these two repositories.

To compile `RAVE` on Mac OSX, one edit needs to be made:
Edit the file `def.mk` in the root directory of the `hlhdf` install directory, and change the `LDSHARED` variable from  `-bundle` into `-dynamiclib`

### Installing `confuse`
On Mac OSX can be installed with Macports:
```
port install libconfuse
```



####Ubuntu 
```
./setup --prefix=/opt/baltrad --subsystems=STANDALONE_RAVE
port install numpy-27
```
