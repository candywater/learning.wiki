### pip use gcc

https://stackoverflow.com/questions/75736939/error-could-not-build-wheels-for-python-ldap-which-is-required-to-install-pypr
https://stackoverflow.com/questions/3297254/how-to-use-mingws-gcc-compiler-when-installing-python-package-using-pip
https://stackoverflow.com/questions/44418343/compiling-cythons-helloworld-example-dont-know-how-to-compile-c-c-code-on-p

>    install MinGW with C++ Compiler option checked
>    add C:\MinGW\bin to your PATH
>    in PYTHONPATH\Lib\distutils, create a file distutils.cfg and add these lines:

```
[build]
compiler=mingw32
```
```
[build]
compiler = mingw-w64
```
```
pip install --global-option build_ext --global-option --compiler=mingw32 -r .\requirements.txt
```