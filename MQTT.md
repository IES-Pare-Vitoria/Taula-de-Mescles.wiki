# MQTT
All the MQTT methods are located in the [mqtt.h](https://github.com/IES-Pare-Vitoria/Taula-de-Mescles/blob/master/include/mqtt.h) file.

# Summary
- [Methods](#methods)
- [Topics](#topics)

# Methods
## mqtt_connect
### Description
This is the MQTT setup command. It sets the broker's address and port, callbacks, and updates the [MQTT Cache](#update_mqtt_cache).

## mqtt_reconnect
### Description
This connects to the broker, and subscribes to all the topics.

This is called automatically when needed from the [mqtt_loop](#mqtt_loop) method.

## mqtt_loop
### Description
This must be called in the main loop method, so it's getting called continuously. It connects to the broker if the connection is not established, and runs the client loop method.

## update_mqtt_cache
### Description
This loads up the values stored in preferences that are used by the MQTT service.

## callback
### Arguments
**topic** `char*`: The MQTT topic.
**message** `byte*`: The MQTT message.
**length** `uint`: The MQTT message length
### Description
This method is automatically called by the MQTT library whenever a message is received through the subscribed topics. It contains all the logic of the MQTT Script.

# Topics
## Subscribed to
| Topic Constant                      | Topic Name                    | Format           | Description                                                                    |
|-------------------------------------|-------------------------------|------------------|--------------------------------------------------------------------------------|
| MQTT_TOPIC_TEST                     | esp32/test                    | none             | Just was for testing. Right now not handled                                    |
| MQTT_TOPIC_COMMANDS                 | esp32/commands                | text/plain       | Sends a Command                                                                |
| MQTT_TOPIC_LISTENERS                | esp32/retrieve/listeners/#    | none             | Publishes in MQTT_TOPIC_RESPONSE all the button # commands and color           |
| MQTT_TOPIC_CONFIGURE_BUTTON_COLOR   | esp32/config/button/color/#   | text/plain (int) | Stores the color specified (DEC) as the one to show when pressing the button # |
| MQTT_TOPIC_CONFIGURE_BUTTON_COMMAND | esp32/config/button/command/# | text/plain       | Stores a new command to send when pressing the button #                        |
| MQTT_TOPIC_RESET_BUTTON             | esp32/config/button/rst/#     | none             | Removes all commands and color data for button #                               |
| MQTT_TOPIC_CONFIGURE_PARAMETER      | esp32/config/param/#          | text/plain       | Stores a value on preferences                                                  |
| MQTT_TOPIC_BUTTONS_COUNT            | esp32/retrieve/buttons        | none             | Gets the Neopixel button count                                                 |
| MQTT_TOPIC_LISTENERS_ALL            | esp32/retrieve/all_listeners  | none             | Executes MQTT_TOPIC_LISTENERS on all the buttons.                              |
| MQTT_TOPIC_GET_IP                   | esp32/retrieve/ip             | none             | Gets the device IP.                                                            |
## Publishes
When you are trying to get any value, the result is published in MQTT_TOPIC_RESPONSE.