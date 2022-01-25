If enabled the following REST Endpoints is exposed via port 80 and 443

❗ By Default there is a self signed certificate installed use port 443 instead of 80

## API Path

The API reside on the following path

`http://[ADDRESS_HERE]/api/v1/`

`[ADDRESS_HERE]` refers to the Raspberry pi's IP address or Domain name

`[API-KEY-HERE]` refers to the API key generated on setup.

Note that the API live on `/api/v1/` from this point we can call the available endpoints.

## End Points

### `health/`

#### Description

Returns basic health info about the Pi, useful for monitoring

#### Method

GET

#### Request Body

NONE

#### Response body
```json
{
    "status": "200 OK",
    "health": " 16:17:37 up  6:33,  2 users,  load average: 1.97, 1.96, 1.93"
}
```

#### CURL

```bash
curl --location --request GET 'http://[ADDRESS_HERE]/api/v1/health/' \
--header 'Authorization: Bearer [API-KEY-HERE]'
```

***

### `relays/`

#### Description

Returns the status of all configured relays.

#### Method

GET

#### Request Body

NONE

#### Response body
```json
{
    "status": "200 OK",
    "r0": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "check_gpio()",
        "gpio": "17",
        "state": "low"
    },
    "r1": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "check_gpio()",
        "gpio": "18",
        "state": "low"
    },
    "r2": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "check_gpio()",
        "gpio": "27",
        "state": "low"
    }
}
```

#### CURL

```bash
curl --location --request GET 'http://[ADDRESS_HERE]/api/v1/relays/' \
--header 'Authorization: Bearer [API-KEY-HERE]'
```
***

### `relays/[RELAY INDEX NUMBER]/status`

#### Description

Returns the status of a specific relay

Note that `[RELAY INDEX NUMBER]` represents the relay index number from `0` to `5`

#### Method

GET

#### Request Body

NONE

#### Response body
```json
{
    "status": "200 OK",
    "0": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "check_gpio()",
        "gpio": "17",
        "state": "low"
    }
}
```

#### CURL

```bash
curl --location --request GET 'http://[ADDRESS_HERE]/api/v1/relays/0/status' \
--header 'Authorization: Bearer [API-KEY-HERE]'
```

***

### `relays/[RELAY INDEX NUMBER]/on`

#### Description

Sets the state of a specific relay to on

Note that `[RELAY INDEX NUMBER]` represents the relay index number from `0` to `5`

#### Method

GET

#### Request Body

NONE

#### Response body
```json
{
    "status": "200 OK",
    "0": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "relay_ctl()",
        "gpio": "17",
        "state": "high"
    }
}
```

#### CURL

```bash
curl --location --request GET 'http://[ADDRESS_HERE]/api/v1/relays/0/on' \
--header 'Authorization: Bearer [API-KEY-HERE]'
```

***

### `relays/[RELAY INDEX NUMBER]/off`

#### Description

Sets the state of a specific relay to off

Note that `[RELAY INDEX NUMBER]` represents the relay index number from `0` to `5`

#### Method

GET

#### Request Body

NONE

#### Response body
```json
{
    "status": "200 OK",
    "0": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "relay_ctl()",
        "gpio": "17",
        "state": "low"
    }
}
```

#### CURL

```bash
curl --location --request GET 'http://[ADDRESS_HERE]/api/v1/relays/0/off' \
--header 'Authorization: Bearer [API-KEY-HERE]'
```

***

### `schedules/`

#### Description

Returns all scedules confugered on `/etc/relayctl/schedule.list`

#### Method

GET

#### Request Body

NONE

#### Response body
```json
{
    "status": "200 OK",
    "Geyser1-on": {
        "name": "Geyser1-on",
        "start_time": "05:35:00",
        "end_time": "05:50:00",
        "days": "1 2 3 4 5 6 7",
        "relay": "0",
        "action": "on"
    },
    "Geyser1-off": {
        "name": "Geyser1-off",
        "start_time": "05:50:00",
        "end_time": "06:00:00",
        "days": "1 2 3 4 5 6 7",
        "relay": "0",
        "action": "off"
    }
}
```

#### CURL

```bash
curl --location --request GET 'http://[ADDRESS_HERE]/api/v1/schedules/' \
--header 'Authorization: Bearer [API-KEY-HERE]'
```

***

### `schedules/add`

#### Description

Adds an entry to `/etc/relayctl/schedule.list`

