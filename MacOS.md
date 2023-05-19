1. Open Terminal. 
2. Find the desired location for installation. For example, ` cd Desktop ` would lead you to your desktop. 
3. Now you are at your desired install location, copy each line of the follow code one line by one line. Note: do not clude the `$`, it indicates the start of a new line. 

```
$ git clone https://github.com/XiangyuLijoey/HDRICalibrationTool.git
$ cd HDRICalibrationTool
$ git submodule update --init --recursive --remote
$ pip3 install -r requirements.txt
$ python3 main.py
```

$ python3 main.py