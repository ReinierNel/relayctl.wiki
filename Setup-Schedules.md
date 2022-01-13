## Edit Schedule file

Now that **relayctl** is installed you can set up schedules to turn on or off your relays based on time of day and day of the week.

SSH into your Raspberry pi

```bash
# replace 192.168.0.10 with your Pi's IP address
ssh pi@192.168.0.10
```

Edit the scedules file `/etc/relayctl/schedule.list```

```bash
nano /etc/relayctl/schedule.list
```

The schedule table looks like this

```bash
# schedule name | time | end time | day of week | relay_index | action
Geyser1_on|05:35:00|05:50:00|1 2 3 4 5 6 7|0|on
Geyser1_off|05:50:00|06:00:00|1 2 3 4 5 6 7|0|off
```
The below table describes each field of the schedule file.

|**Field**|**Description**|
|---|---|
|schedule name|Unique name for your schedule|
|time|The time in HH:MM:SS notation when the schedule starts|
|end time|The time in HH:MM:SS notation when the schedule ends|
|day of week|witch days of the week will the schedule run e.g. 1 = Monday -> 7 = Sunday|
|relay_index|the index of the relay this schedule will work on|
|action|The state of the relay during the time between `time` and `end_time`|

Note that fields are separated by a pipe `|`

Adding a `#` infront of a schedule will disable it

## Update the schedule frequency

The schedule will run every `N` seconds end to evaluate the conditions defined in the `/etc/relayctl/schedule.list` file
`N` is based on the value entered during installation

To update the frequency of the schedule edit the `/etc/relayctl/settings.sh` file and change the value for variable `scheduler_frequency="10"` to any other value

Note that a lower scheduler_frequency will result in higher CPU usage and also larger log files as the scheduler run more frequently, for most application 10 seconds is good enough.  