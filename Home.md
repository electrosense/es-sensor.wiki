Welcome to the es-sensor wiki!


# Releases

* es_sensor 1.2.0-1  (September 2018)

  - Added IQ pipeline [#2](../issues/2)
  - Added time synchronization for sampling in the IQ mode [#3](../issues/3)
  - PSD and IQ pipeline can storage data locally to a file.

* es_sensor 1.1.6-1  (July 2018)

  - Fixed bug [#1](../issues/1)
  - Decoupled Component and Communication classes

* es_sensor 1.1.5-3  (May 2018)

  - New C++ implementation
  - Multi-threading
  - Storage data spectrum in CSV format.
  - Fixed bug: windowing
  - Fixed bug: non-rounded DB values

* es_sensor 1.1.4  (September 2017) 

  - new image based on raspbian lite
  - Save MAC and ip address in the sdcard
  - huge size of script.log file
  - Disable autologin
  - Modify postinst script
  - Add NTP to the image
  - Distinguish between installation based on the image and based on debian packages
  - Set password for user 'pi' 

* es_sensor 1.1.3  (November 2016)

  - Hopping strategy conf by argument doesn't work 
  - Prepare new image of fixed firmare 
  - init script in the sensors doesn't work properly 

* es_sensor 1.1.2  (August 2016) 

  - Fixed bug: dB values computed in AVG thread.
  - Fixed bug: odd values in segments to compute center frequency.
  - Added support to new kernels and new FFT library
  - Added compilation based on cmake.
  - Added debian package generator.
  - Refactored initial script of /etc/init.d

* es_sensor 1.0 - (February 2015)

  - IPSN version 

