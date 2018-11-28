This guide is based on **High Sierra**. This first step is the installation of **homebrew**. Access the homebrew site to know how to [install it](http://brew.sh/).

We recommend to install the python3 from brew:

	brew install python3
	
Install **wxPython**:

	pip3 install wxpython
	
Install **Swig**, **CMake**, **GCC** and **Cython**. They'll be need to compile other libraries:

	brew install swig
	brew install cmake
	brew install gcc
	pip3 install cython

Install **numpy**, **scipy**, **scikit-image**, **Pillow**, **Pyserial**, **PSUtil**, **nibabel** and **configparser** using pip:

	pip3 install numpy
	pip3 install scipy
	pip3 install scikit-image
	pip3 install Pillow
	pip3 install pyserial
	pip3 install psutil
	pip3 install nibabel
	pip3 install configparser
	
Install **VTK** and **GDCM**:

	brew install vtk --without-python@2 --with-python3
	brew install --with-python https://gist.githubusercontent.com/tfmoraes/a2ac6207af03f89e94b93cd521012c95/raw/6f749845c1f84ba5bc54ed950bb82d3db17d8997/gdcm.rb
	
Clone **InVesalius 3** using git and compile the cython packages used by InVesalius:

	git clone https://github.com/invesalius/invesalius3.git
	cd invesalius3
	export CC=/usr/local/bin/gcc
	export CXX=/usr/local/bin/g++
	export CPP=/usr/local/bin/cpp
	python3 setup.py build_ext --inplace # Using gcc to compile because of lack of openmp in clang.
	
Now your system is ready to run InVesalius directly from the source code. Just enter in the InVesalius 3 source and run it.

	cd invesalius3
	python3 app.py