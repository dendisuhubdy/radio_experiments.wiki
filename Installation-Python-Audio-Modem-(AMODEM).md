# Installation Python Audio Modem (AMODEM)

1. open terminal linux by hit Ctrl+Alt+t
2. then type ```pip3 install amodem``` and hit enter
3. create symlink python using command ```sudo ln -s /home/$(whoami)/.local/bin/amodem /usr/bin/amodem```
4. exit window terminal, then open terminal again
5. now test that symlink it's success using comand ```amodem --help```
6. if you get output :

```usage: amodem [-h] {send,recv} ... 
Audio OFDM MODEM v1.15.4: 1.0 kb/s (2-QAM x 1 carriers) Fs=8.0 kHz 
positional arguments: 
  {send,recv} 
    send       modulate binary data into audio signal. 
    recv       demodulate audio signal into binary data. 
optional arguments: 
  -h, --help   show this help message and exit
```

it's mean you're success installation python AMODEM
