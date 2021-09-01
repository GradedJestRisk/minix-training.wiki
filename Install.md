

## PCE 
### Install PCE
http://www.hampa.ch/pub/pce/pre/pce-20210822-a44e8472/pce-20210822-a44e8472.tar.gz

```shell
./configure –prefix=<TARGET_FOLDER>
make
make install
```

### Get MINIX source 
Download source 
http://www.hampa.ch/pub/pce/pre/pce-20210822-a44e8472/machines/pce-20210822-a44e8472-ibm-xt-minix-1.1.zip

### Execute MINIX
Display « .bat » file content, should be 
```pce-ibmpc -v -c pce-5160.cfg -l pce.log -g cga -r```

Run it