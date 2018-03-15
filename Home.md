### Background
Nowadays, there are many disabled people in the world, all of them cannot live like a normal person because of their body. Scientists and engineers are working together to build, and help disabled people to have a better life. For example, there are artificial body parts to help people who needs it. There is one thing I noticed, people who are blind still using the guide cane. So, me and my group decide to build a system that help blindness. On my part, I’m going to build one of the sub-system, which is using two Arduino and let them communicate to each other using NRF24L01 chip.

### Description
Two Arduino Unos wirelessly communicate with 2 NRF24L01 transceivers. The transmitter connect to an ultrasonic sensor, the receiver connect to a buzzer. When the ultrasonic sensor detect an object, it will get a number that describes how long did the ultrasonic wave send and received by the sensor. Then in my code, I set if the number is below a constant, the transmitter Arduino will send 1s to the receiver Arduino, if the number is not below the constant, the transmitterArduino will send 0s to the receiver Arduino. When the Receiver Arduino receive a 1, it will tell the buzzer to buzz, if receive 1 0, it will tell the buzzer not to buzz. 
 ### Parts
Arduino Uno

Ultrasonic Sensor

NRF24L01 Chip

Buzzer

Wires
### Transmitter
[[https://github.com/ShifanLuo/ECE387-Midterm-/blob/master/Transmitter.jpg]]
### Receiver
[[https://github.com/ShifanLuo/ECE387-Midterm-/blob/master/Receiver.jpg]]