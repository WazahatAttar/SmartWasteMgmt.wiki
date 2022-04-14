# High Level Architecture

![image](https://user-images.githubusercontent.com/97213222/163343366-cb2964d0-64c8-4411-a0cb-1751c407390b.png)

The Arduino microcontroller is equipped with a Ultrasonic Sensor (HC-SR04) which measures the level of garbage in the distbin and sends the data at regular intervals to AWS over WiFi with the assistance of NodeMCU ESP8266. This Data is simultaneously stored in the cloud database and published over a Webapp that will serve as a central dashboard.

# Detailed Internal Working

Following image illustrates the internal working components and the data flow in detail:

![image](https://user-images.githubusercontent.com/97213222/163344701-614e73e1-b8e8-4cfb-a419-5a2b8192674b.png)

As can be seen from the above diagram, the NodeMCU will publish data to the AWS IOT Core service via the **MQTT protocol**.

![image](https://user-images.githubusercontent.com/97213222/163346634-e9506171-0c67-43cc-b19f-cc4698bd5197.png)

Residing on top of the TCP/IP network stack, MQTT is a lightweight publish/subscribe messaging protocol designed for low-bandwidth, high latency, unreliable networks. MQTT's features make it an excellent option for sending high volumes of sensor messages to analytics platforms and cloud solutions, which is why it is a popular choice for sending data to **AWS IOT Core**.

![image](https://user-images.githubusercontent.com/97213222/163346993-49d41b48-3296-4949-b22b-3d04284160d8.png)

AWS IoT Core is a managed cloud service that lets connected devices easily and securely interact with cloud applications and other devices. AWS IoT Core can _supposedly_ support billions of devices and trillions of messages, and can process and route those messages to AWS endpoints and to other devices reliably and securely.

The data will then be fetched from the AWS IOT core to **Amazon DynamoDB** and stored as a record. This is achieved by configuring policies and rules linking the DynamoDB table and the IOT Core service.

![image](https://user-images.githubusercontent.com/97213222/163347612-9ef20f11-65f7-4ea8-84d9-2609165a2683.png)

The data will be fetched from the DynamoDB table via an AWS Lambda function, which can be accessed with an API Endpoint

![image](https://user-images.githubusercontent.com/97213222/163348556-4646dd3e-c088-4a18-92ec-813791c01644.png)

Finally, this data will be published on a Webapp, that will auto-update with the latest value periodically
