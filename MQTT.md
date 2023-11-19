To receive data from our boat, we use the MQTT protocol to send data. we use [hiveMQ](https://www.hivemq.com/) as the broker. This page will explain the workings on the Dashboard side.

## Topics
the following topics along with their use are defined below:
- ```/data```: contains the messages sent by the boat in JSON format

## Receiving
The dashboards receives data from the broker through the MqttDataHandler.py script. it listens to topic ```/data``` when it receives a message it parses the JSON and adds it to the dataSet table in the database.