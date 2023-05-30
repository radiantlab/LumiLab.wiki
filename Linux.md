## Requirements: 

- [Python3](https://www.python.org/downloads/)

- [Pip3](https://pypi.org/project/pip/)

- [QT6 Base](https://archlinux.org/packages/extra/x86_64/qt6-base/) (Or the package for whichever distribution you have: [arch](https://archlinux.org/packages/extra/x86_64/qt6-base/))

- [Radiance](https://www.radiance-online.org/)

- [HDRGen](http://anyhere.com/)

Note: to install radiance and HDRGen, just copy the binaries to its corresponding files in root. For example, `<unzipped radiance root>/usr/local/radiance/bin/pcompos` would go in `/usr/local/bin/pcompos`.

## Run

To run, note that you will need an [SSH key set up on your GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to access the submodule.

```
$ git clone https://github.com/XiangyuLijoey/HDRICalibrationTool.git
$ cd HDRICalibrationTool
$ git submodule update --init --recursive --remote # SSH key needed for this step
$ pip3 install -r requirements.txt
$ python3 main.py
```

After everything is installed, it can simply be run with
```
$ python3 main.py
```