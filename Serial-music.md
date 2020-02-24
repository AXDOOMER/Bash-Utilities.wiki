Setup your serial port in a mode to send raw data with a bitrate high enough:
```
stty -F /dev/ttyUSB0 115200
stty -F /dev/ttyUSB0 raw
stty -F /dev/ttyUSB0 -echo -echoe -echok
```
Add the user in a group that allows accessing the serial ports:
```
adduser $(whoami) dialout
```
On one machine, listen for the audio data and play it.
```
cat /dev/ttyS0 | mpg123 -v -
```
On the other machine, convert the audio file to a lower bitrate that the serial port can sustain. 
```
cat musicfile.mp3 | ffmpeg -i pipe: -map 0:a:0 -b:a 80k -f mp3 - > /dev/ttyUSB0
```
Making the audio stream mono with `-ac 1` can improve the quality. 