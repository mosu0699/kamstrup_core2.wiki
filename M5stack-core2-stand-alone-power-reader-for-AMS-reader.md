# Stand alone power reader based on M5Stack core2.
It reads data from the brilliant AMS2MQTT[AmsToMqttBridge](https://github.com/gskjold/AmsToMqttBridge) bridge made by [gskjold](https://github.com/gskjold)

Displays effective delta power price (kr/h), power import (W), current import- and export price, daily usage (kr) and hourly usage (kr), from data read from AMS reader ams2mqtt2 in Kamstrup power reader.

Time is read from dk.pool.ntp.org.

Power Prices read from energidataservice.dk.

Import- and export prices based on Vindstød (Danish) charges.

![IMG_0842](https://user-images.githubusercontent.com/113230479/194697393-0e024e24-e7ae-4c61-90d2-625a0adc09f2.jpeg)

## Instructions
1. Modify section "config" at the top of main.py.
2. Install visual studio code (VSC)
3. install VSC extension: vscode-m5stack-mpy
4. Connect by "Add M5Stack" in bottom left corner of VSC
5. Upload main.py
6. Setup m5stack to execute main.py at startup
7. Done!
