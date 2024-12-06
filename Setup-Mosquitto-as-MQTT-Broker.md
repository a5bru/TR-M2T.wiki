# Installing Mosquitto on Linux

Mosquitto is an open-source MQTT broker that can be installed on most Linux distributions. Follow the steps below to install it:

## For Ubuntu/Debian-Based Systems:

### 1. Update Package List:

`sudo apt update`

### 2. Install Mosquitto and Client Tools:

`sudo apt install -y mosquitto mosquitto-clients`

### 3. Enable and Start Mosquitto Service:

`sudo systemctl enable mosquitto
sudo systemctl start mosquitto`

### 4. Verify Installation:

Use the following command to check if the broker is running:

`sudo systemctl status mosquitto`

### 5. Test the Installation (optional):

   1. Open one terminal and subscribe to a topic:

`mosquitto_sub -h localhost -t test/topic`

   2. Open another terminal and publish a message:

`mosquitto_pub -h localhost -t test/topic -m "Hello, Mosquitto!"`

If the subscriber terminal shows the message, Mosquitto is working correctly.

## For Other Linux Distributions:

Check the package manager for your distribution (e.g., yum, dnf, zypper) and install Mosquitto using the appropriate command.

Alternatively, visit the official Mosquitto installation page for detailed instructions tailored to your Linux version.