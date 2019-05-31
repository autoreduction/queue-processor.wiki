There are some special requirements to run the ENGINX reduction script on a cloud instance. The first requirement is to set your PYTHONPATH as follows:

```
export PYTHONPATH=$PYTHONPATH:/opt/Mantid/scripts
```

You also need to create a \_\_init\_\_.py file in /opt/Mantid/scripts/Engineering so that Python recognises it as a module.

Then update Mantid.user.properties to have its datasearch.directories point at cycles 15/1 and 14/3 for ENGINX, in addition to the current cycle.

The reduction script requires an X server to be installed and running, although no user input is required so we will just install a dummy video driver:

```
yum install xorg-x11-server-Xorg xorg-x11-drv-dummy
```

Create a configuration for the dummy driver in dummy-1920x1080.conf as follows:

```
Section "Monitor"
  Identifier "Monitor0"
  HorizSync 28.0-80.0
  VertRefresh 48.0-75.0
  # https://arachnoid.com/modelines/
  # 1920x1080 @ 60.00 Hz (GTF) hsync: 67.08 kHz; pclk: 172.80 MHz
  Modeline "1920x1080_60.00" 172.80 1920 2040 2248 2576 1080 1081 1084 1118 -HSync +Vsync
EndSection
Section "Device"
  Identifier "Card0"
  Driver "dummy"
  VideoRam 256000
EndSection
Section "Screen"
  DefaultDepth 24
  Identifier "Screen0"
  Device "Card0"
  Monitor "Monitor0"
  SubSection "Display"
    Depth 24
    Modes "1920x1080_60.00"
  EndSubSection
EndSection
```

Then you can start up the X server:

```
X -config dummy-1920x1080.conf &
```

Set the DISPLAY environment variable to point at the configured display port, normally 0:

```
export DISPLAY=:0
```

Now you should be able to successfully reduce ENGINX runs.