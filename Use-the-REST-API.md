If enabled the following REST Endpoints is exposed via port 80

❗ I will add self-signed certificates later, and some refactoring might be done in order to optimize the API even more.

⚠️ use at your own risk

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
    "0": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "check_gpio()",
        "gpio": "17",
        "state": "low"
    },
    "1": {
        "script": "/etc/relayctl/relayctl.sh",
        "function": "check_gpio()",
        "gpio": "18",
        "state": "low"
    },
    "2": {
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