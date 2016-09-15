This guide is based on **El capitain**. This first step is the installation of **homebrew**. Access the homebrew site to know how to [install it](http://brew.sh/).

We recommend to install the python from brew:

	brew install python
	
Install **wxPython**:

	brew install wxpython
	
Install **Swig**, **CMake**, **GCC** and **Cython**. They'll be need to compile other libraries:

	brew install swig
	brew install cmake
	brew install gcc
	pip install cython

Install **numpy**, **scipy**, **scikit-image**, **Pillow**, **Pyserial**, **PSUtil**, **nibabel** and **futures** using pip:

	pip install numpy
	pip install scipy
	pip install scikit-image
	pip install Pillow
	pip install pyserial
	pip install psutil
	pip install nibabel
	pip install futures

	
Now tap the [Homebrew-science](http://brew.sh/homebrew-science/) formulas:

	brew tap homebrew/science
	
Install **VTK** and **GDCM**:

	brew install vtk --c++11
	brew install gdcm --with-python --with-vtk
	
Install [**Python-CASmoothing**](https://github.com/tfmoraes/python-casmoothing):

	git clone https://github.com/tfmoraes/python-casmoothing.git
	cd python-casmoothing
	mkdir build
	cd build
	cmake .. -DPYTHON_INCLUDE_DIR=/usr/local/Frameworks/Python.framework/Versions/2.7/Headers/ -DPYTHON_LIBRARY=/usr/local/Frameworks/Python.framework/Versions/2.7/lib/libpython2.7.dylib
	make
	make install
	
	
Clone **InVesalius 3** using git and compile the cython packages used by InVesalius:

	git clone https://github.com/invesalius/invesalius3.git
	cd invesalius3
	CC=gcc-5 python setup.py build_ext --inplace # Using gcc to compile because of lack of openmp in clang.
	
Now your system is ready to run InVesalius directly from the source code. Just enter in the InVesalius 3 source and run it.

	cd invesalius3/invesalius
	python invesalius.py