This guide is based on **High Sierra**. This first step is the installation of **homebrew**. Access the homebrew site to know how to [install it](http://brew.sh/).

We recommend to install the python3 from brew:

	brew install python3

Install **OpenMP** and **Cython**. They'll be needed to compile other libraries:

	brew install libomp
	pip3 install cython
	
Install **wxpython**, **numpy**, **scipy**, **imageio**, **scikit-image**, **Pillow**, **Pyserial**, **PSUtil**, **nibabel**, **configparser** and **H5py** using pip:

	pip3 install wxpython
	pip3 install numpy
	pip3 install scipy
	pip3 install imageio
	pip3 install scikit-image
	pip3 install Pillow
	pip3 install pyserial
	pip3 install psutil
	pip3 install nibabel
	pip3 install configparser
	pip3 install h5py
	
Install **VTK** and **GDCM**:

	brew install vtk
	brew install gdcm

Clone **InVesalius 3** using git and compile the cython packages used by InVesalius:

	git clone https://github.com/invesalius/invesalius3.git
	cd invesalius3
	python3 setup.py build_ext --inplace
	
Now your system is ready to run InVesalius directly from the source code. Just enter in the InVesalius 3 source and run it.

	cd invesalius3
	python3 app.py