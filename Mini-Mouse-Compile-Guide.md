Installing Mbed CLI
You can get the latest stable version of Mbed CLI through pip by running:
$ git clone https://github.com/ARMmbed/mbed-cli
$ python setup.py install
$ mkdir MiniMouse
$ cd MiniMouse
$ git clone https://github.com/LoRaWanMiniMouse/Mini-Mouse.git
$ cd Mini-Mouse/
optional switch branch
$ git checkout dev

$ mbed new Mini-Mouse/
$ mbed compile -c -t GCC_ARM -m NUCLEO_L476RG --source MinimouseSrc/ --source radio/ --source UserCode/ --source mbed-os  --profile mbed-os/tools/profiles/release.json

$ cp ./BUILD/NUCLEO_L476RG/GCC_ARM/MinimouseSrc.bin /media/****/NODE_L476RG/.


