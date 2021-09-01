## PCE 

### Install PCE
Dowaload and extract [source](http://www.hampa.ch/pub/pce/pre/pce-20210822-a44e8472/pce-20210822-a44e8472.tar.gz)

Compile it
```shell
./configure –prefix=<TARGET_FOLDER>
make
sudo make install
pce-ibmpc -V
```

### Get MINIX source 

Download and extract [source](http://www.hampa.ch/pub/pce/pre/pce-20210822-a44e8472/machines/pce-20210822-a44e8472-ibm-xt-minix-1.1.zip)

### Execute MINIX

In source folder, execute
`pce-ibmpc -v -c pce-5160.cfg -l pce.log -g mda -r`

Warning:
- you'll get a QWERTY keyboard
- mouse input is captured, type Ctrl Alt F1 to exit
