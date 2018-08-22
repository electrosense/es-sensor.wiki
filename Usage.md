

The sensing software software is located in /home/pi/es-sensor/es_sensor

## PSD Pipeline

This is an example for retrieving PSD data.

```sh
timeout 10s /home/pi/es-sensor/es_sensor 24000000 1766000000 -z PSD -s 2400000 -g 40 -u /tmp/psd.csv
```

This mode generates roughly 2MBytes of data in the sdcard per second. 

## IQ Pipeline

This is an example for retrieving IQ data. **IMPORTANT!** retrieve _15 seconds_ of data at most. After that time, we start to lose samples due to SD card issues.

```sh
# LTE
/home/pi/es-sensor/es_sensor 806000000 806000000 -z IQ -s 1920000 -g 40 -r 10 -u /tmp/lte.raw

# Mode S downlink
/home/pi/es-sensor/es_sensor 1090000000 1090000000 -z IQ -s 2400000 -g 49 -r 10 -u /tmp/modes.raw
```

* The first two parameters are the init_frequency and end_frequency. In the IQ mode only one channel is scanned per execution. Run the process as many times as channels you want to scan.
* **-z**: "IQ" pipeline enable
* **-s**: sampling rate
* **-g**: Gain
* **-r**: scanning time. After that time the process ends properly.
* **-u**: filename where the IQ data is saved. Every sample is 32bit float size.

This mode generates roughly 7MBytes of data in the sdcard per second. 