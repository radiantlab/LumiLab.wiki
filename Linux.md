Requirements: Python3, pip3

QT6 Base: https://archlinux.org/packages/extra/x86_64/qt6-base/ (Or the package for whichever distribution you have).

Radiance: https://www.radiance-online.org/

hdrgen: http://anyhere.com/

Note: to install radiance and HDRGen, just copy the binaries to its corresponding files. For example, `/usr/local/radiance/bin/pcompos` would go in `/usr/local/bin/`.


***

To run, note that you will need an SSH key set up on your GitHub to access the submodule:

```
$ git clone https://github.com/XiangyuLijoey/HDRICalibrationTool.git
$ cd HDRICalibrationTool
$ git submodule update --init --recursive --remote
$ pip3 install -r requirements.txt
$ python3 main.py
```

After everything is installed, it can simply be run with
```
$ python3 main.py
```