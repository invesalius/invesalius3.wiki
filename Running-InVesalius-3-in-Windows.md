# Windows (tested on Windows 10 64 bits)

## Prerequisites
- Python3 (We are using the version 3.7).
- Visual Studio (We are using the 2019 community edition).
  - It's possible to install using [chocolatey](https://chocolatey.org/):
     ```shell
      choco install -y visualstudio2019buildtools
      choco install -y visualstudio2019-workload-vctools
     ```
- Download InVesalius source code.
   ```bash
   git clone --recurse-submodules https://github.com/invesalius/invesalius3
   ```

## Python libs

Install InVesalius main dependencies (**WXPython**, **numpy**, **scipy**, **scikit-image**, **ImageIO**, **H5Py**, **Pillow**, **Pyserial**, **PSUtil**, **nibabel**, **configparser**, **PyPubsub**, **plaidml** and **Cython**) using pip:

```shell
pip install -r requirements.txt
```

If you pretend to use neuronavigation install the wrappers to the tracking devices:

```shell
pip install pyclaron polhemusFT polhemus pypolaris
```

To take advantage of the real-time tractography computation during neuronavigation, the package [Trekker](https://dmritrekker.github.io/) is required. The following command downloads and install the pre-generated wheel for Python 3.7:

```shell
pip install https://github.com/dmritrekker/trekker/raw/master/binaries/Trekker-0.7-cp37-cp37m-win_amd64.whl
```

## Compiling InVesalius

Some algorithms of InVesalius are written in Cython for performance. It's needed to compile them. Open the command prompt of your Visual Studio and go to the InVesalius source, then compile using this command:

```shell
python setup.py build_ext --inplace
```

## Running InVesalius:

Inside InVesalius source code run: 
```
python app.py
```