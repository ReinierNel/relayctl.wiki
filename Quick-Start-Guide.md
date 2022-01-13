## Connect Relays and Switches to Raspberry Pi GPIO

![40PIN_GPIO](https://github.com/ReinierNel/relayctl/blob/5b5778a72f5b707e949197da8390f87c6b3e7c87/docs/raspberry-pi-gpio-pins2.jpg)

Connect your relays Singal in to GPIO **17**, **18**, **27**, **22**, **23**, **24** and **Ground**

Connect your external switches to GPIO **25**, **5**, **6**, **12**, **13**, **26** and **5v**

See Diagram Below.

|**color**|**description**|
|---|---|
|RED|5V|
|BLACK|Ground|
|ORANGE|Relay Singal In or SIGIN|
|BLUE|Switch Pull Down Ground|

![conenctions](https://github.com/ReinierNel/relayctl/blob/df7ab32f64892c006ae26784bd5b3eddd62b3054/docs/circuit.png)

## Image Raspbian to SD Card

See the link below with detailed instructions on how to set up raspbean on your pi.

[Installing the Operating System ](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system)

## Run Setup Script

Once you have booted into Raspbian run **sudo raspi-config** and **enable** **SSH** and set your **location** and **time zone**

Next run the install script with the following command

```bash
curl -s https://raw.githubusercontent.com/ReinierNel/relayctl/main/setup.sh | sudo bash
```

This will start an interactive wizard, follow the prompts and answer all the questions, once done **relayclt** will be installed

## Relay and Switches Indexing

Note that in **relayctl** each relay and switch is given an index number based on the GPIO pin connected to,
The below table indicates the relay and switch index number to GPIO pin mapping

|**Relay Index**|**GPIO Number**|
|---|---|
|0|17|
|1|18|
|2|27|
|3|22|
|4|23|
|5|24|

|**Switch Index**|**GPIO Number**|
|---|---|
|0|25|
|1|5|
|2|6|
|3|12|
|4|13|
|5|26|

## Whats Next

Now that **relayctl** is installed you can do one of the following

* Setup Schedules
* Map External Switches to Relays
* Use the REST API
* Use the CLI