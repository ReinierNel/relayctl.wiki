## Edit Mapping File

In order to tell relayctl about which external switches should be mapped to witch relays you will need to
edit the `inputs.list` mapping file

The `inputs.list` looks like this

```bash
#| name | input index | relay index | mode [on, off or cmd] | cmd
jojo 2400L Pump|0|2|on|#null
Gate Sensor 1|1|3|on|#null
```

The below table describes each file for a mapping

|**Field**|**Description**|
|---|---|
|name|Unique name for the mapping|
|input index|Coresponds to the external switches index see [Relay and Switches Indexing](https://github.com/ReinierNel/relayctl/wiki/Quick-Start-Guide#relay-and-switches-indexing)|
|relay index|Coresponds to the relays index see [Relay and Switches Indexing](https://github.com/ReinierNel/relayctl/wiki/Quick-Start-Guide#relay-and-switches-indexing)|
|mode| Should the relay be powered on or off if the external switch is engaed|
|cmd|If mode is set to cmd instead of a relay action a Linux command can be executed ⚠️ Be Careful with this one|

Note that fields are separated by a pipe |

Adding a # infront of a schedule will disable it

## Example

We have set up the following mappings for external switches as an example

```bash
#| name | input index | relay index | mode [on, off or cmd] | cmd
TEST|0|0|on|#null
```
We have a switch connected to GPIO Pin 25 switch index 0 and a relay connected to GPIO Pin 17 relay index 0

Now if I close the circuit on switch index 0 relay index 0 will power on