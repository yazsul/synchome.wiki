### Creating a house
* URL: <hostUrl>/create-house
* Rest method: POST
* Request body example:
```
{
    "rooms": [
        {
            "roomID": "room1",
            "gasSensor": {
                "sensorId": "001"
            },
            "humiditySensor": {
                "sensorId": "001"
            },
            "lightSensor": {
                "sensorId": "001"
            },
            "temperatureSensor": {
                "sensorId": "001"
            },
            "ventilationSensor": {
                "sensorId": "001"
            },
            "waterLeakSensor": {
                "sensorId": "001"
            },
            "windows": [
                {
                    "windowSensor": {
                        "sensorId": "002"
                    }
                }
            ],
            "doors": [
                {
                    "material": "wood",
                    "doorSensor": {
                        "isDoorOpen": false,
                        "sensorId": "001"
                    }
                }
            ]
        }
    ],
    "kitchens": [
        {
            "gasSensor": {
                "sensorId": "001"
            },
            "humiditySensor": {
                "sensorId": "001"
            },
            "lightSensor": {
                "sensorId": "001"
            },
            "temperatureSensor": {
                "sensorId": "001"
            },
            "ventilationSensor": {
                "sensorId": "001"
            },
            "waterLeakSensor": {
                "sensorId": "001"
            },
            "windows": [
                {
                    "windowSensor": {
                        "sensorId": "002"
                    }
                }
            ],
            "doors": [
                {
                    "material": "wood",                    
                    "doorSensor": {
                        "isDoorOpen": false,
                        "sensorId": "001"
                    }
                }
            ]
        }
    ],
    "bathrooms": [
        {
            "gasSensor": {
                "sensorId": "001"
            },
            "humiditySensor": {
                "sensorId": "001"
            },
            "lightSensor": {
                "sensorId": "001"
            },
            "temperatureSensor": {
                "sensorId": "001"
            },
            "ventilationSensor": {
                "sensorId": "001"
            },
            "waterLeakSensor": {
                "sensorId": "001"
            },
            "windows": [
                {
                    "windowSensor": {
                        "sensorId": "002"
                    }
                }
            ],
            "doors": [
                {
                    "material": "wood",
                    "doorSensor": {
                        "isDoorOpen": false,
                        "sensorId": "001"
                    }
                }
            ]
        }
    ],
    "garages": [
        {
            "gasSensor": {
                "sensorId": "001"
            },
            "humiditySensor": {
                "sensorId": "001"
            },
            "lightSensor": {
                "sensorId": "001"
            },
            "temperatureSensor": {
                "sensorId": "001"
            },
            "ventilationSensor": {
                "sensorId": "001"
            },
            "waterLeakSensor": {
                "sensorId": "001"
            },
            "windows": [
                {
                    "windowSensor": {
                        "sensorId": "002"
                    }
                }
            ],
            "doors": [
                {
                    "material": "wood",
                    "doorSensor": {
                        "isDoorOpen": false,
                        "sensorId": "001"
                    }
                }
            ]
        }
    ],
    "livingRooms": [
        {
            "gasSensor": {
                "sensorId": "001"
            },
            "humiditySensor": {
                "sensorId": "001"
            },
            "lightSensor": {
                "sensorId": "001"
            },
            "temperatureSensor": {
                "sensorId": "001"
            },
            "ventilationSensor": {
                "sensorId": "001"
            },
            "waterLeakSensor": {
                "sensorId": "001"
            },
            "windows": [
                {
                    "windowSensor": {
                        "sensorId": "002"
                    }
                }
            ],
            "doors": [
                {
                    "material": "wood",
                    "doorSensor": {
                        "isDoorOpen": false,
                        "sensorId": "001"
                    }
                }
            ]
        }
    ],
    "gardens": [
        {
            "gasSensor": {
                "sensorId": "001"
            },
            "humiditySensor": {
                "sensorId": "001"
            },
            "lightSensor": {
                "sensorId": "001"
            },
            "temperatureSensor": {
                "sensorId": "001"
            },
            "doors": [
                {
                    "material": "wood",
                    "doorSensor": {
                        "isDoorOpen": false,
                        "sensorId": "001"
                    }
                }
            ]
        }
    ],
    "doors": [
        {
            "material": "wood",
            "doorSensor": {
                "isDoorOpen": false,
                "sensorId": "001"
            }
        }
    ],
    "address": {
        "streetNumber": 10,
        "city": "Budapest",
        "country": "Hungary",
        "postcode": 1134
    }
}
```
***
### Fetching data from sensors from houses in the system
* URL: <hostUrl>/fetch-sensors-data
* Rest method: GET
* Response body contains a list of house objects
