Welcome to the pagoda wiki!

### Building Locally

Build ODE:
```bash
git clone https://github.com/EmbodiedCognition/py-sim
cd py-sim/ode
svn checkout -r 1939 http://svn.code.sf.net/p/opende/code/trunk opende
cd openode
patch -p0 < ../ode-r1939.patch
./bootstrap
./configure --enable-double-precision --enable-shared --prefix=/path/to/some/local/directory
make -j4
```

Build python bindings for ODE:
```
cd opende/bindings/python
python setup.py build_ext --include-dirs=/path/to/some/local/directory/include --library-dirs=/path/to/some/local/directory/lib
python setup.py install
cd ../../../
```

Install some dependencies
```bash
pip install c3d pyglet
```

Then you should be able to run the following and get a graphics window with the animated figure:
```bash
python examples/cooper.py
```