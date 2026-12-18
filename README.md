# Cybersecurity : CSN150
Project: ESP32 WiFi Access Point

## Purpose
Create an ESP32 WiFi access point and access a local web server. 

## Equipment
-ESP32-CAM
-USB programmer
-USB data cable
-Windows computer
-Ardino IDE

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools
https://randomnerdtutorials.com/esp32-cam-access-point-ap-web-server/
https://www.arduino.cc/en/software
##### AI GPTs used
ChatGPT
## Steps I followed
1. Connected the ESP32-CAM to my computer.

2. Selected AI Thinker ESP32-CAM and COM3 in Arduino IDE.

3. Opened the CameraWebServer example.

4. Configured the camera model and WiFi access point settings.

5. Verified and uploaded the code.

6. Encountered a camera initialization error.

7. Modified the HelloServer sketch to create a WiFi access point without the camera.

8. Verified and uploaded the modified code.

9. Opened Serial Monitor and obtained the IP address 192.168.4.1.

10. Connected my computer to the ESP32-CAM WiFi network.

11. Accessed the web server through my browser and successfully displayed my personalized message. 

## Problems and Solutions
Problem 1: The camera failed to initialize with error 0x106 (ESP_ERR_NOT_SUPPORTED).

Attempted solution: I changed the camera model to AI Thinker, restarted the ESP32, and reconnected the camera ribbon cable. The error continued, suggesting a possible hardware issue.

Workaround: I modified the HelloServer code to use access point mode without requiring the camera.

Problem 2: The Serial Monitor displayed a core dump data check error.

Solution: The warning did not prevent the access point or HTTP server from starting.


## Final Report
I successfully created a WiFi access point using the ESP32-CAM. I connected my computer to the ESP32 network and accessed the web server using the IP address 192.168.4.1. Although the camera could not initialize, the access point and web server worked successfully. This project helped me understand how an ESP32 can create its own wireless network.
