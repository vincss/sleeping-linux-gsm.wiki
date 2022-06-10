To use V-Rising with sleeping-linux-gsm without LinuxGSM (in fact)...

* Install Wine
* Make a nice folder, for example: /home/user/vrising
* Download steamcmd
* Install VRising: 
```
wine steamcmd.exe +force_install_dir "C:\VRisingServer" +login anonymous +app_update 1829350 validate +quit
```
* Start and customize VRising, put the following in a .sh file, and make it executable (chmod +x start.sh) :
```
rm -r /tmp/.X0-lock
cd ~/.wine/drive_c/vrisingserver/
Xvfb :0 -screen 0 1024x768x16 & \
DISPLAY=:0.0 wine cmd /c "VRisingServer.exe -persistentDataPath ./aworld -serverName AName -saveName aworld -gamePort 9999 -queryPort 9998"
```
* Start sleeping-linux-gsm for the first time, so it creates the settings file.
* Editing the config file :
```
servers:
  - displayName: VRising
    port: 9999
    startCmd: "./start.sh"
    asyncStart: true
    stopCmd: "killall -s SIGINT VRisingServer.exe"
    workingDirectory: /home/user/vrising
```
