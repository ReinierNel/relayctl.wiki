⚠️ Document still under construction

## Shopping List

|Item|Description|QTY|Price|Store|
|---|---|---|---|---|
|Raspberry Pi 3 B+|Brains of the operation|1|698 ZAR|https://www.robotics.org.za/RP3B-PLUS|
|Relay Module|Electricly controlled swiches|1 to 6|80 ZAR|https://www.robotics.org.za/6970622931775?search=relay|
|Breadboard|Everything connects to this|1|20 ZAR|https://www.robotics.org.za/BREAD-400?search=bread|
|Assortment of cables|Connecting everything together|1|48 ZAR|https://www.robotics.org.za/RIB-COMBO-10?search=ribbon%20cable%20combo%20m-m%2C%20m-f%2C%20f-f%2010cm|
|Swicthes|Represnets your external inputs|1 -6|10 ZAR|https://www.robotics.org.za/SWITCH2-4|

> ℹ️ Note in my example I used 3 relays

## Hardware

Connect the GPIO Pins 17, 18 and 27 from the Pi to the breadboard using the male to female jumper cables.

Connect the Relays to the Breadboard using male to female jumper cables

Connect the switch to the breadbaord and one end to 5v and the other to GPIO pin 22

### Diagram

![Diagram](https://raw.githubusercontent.com/ReinierNel/relayctl/main/docs/relayctl-demo.png)

## Software

Download and image Raspberry Pi OS Lite using the Raspberry Pi imaging tool

Boot the Raspberry Pi and log in with `username: pi` and `password: raspberry`

Run `sudo raspi-config` and enable ssh, set your location and time zone, reset your password and connect to WiFi.

Get the [IP ADDRESS OF PI] run `hostname -I`

SSH Into the Pi `ssh pi@[IP ADDRESS OF PI]`

Install relayctl `curl -s https://raw.githubusercontent.com/ReinierNel/relayctl/main/setup.sh | sudo bash`

Select GPIO 17, 18 27 when asked where are your relays conencted.

Select GPIO 12 when asked where are your switches conencted

When asked should the API be installed select OK

Once the installation is done copy the API key generated to a notepad as we will need it to connect to the web interface on the next step

## Tests

Open up a web browser and enter in the address bar `http://[IP ADDRESS OF PI]` you will be prompted for the API key Copy and Past it into the prompt and click ok.

Remove the Demo Switch Mapping

Remove the Demo Schedules

Use the Relay On or Off buttons to check that all your relays are working

Add an external switch mapping to switch 0 mapped to relay 2.

Connect the jumper wire connected on GPIO 12 where your external switch is configured  to 5v

Notice that relay 2 has powered on

Disconnect the jump from 5v and notice the relay going off again

Add a schedule to turn relay 1 on and a schedule to turn relay 1 off. Wait for the time to pass and notice relay 1 switching on and then off based on the times set in the schedule

Remove all the schedules

Add a switch mapping for switch 0 and relay 1 on

Add a switch mapping for switch 0 and relay 0 on

Now connect the switch jumper cable connected to GPIO 12 back to 5v and notice all 3 relays switching on

## Conclusion

In this demo, we installed relayctl, and managed our relays remotely via the web interface to manually switch on and off a relay, switch on and off based on scheduled times and we mapped one and more relays to a single switch input so we can switch on our relays if an external switch was on or off. 