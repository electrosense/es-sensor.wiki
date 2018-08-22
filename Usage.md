

The sensing software software is located in /home/pi/es-sensor/es_sensor

This is an example for retrieving IQ data. **IMPORTANT!** retrieve _15 seconds_ of data at most. After that time, we start to lose samples due to SD card issues.

```sh
/home/pi/es-sensor/es_sensor 806000000 806000000 -z IQ -s 1920000 -g 40 -r 10 -u /tmp/iq.raw
```
* The first two parameters are the init_frequency and end_frequency. In the IQ mode only one channel is scanned per execution. Run the process as many times as channels you want to scan.
* **-z**: IQ pipeline enable
* **-s**: sampling rate
* **-g**: Gain
* **-r**: scanning time. After that time the process ends properly.
* **-u**: filename where the IQ data is saved. Every sample is 32bit float size.