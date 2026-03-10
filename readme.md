\# Bluetooth Client-Server IoT Sensor (Python)



\## Objective



This project implements a simple Bluetooth client-server communication system in Python using RFCOMM sockets.



The system simulates an IoT temperature sensor.



\* \*\*Client\*\* acts as the sensor device

\* \*\*Server\*\* acts as the gateway device



The client generates a random temperature value and sends it to the server every \*\*5 seconds\*\* via Bluetooth.



---



\## Files



\* `server.py` – Runs the Bluetooth server and receives temperature data from the client.

\* `client.py` – Simulates a sensor and sends random temperature values to the server.



---



\## Requirements



\* Python 3.x

\* Bluetooth enabled on both devices

\* Two devices paired via Bluetooth

\* The Bluetooth MAC address of the server device



Example MAC address:



```

84:14:4D:08:76:1C

```



Replace the MAC address in the code with your server device address.



---



\## How to Run



\### Step 1 – Pair the Devices



Pair the two laptops using Bluetooth.



Windows:

Settings → Bluetooth \& devices → Add device



---



\### Step 2 – Start the Server



Run the server on the gateway device:



```

python server.py

```



Example output:



```

Waiting for Bluetooth client connection...

Server MAC address: 84:14:4D:08:76:1C

RFCOMM channel: 4

```



---



\### Step 3 – Start the Client



Run the client on the second device:



```

python client.py

```





---



\## Testing



1\. Pair two laptops via Bluetooth.

2\. Run `server.py` on the server device.

3\. Run `client.py` on the client device.

4\. Verify that the server receives temperature data every \*\*5 seconds\*\*.