#### Method

POST

#### Request Body

```json
{
    "name": "example2",
    "start_time": "12:00:00",
    "end_time": "12:30:00",
    "days": "1 2 3 4 5 6 7",
    "relay_index": "0",
    "action": "on"
}
```

#### Response body
```json
{
    "status": "200 OK",
    "schedule": "added",
    "name": "example",
    "start_time": "12:00:00",
    "end_time": "12:30:00",
    "days": "1 2 3 4 5 6 7",
    "relay_index": "0",
    "action": "on"
}
```

#### CURL

```bash
curl --location --request POST 'http://[ADDRESS_HERE]/api/v1/schedules/add' \
--header 'Authorization: Bearer [API-KEY-HERE]' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "example",
    "start_time": "12:00:00",
    "end_time": "12:30:00",
    "relay_index": "0",
    "mode": "on"
}'
```

***

### `schedules/delete`

#### Description

Deletes an entry to `/etc/relayctl/schedule.list`

#### Method

DELETE

#### Request Body

```json
{
    "name": "example2",
    "start_time": "12:00:00",
    "end_time": "12:30:00",
    "days": "1 2 3 4 5 6 7",
    "relay_index": "0",
    "action": "on"
}
```

#### Response body
```json
{
    "status": "200 OK",
    "schedule": "deleted",
    "name": "example2",
    "start_time": "12:00:00",
    "end_time": "12:30:00",
    "days": "1 2 3 4 5 6 7",
    "relay_index": "0",
    "action": "on"
}
```

#### CURL

```bash
curl --location --request DELETE 'http://[ADDRESS_HERE]/api/v1/schedules/delete' \
--header 'Authorization: Bearer [API-KEY-HERE]' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "example2",
    "start_time": "12:00:00",
    "end_time": "12:30:00",
    "days": "1 2 3 4 5 6 7",
    "relay_index": "0",
    "action": "on"
}'
```

***

### `switches/`

#### Description

List all entrys in the `/etc/relayctl/inputs.list`

#### Method

GET

#### Request Body

NONE

#### Response body

```json
{
    "status": "200 OK",
    "jojo 2400L": {
        "name": "jojo 2400L",
        "input_index": "0",
        "relay_index": "2",
        "mode": "on",
        "cmd": "#null"
    },
    "test1": {
        "name": "test1",
        "input_index": "1",
        "relay_index": "1",
        "mode": "on",
        "cmd": "#null"
    }
}
```

#### CURL

```bash
curl --location --request GET 'http://[ADDRESS_HERE]/api/v1/switches/' \
--header 'Authorization: Bearer [API-KEY-HERE]'
```

***

### `switches/add`

#### Description

Adds an entrys in the `/etc/relayctl/inputs.list`

#### Method

POST

#### Request Body

```json
{
    "name": "example",
    "input_index": "0",
    "relay_index": "1",
    "mode": "on"
}
```

#### Response body

```json
{
    "status": "200 OK",
    "switches": "added",
    "name": "example",
    "input_index": "0",
    "relay_index": "1",
    "mode": "on"
}
```

#### CURL

```bash
curl --location --request POST 'http://[ADDRESS_HERE]/api/v1/switches/add' \
--header 'Authorization: Bearer [API-KEY-HERE]' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "example",
    "input_index": "0",
    "relay_index": "1",
    "mode": "on"
}'
```

***

### `switches/delete`

#### Description

Deletes an entrys in the `/etc/relayctl/inputs.list`

#### Method

DELETE

#### Request Body

```json
{
    "name": "example",
    "input_index": "0",
    "relay_index": "1",
    "mode": "on"
}
```

#### Response body

```json
{
    "status": "200 OK",
    "switches": "deleted",
    "name": "example",
    "input_index": "0",
    "relay_index": "1",
    "mode": "on"
}
```

#### CURL

```bash
curl --location --request DELETE'http://[ADDRESS_HERE]/api/v1/switches/delete' \
--header 'Authorization: Bearer [API-KEY-HERE]' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "example",
    "input_index": "0",
    "relay_index": "1",
    "mode": "on"
}'
```
## Reset API Key

`SSH` into the Pi

```bash
ssh pi@[ADDRESS_HERE]
```

Once logged in run the following command

```bash
sudo bash /etc/relayctl/api-key.sh --reset
```

The output will be

```bash
API KEY: [API-KEY]
```

Copy the key generated and store it in a safe place.