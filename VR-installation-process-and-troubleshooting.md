# GENERAL VR INSTALLATION PROCESS (WINDOWS)
- if you have a Geforce GPU, install latest nvidia GPU drivers https://developer.nvidia.com/gameworks-vr-driver-support
- restart computer
- install Oculus Runtime 0.8 (uninstall and reinstall if you already installed it before)
- restart computer
- plug in the DK2 USB and HDMI (you don't need the camera yet)
- open Oculus Config Utility, make sure it detects the DK2
- if it detects DK2, create a user profile (press "+" at bottom of the window)
- when you have a user profile, you can now try "Demo Scene"

## WINDOWS TROUBLESHOOTING
- if you have any "DisplayLink" drivers installed, uninstall them
- if you have any Nvidia 3D / surround settings enabled, disable it

# WINDOWS, NUCLEAR OPTION: use old runtime and old Unity version from 2014 (it won't be pretty, but it will work)
- uninstall any previous Oculus runtime
- install Oculus runtime 0.4.4 https://developer.oculus.com/downloads/pc/0.4.4-beta/Oculus_Runtime_for_Windows/
- in a separate folder from your Unity 5 installation, install Unity 4.x http://unity3d.com/get-unity/download/archive
- download the Oculus 0.4.4 Unity integration https://dl.dropboxusercontent.com/u/19887116/ovr_0.4.4_unity.zip, then unzip the .unitypackage
- open Unity 4.x, make a new project, then import the .unitypackage (Import > Custom Package)

# MAC OSX TROUBLESHOOTING: 

### "Health and Safety warning does not disappear when playing in Unity" >> how to disable the warning

1) in MAC OSX terminal, type:
launchctl setenv Oculus_LibOVR_HSWToggleEnabled 1

2) then in Oculus Config Util, click "Advanced" button
and disable the Health Safety Warning checkbox