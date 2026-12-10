# Next version
- Filepickers will use the new upstream code, which uses XDG Desktop Portals through libsdl3. When a filepicker is open, this won't block the mainthread so you can't be forced logged out by the simulator due to timeout by not picking a file/dir in time. Another nice thing is, it uses whatever widget toolkit (ie. GTK, QT etc) you installed as desktop portal.

# Changes over official Firestorm
- Reduce avatar bakes to 1024x1024 for faster viewer side baking (in OpenSimulator)
- Option to use the default rear view camera while sat down (great for people who use a custom/realistic camera)
- File pickers on linux use (the inbuilt) FLTK instead of GTK2
- File pickers on linux remember the last used folder; if that doesn't exist or isn't mounted, it will default to your linux home folder instead
- File pickers on linux close after selecting a file or dir
- Supports real waves on DreamGrid and recent OpenSim master


# Windows anti-virus exclusions
When these are not excluded, it may lead to reduced performance and even crashes:
- file ```C:\Program Files\FirestormOS-lickx\FirestormOS-lickx.exe```
- file ```C:\Program Files\FirestormOS-lickx\slplugin.exe```
- file ```C:\Program Files\FirestormOS-lickx\SLVoice.exe```
- file ```C:\Program Files\FirestormOS-lickx\llplugin\dullahan_host.exe```
- folder ```C:\Users\yourname\AppData\Local\FirestormOS_x64``` (it's your cache)

# Installing Firestorm in Linux
- Open a Terminal
- Navigate to your Downloads: ```cd ~/Downloads```
- ```tar xvf Phoenix-FirestormOS``` (press ```<tab>``` until it autocompletes the filename, then press ```<enter>```)
- cd Phoenix-FirestormOS (again ```<tab>``` followed by ```<enter>```)
- Install it system-wide for all users: ```sudo ./install.sh```
- Just press enter on any questions asked to accept the defaults
- Navigate to Downloads again ```cd ~/Downloads```
- Remove installation folder ```rm -R Phoenix-FirestormOS``` (```<tab>``` followed by ```<enter>```)
- Remove the installation archive ```rm Phoenix-FirestormOS*.xz```

# Open SLURLs from Firefox web-browser on Linux
Type ```about:config``` in the addressbar, then add these:
- ```network.protocol-handler.external.secondlife```, type ```boolean```, value ```true```
- ```network.protocol-handler.app.secondlife```, type ```string```, value ```/opt/firestorm-install/etc/handle_secondlifeprotocol.sh```
- ```network.protocol-handler.expose.secondlife```, type ```boolean```, value ```true```

Do the same for HOP URLs which are popular in OpenSim:
- ```network.protocol-handler.external.hop```, type ```boolean```, value ```true```
- ```network.protocol-handler.app.hop```, type ```string```, value ```/opt/firestorm-install/etc/handle_secondlifeprotocol.sh```
- ```network.protocol-handler.expose.hop```, type ```boolean```, value ```true```

After you added the protocols, they will be listed in the settings: ```Firefox Settings->Downloads->Files and Applications``` where you can easily (re)select a viewer to open them with (Cool VL Viewer uses a different method which will also be listed there if installed).

The first time you click an SLURL, Firefox may ask whether you want to always use ```handle_secondlifeprotocol.sh``` to open SLURLS. Click ```Always```.

# Compile instructions linux
First setup a python venv for autobuild according to the docs, and any other dependencies such as fmod. Be sure to compile with gcc 13 or 14, it won't compile with a newer gcc (you can have multiple versions of gcc installed).
```
source ../venv-firestorm/bin/activate
export CC=/usr/bin/gcc-14
export CXX=/usr/bin/g++-14
export AUTOBUILD_CONFIG_FILE=my_autobuild.xml
autobuild configure -A 64 -v -c ReleaseFS_open -- --fmodstudio --package --avx2 --chan lickx -DLL_TESTS:BOOL=FALSE -DUSE_OPENAL:BOOL=FALSE -DUSE_SDL1:BOOL=FALSE
autobuild build -A 64 -c ReleaseFS_open --no-configure
```
This configuration ensures gtk2 is not used at all.

# Realistic camera
This is the camera I personally use, tune to your own taste. Click camera icon topright, then the button 'Position' and you can fill these in. Then save as preset.
```
Camera offset: -2.000 / 0.000 / 0.100 (debug setting 'CameraOffsetRearView')
Focus offset: 1.000 / 0.000 / 0.250 (debug setting 'FocusOffsetRearView')
```
Pretty much all creations with scripted sit targets (cars, beds, chairs etc) assume you use 'Default rear camera'. This causes undesired camera angles when you use a custom/realistic camera while sitting down, sometimes the camera will even go underground. Prevent this from happening with ticking the new option ```Use the default camera position while sitting on an object``` in ```Preferences->Move & View```.

# Vivox in Linux
Vivox is only available for OpenSim, SL uses webrtc and should work out of the box. Some OpenSim grids are now migrating to webrtc.
```
sudo dpkg add architecture i386
sudo apt install lib32z1 libidn12:i386 libuuid1:i386 libsndfile1:i386 libstdc++6:i386 libortp9:i386 libortp-dev:i386 libpulse0:i386
cd /usr/lib/i386-linux-gnu
sudo ln -s libidn.so.12 libidn.so.11
cd /opt/firestorm-install/bin
ldd SLVoice
```
Confirm the ```ldd``` command doesn't print any 'not found', then restart Firestorm