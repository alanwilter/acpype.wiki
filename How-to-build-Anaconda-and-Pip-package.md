## **Anaconda Package**
To build the package, it is necessary to have Ananconda installed. The files needed to build the package are located in the _recipe_ folder. After Acpype script modifications, it is necessary to replace the _‘version:’_ field in the meta.yaml files and ‘version =‘ in the setup_conda.py file. In setup_conda.py you can change the classifiers if, for example, the python version is changed.
To create the tar.bz2 file it is necessary to be in the same directory where the acpype folder is located. The command _'conda build –c acpype acpype'_ build the package. The package will be available in the anaconda3/conda-bld/Linux-64 folder (if using the Linux platform). Conversions to another platform can be done using the command:
_'conda convert –platform osx-64 acpype-xxxx.xx.xx.xx-py37_0.tar.bz2'_ (To convert to 64-bit OSX)
_'conda convert –platform linux-64 acpype-xxxx.xx.xx.xx-py37_0.tar.bz2'_ (To convert to 64-bit Linux)
To upload to the Anaconda Cloud server:
Use the _‘anaconda login’_ command to connect to the server;
Enter credentials;
Use the anaconda upload command to send to the server:
_'anaconda upload ~/linux-64/acpype-xxxx.xx.xx.xx.py37_0.tar.bz2'_
_'anaconda upload ~/osx-64/acpype-xxxx.xx.xx.xx-py37_0.tar.bz2'_

## **Pip package**
To update the pip package, it is only necessary to modify the _'updated ='_ field with the latest version in the Acpype script.
When typing the command _'pip install git+https://github.com/alanwilter/acpype.git'_ the WHL file is automatically built into a temporary folder and then installed.
