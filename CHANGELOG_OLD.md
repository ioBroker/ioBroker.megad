# Older changes
## 1.1.0 (2015-12-17)
* (bluefox) add counter for digital inputs
* (bluefox) fix the internal temperature sensor monitor

## 1.0.6 (2015-11-13)
* (bluefox) fix short press

## 1.0.5 (2015-11-11)
* (bluefox) fix small errors

## 1.0.4 (2015-11-10)
* (bluefox) fix errors after optimization

## 1.0.3 (2015-11-06)
* (bluefox) if 1wire sensor not connected, NA value will be received

## 1.0.2 (2015-11-04)
* (bluefox) fix using of more than one megad

## 1.0.1 (2015-10-03)
* (bluefox) support of iButton

## 1.0.0 (2015-10-03)
* (bluefox) Fix small error with 1-Wire and threshold mode

## 0.2.14 (2015-09-30)
* (bluefox) fix discover function

## 0.2.13 (2015-09-29)
* (bluefox) add link to admin (only with admin version >= 0.5.14)
* (bluefox) use misc flag 
* (bluefox) enable pwm only for ports 10,12,13
* (bluefox) disable action for DHT11/22

## 0.2.12 (2015-09-29)
* (bluefox) fix discover function
* (bluefox) generate true and false for simple clicks

## 0.2.11 (2015-09-28)
* (bluefox) disable discover button if adapter disabled
* (bluefox) fix discover function
* (bluefox) write for inputs misc=1 and add de-bounce parameter

## 0.2.10 (2015-09-26)
* (bluefox) return "OK" and not "OK->" to other than 0 instances

## 0.2.9 (2015-09-20)
* (bluefox) change server script from "/0/" to "0/"

## 0.2.8 (2015-09-19)
* (bluefox) fix PWM output

## 0.2.6 (2015-09-18)
* (bluefox) tuning on settings for ports: Ports 14 and 15 are always ADC. Threshold are shown only for 1-wire if digital sensor.

## 0.2.5 (2015-09-17)
* (bluefox) fix settings for digital sensors

## 0.2.4 (2015-09-11)
* (bluefox) fix read of analog inputs (0-1023)

## 0.2.3 (2015-09-09)
* (bluefox) fix read of PWM values

## 0.2.2 (2015-09-07)
* (bluefox) fix write outputs
* (bluefox) implement discover function

## 0.2.1 (2015-08-27)
* (bluefox) works only with latest firmware. 
            For Digital Sensor the meaning of attribute m was changed from "sensor type" to "threshold detection"
            Sensor type is "d"
* (bluefox) support of digital sensors 1W and iB

## 0.2.0 (2015-08-19)
* (bluefox) completely rewrite adapter

## 0.1.2 (2015-06-29)
* (bluefox) add tests

## 0.1.1 (2015-05-24)
* (bluefox) add 14,15 ports
* (bluefox) add settings for port 3

## 0.1.0 (2015-05-22)
* (bluefox) fix error if no configuration for ports

## 0.0.3 (2015-03-14)
* (bluefox) double click&long click
* (bluefox) fix error with read all ports together

## 0.0.2 (2015-03-14)
* (bluefox) read status off all ports together

## 0.0.1 (2015-03-05)
* (bluefox) make socket usable as module
