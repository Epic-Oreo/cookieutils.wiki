# Installation

Download
--------
If you are running on replit see [replit instructions](https://github.com/Epic-Oreo/cookieutils/wiki/Installation#replit)
```console
pip install cookieutils
```
Then if you are on **windows** you have to run
```console
pip install pynput
```

after this is done see [Usage Link]()


Replit
-------
If you are going to run a program on replit the steps are a little difrent

first you need to go too upper part of the Files section and click the 3 dots

![Alt](https://i.ibb.co/r2QLb0t/download.png)

then click show hidden files

![Alt](https://i.ibb.co/cF7KRL9/image.png)

from there you will be able to access a file called ".replit". click on this file and scroll all the way to the bottom. You should see something that looks like
```python
ignoredPackages = ["unit_tests"]
```
you need to add "pynput" to the ignoredPackages list. After it will look like 
```python
ignoredPackages = ["unit_tests", "pynput"]
```
after this you can run the program and see if there are no errors.