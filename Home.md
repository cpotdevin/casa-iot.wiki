# Casa IoT
Casa IoT is a simple IoT platform that allows users to view and control variables. Besides using the [casa-iot.cpotdevin.com](http://casa-iot.cpotdevin.com) website directly to view and control variables you may also connect to the platform through two other methods and the following document explains each of these.

***Currently, Casa IoT only allows for variables with numeric values.***

**Table of contents**
1. [REST API](#rest-api)
2. [TCP connection](#tcp-connection)

## REST API
To use this API it is necessary to include the following key value pairs in the request's headers:

| Key | Value |
|-----|-------|
| X-Auth-Token | \<your-token\> |

### Variables
| Method | Endpoint | Use | Body |
|--------|----------|-----|------|
| GET | /api/variables | Retrieves all user variables and their data | none |
| GET | /api/variables/\<variable-id\> | Retrieve a specific variable's data | none |
| POST | /api/variable | Creates a new variable | {name:\<variable-name\>} |

### Values
| Method | Endpoint | Use | Body |
|--------|----------|-----|------|
| GET | /api/variables/\<variable-id\>/values | Retrieves list of variable values | none |
| POST | /api/variables/\<variable-id\>/values | Sets a variable's current value | {value:\<variable-value\>, timestamp(optional):\<timestamp\>} |

## TCP connection
By establishing a TCP connection with the platform you may write and read variable values. The TCP connection responses are small and simple making it easier for less process powerful devices, like arduinos, to exchange information. The port number for TCP connections on the server is set to 9012. If the command is incorrectly formatted, or the token does not exist, the server will respond with an `ERROR`.

### POST
| Request | Response |
|---------|:----------:|
| `POST\|<your-token>\|<variable-name>:<variable-value>\|end` | `OK` |

You may send multiple variables and their values by concatenating them with `,` as follows:
```
POST|<your-token>|<variable1-name>:<variable1-value>,<variable2-name>:<variable2-value>|end
```

### GET
| Request | Response |
|---------|----------|
| `GET\|<your-token>\|<variable-name>\|end` | `OK <variable-value>` |

You may also request multiple variable values by concatenating their names with `,` as follows:

| Request | Response |
|---------|----------|
| `GET\|<your-token>\|<variable1-name>,<variable2-name>\|end` | `OK <variable1-value> <variable2-value>` |

***Note that the response values are separated by spaces.***

### ESP8266
If you are using an ESP8266 to send and receive commands from the server you may use [this library](https://github.com/cpotdevin/casaiot-esp8266-serial). 
