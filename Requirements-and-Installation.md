Mbrole now offers a command line interface package that can be used to run your own analysis locally. 

# Dependencies for contribuiting to developing

In order to run mbrole-cli, these packages need to be installed
* Python3 >= 3.13.0
* matlotlib >= 3.10.8
* numpy >= 2.4.0
* pandas >= 2.3.3
* scipy >= 1.16.3
* tqdm >= 4.67.1

# Installation

The intended way to install mbrole-cli is via PyPi, however, it is not yet available there. The current installation process is:

1) Download or clone the repository

```
    git clone https://github.com/Fabian-RY/mbRole/
    cd mbrole
```

2) Install the package, either in your system or in a virtual environment

```
    pip install .
```

3) Run mbrole-cli command to check installation was complete

```
   mbrole-cli -h
```

This section will be updated as soon as the package is available