

The sensing software software is located in /home/pi/es-sensor/es_sensor

This is an example for retrieving IQ data. **IMPORTANT!** retrieve _15 seconds_ of data at most. After that time, we start to lose samples due to SD card issues.

```sh
/home/pi/es-sensor/es_sensor 806000000 806000000 -s 1920000 -g 40 -z IQ -r 10 -u /tmp/iq.raw
```