# Setting Up Python with Paho MQTT on Linux

The Paho MQTT client is a Python library that allows you to easily connect to an MQTT broker, subscribe to topics, and publish messages. Follow the instructions below to install and configure Python with the Paho MQTT client on your Linux system.

## Prerequisites

Before installing Paho MQTT, ensure you have Python and pip installed on your system.

### Install Python (if not already installed)

#### 1. Check if Python is installed:

`python3 --version`

If not installed, you can install it using:

`sudo apt update
sudo apt install python3`

#### 2. Ensure pip is installed:

`python3 -m ensurepip --upgrade`

If pip is not installed, use the following command:

`sudo apt install python3-pip`

### Installing the Paho MQTT Library

Install Paho using pip:
Run the following command to install the Paho MQTT client for Python:

`pip3 install paho-mqtt`

Verify the installation:
To confirm that the library is installed correctly, you can check its version:

`python3 -c "import paho.mqtt.client as mqtt; print(mqtt.__version__)"`

This should print the version number of Paho MQTT.

## Basic Usage Example

Once Paho MQTT is installed, you can start using it to connect to an MQTT broker. Here’s a basic example that demonstrates how to use the library to connect to a broker, publish a message, and subscribe to a topic.

### 1. Create a Python script (e.g., mqtt_example.py):

```
import paho.mqtt.client as mqtt

# Define the callback functions
def on_connect(client, userdata, flags, rc):
    print("Connected with result code " + str(rc))
    client.subscribe("test/topic")

def on_message(client, userdata, msg):
    print(f"Message received: {msg.payload.decode()}")

# Create an MQTT client
client = mqtt.Client()

# Attach the callback functions
client.on_connect = on_connect
client.on_message = on_message

# Connect to the broker (replace with your broker's address)
client.connect("localhost", 1883, 60)

# Start the loop to process MQTT messages
client.loop_start()

# Publish a message to the topic
client.publish("test/topic", "Hello from Paho MQTT!")

# Keep the script running to listen for messages
import time
time.sleep(10)  # Adjust this as needed
client.loop_stop()

```

### 2. Run the script:

`python3 mqtt_example.py`

### 3. Expected output:

When you run the script, it will connect to the local broker, subscribe to the topic test/topic, and publish a message. You should see the following output:

```
Connected with result code 0
Message received: Hello from Paho MQTT!
```

## Troubleshooting

* **Ensure Mosquitto Broker is Running**: If you’re testing locally, make sure your Mosquitto broker is running as described earlier in the Mosquitto setup instructions.
* **Firewall or Connection Issues**: Ensure there are no firewall or connection issues blocking access to the broker. Check the broker's IP address and port.
