## Linux 64 bits (tested on Ubuntu 16.04 and 18.04)

1) Install the dependencies: `sudo apt-get install python-wxgtk3.0 python-numpy python-scipy python-pil python-matplotlib python-skimage python-nibabel python-serial python-psutil python-vtk6 python-vtkgdcm python-gdcm cython python-concurrent.futures python-configparser` 

2) Enter on invesalius3 folder and execute: `python setup.py build_ext --inplace`

It's possible to use wxPython4. First you need to install it:

`sudo apt install python-wxgtk4.0`

Then export `$PYTHONPATH` env variable to use wxpython4:

`export PYTHONPATH=/usr/lib/python2.7/dist-packages/wxPython-4.0.1-py2.7-linux-amd64.egg`

3) Run InVesalius: python app.py