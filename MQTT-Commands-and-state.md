The PoolControl is able to receive MQTT Commands and to sen dits state via MQTT.
The topics could be configured in appsettings.json:
    "BaseTopic": {
      "Command": "PoolControl/cmd/",
      "State": "PoolControl/state/"
    },