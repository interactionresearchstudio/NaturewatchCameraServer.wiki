This is a list of modifications and steps taken to set up Raspbian correctly.

- Do not use NOOBS, begin with vanilla Raspbian
- Remove libreoffice and wolfram to conserve space with `sudo apt-get remove --purge libreoffice-*` and `sudo apt-get remove --purge wolfram-engine`
- Compile OpenCV for Stretch according to [this tutorial](https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/)
- Install `picamera[array]` for Python 3
- Install imutils for Python 3

### Crontab
    @reboot python /home/pi/config_file_checker.py >/home/pi/filechecker.log 2>/home/pi/filechecker.err && python /home/pi/CameraServer/NaturewatchCameraServer.py >/home/pi/camserver.log 2>/home/pi/camserver.err &`