To receive data from our boat, we use the MQTT protocol to send data. we use [hiveMQ](https://www.hivemq.com/) as the broker. This page will explain the workings on the Dashboard side.

## Topics
the following topics along with their use are defined below:
- ```/data```: contains the messages sent by the boat in JSON format

## Receiving
The dashboards receives data from the broker through the MqttDataHandler.py script. it listens to topic ```/data``` when it receives a message it parses the JSON and adds it to the dataSet table in the database.

## Testing MQTT
to test that the dashboard receives values correctly is either through using the ESP to send real data, or to send data through a MQTT webclient, like https://www.hivemq.com/demos/websocket-client/

you can test by sending a JSON object like this:
```
{"Pz":2}
```