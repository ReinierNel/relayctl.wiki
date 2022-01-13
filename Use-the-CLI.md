## commands

Run cli commands to turn on or off relays

Turn on Relay index at `0`

```bash
sudo bash /etc/relayctl/relayctl.sh --relay=0 on
```

Turn off Relay index at `0`

```bash
sudo bash /etc/relayctl/relayctl.sh --relay=0 off
```

Get status of relay indexed at `0`

```bash
sudo bash /etc/relayctl/relayctl.sh --relay=0 status
```
Relace `0` with any index number from `0` to `5`

Run a test on all relays

```
sudo bash /etc/relayctl/relayctl.sh test
```

## Log file

All scripts log to `/etc/relayctl/relayctl.log`

tail the log file

```
sudo tail -f `/etc/relayctl/relayctl.log`
```

⚠️ The API uses Nginx so its logs will live in `/var/logs/nginx/*`


