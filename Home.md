Article by: Amber Macías, Estefanía Larsen, and Sofía Sada (sofia.sada.segovia).

## **Introduction**

For the purposes of this article our group of three  wanted to a) learn something entirely new and exciting, b) change our own perceptions of a technology which we originally thought of as out of reach and finally, c) share our experience with fellow co-workers who might dare and venture out into the unknown, such as we did.

For this we used the following:  
1.Technologies/Frameworks/Brokers:   1.Ionic Framework 
2.Android Studio 
3.MQTT 
4.HiveMQ 
5.Python  

2.One (1) Raspberry Pi 3 
3.One (1) electrical breadboard with jumper cables & resistors (more on that later) 
4.One (1) led light

## **1. What is MQTT? What is a Broker?**

The Message Queueing Telemetry Transport (MQTT) is quickly becoming one of the principal protocols for IoT (Internet of Things). In a broad sense, the IoT is a network of smart computers, devices, and objects that collect and share vast quantities of data. It’s basically about joining the physical and digital worlds. In 2020, 50 billion devices are expected to be connected over the internet. 

The MQTT transfer protocol is quickly emerging as the standard for IoT, thanks to its lightweight overhead, publish/subscribe model, and bidirectional capabilities. 

MQTT was created to be bandwidth-efficient and to use little battery power.  The protocol is based on a publish/subscribe architecture opposed to HTTP with its request/response model.  There are many advantages to use MQTT. Firstly, using MQTT is easy, anyone with any level of difficulty can use it since the protocol is built on dependability and simplicity.

![MQTT Scheme](https://user-images.githubusercontent.com/42478155/54931382-80ac6a00-4ede-11e9-80c3-baf9de4965c7.png)

We can use MQTT for many real-life scenarios and solutions. For example: 
•To collect data from a sensor or a set of sensors. Such as, to gather real-time data from loads of devices like smartwatches, car sensors, and more.  
•Synchronize sensors like motion sensors for robbery detection or fire detectors, to check if a threat is occurring.  
•It can be used to find out if an alert message has been sent effectively.  
•To monitor health criteria through sensors for patients.  

## **Main Concepts**

### **Publish/ Subscribe**

A device (or clients) can publish messages or subscribe to a specific topic to receive those messages.

![MQTT Scheme](https://user-images.githubusercontent.com/42478155/54931681-1a741700-4edf-11e9-8fe5-8aa512fd3291.png)

### **Messages**

Messages are the data that you want to transfer between your devices, it can also be a command to turn something on and off, for example.

### **Topics**

Topics are how you indicate interest for incoming messages or the way you designate where you want to publish your message. The topic is considered the actual routing information for the broker .  

Topics are shown as strings separated by slashes. The slashes indicate the topic level. They are case sensitive.

![MQTT Scheme](https://user-images.githubusercontent.com/42478155/54931981-a7b76b80-4edf-11e9-8342-5286bd2c48b4.png)

## **Broker: HIVEMQ**

The broker (a server) is the main communication point. It receives all messages, it filters the messages, determines who is interested in it and then publishes (transmits) the message to all subscribed clients. We decided to go with HiveMQ given that it allows you to subscribe to topics and devices from different networks, and because it’s an open server we could use for free.

## **2. Implementing The MQTT Service In An Ionic App**

Given the scope of the demo and article, we are going to stick to describing our process regarding MQTT implementation, we will not go into building or running an app with ionic.  

For our app we had to install the Paho client and import it in our MQTT service.

![paho script](https://user-images.githubusercontent.com/42478155/55013366-9ab57d80-4fae-11e9-977a-63e49bead08a.png)

Here, we are connecting to our HiveMQ broker with its particular hostname (broker.mqqtdashboard.com), port and our clientId:

![script](https://user-images.githubusercontent.com/42478155/55013425-ba4ca600-4fae-11e9-9df9-51a0ea396744.png)

We attempt to connect with the Paho client’s connect method: this.client.connect. 

Here we are subscribing to topics that were created dynamically by the app’s user. In this case, “subscribe” is another method direct from the Paho client.

![script](https://user-images.githubusercontent.com/42478155/55013515-de0fec00-4fae-11e9-9c65-86486b3725bd.png)

To change the state of our device (ON = 1/OFF = 0) we need to send a message, we do this with a toggle button on the list page (where all the devices are listed). When a user clicks on the toggle button to turn on the device, the changeState method is called that takes in the TopicID and Device as parameters. You can see how we implemented this in the list.html file.  

![script](https://user-images.githubusercontent.com/42478155/55013564-f8e26080-4fae-11e9-9195-5dbf9ff91609.png)

In the list.ts file the changeState method changes the device state, it then calls the SendMessage function from the MQTT service, taking in as parameters the Topic and the message that will be the device ID and the device state: 


![](https://user-images.githubusercontent.com/42478155/55013622-16afc580-4faf-11e9-8822-dc7e371e7971.png)

![](https://user-images.githubusercontent.com/42478155/55013654-2af3c280-4faf-11e9-9d07-91ff04b5b8ce.png)


Finally, we were able to access and run our app directly from our phones using Android Studio. To learn more about how to deploy an ionic app, check out this link.

We used the command: ionic cordova run andriod  –device, to view the app directly on our smartphones.

To see the full code, visit the demo’s repository here.

## **3. HIVEMQ Dashboard**

![](https://user-images.githubusercontent.com/42478155/55013888-a2c1ed00-4faf-11e9-9da7-fde7ee5291c9.png)

We can insert a Group Name, a Topic ID and a Device Name (all required fields) for each device (photo is optional) and save it by clicking on the Add Device button in the bottom.

![](https://user-images.githubusercontent.com/42478155/55013981-cf760480-4faf-11e9-8504-8406fea859b0.png)

Now that we have our custom devices set up, we can change the device’s state and publish a message to the broker with the toggle button. 

![](https://user-images.githubusercontent.com/42478155/55014069-f7656800-4faf-11e9-8cae-29ee3d397d49.png)

In the HiveMQ dashboard, we subscribe to our specific topic to be able to listen for incoming messages. The link to subscribe and view the messages is here. 

As soon as we subscribe, we can see our app’s published messages in real-time. 

![](https://user-images.githubusercontent.com/42478155/55014125-0a783800-4fb0-11e9-8724-b459dee77612.png)

## **4. Working with the Raspberry PI 3 & the Breadboard**

To test our application, we wanted to go a step further and work with a microcontroller or a single board computer to receive messages and turn on a single led light. We figured this could be a good, basic way to simulate a smart home with our app. We went for the raspberry pi 3 due to availability, but a microcontroller like the nodemcu is a much cheaper option for these types of applications.  

Knowing little to nothing about circuits, we sought out help from mechatronics majors (thanks, Diego & Josué) to help us out with wiring, the breadboard (below) and the Raspberry Pi’s GPIO.  

Here’s a simple guide for connecting the raspberry pi to the breadboard (and a LEDlight to the breadboard): https://www.raspberrypi.org/magpi/pi-101-breadboard/ 

First, we connected the Raspberry Pi’s pins with the breadboard. Notice only 3 jumper cables are in use and only the blue led light is being connected for the purposes of this demo:

![](https://user-images.githubusercontent.com/42478155/55014219-31366e80-4fb0-11e9-8618-55975909baa5.png)
![](https://user-images.githubusercontent.com/42478155/55014365-76f33700-4fb0-11e9-8a18-d08c59b76046.png)

Next, we proceeded to turn on the raspberry pi and start working on the python script. The raspberry pi has Raspbian as its operating system, and we used thonny as the IDE for the python script (python v 3).  

Concepts to consider: 
•GPIO:  General Purpose Input Output. The Raspberry Pi 3 board has two rows of pins, and they make it possible for the digital and the physical to be connected. They work like switches and, in the case of our demo, we switch between GPIO.HIGH or GPIO.LOW to establish which pin is set on or off (high = on, low = off). 
•Reference

We needed to install the GPIO pin numbering specific to the Raspberry Pi 3, to get proper ‘switch’ functionality from the pins, as well as the Paho Client we used in our mobile app.  

![](https://user-images.githubusercontent.com/42478155/55014422-8ecabb00-4fb0-11e9-899c-08bb02016f78.jpg)
![](https://user-images.githubusercontent.com/42478155/55014478-a609a880-4fb0-11e9-8f3d-09deab96cab5.jpg)

Subscribing to our test topic and hostname for HiveMQ  (broker.hivemq.com) was easy, and it allowed us to test if a message was being received every time with changed the state of any Device registered on our app from OFF to ON and vice-versa. This is the basic code and message we received when running the program and turning Device #2 ON from our app:  

![](https://user-images.githubusercontent.com/42478155/55014537-c174b380-4fb0-11e9-92cc-72b39ea40d23.png)
![](https://user-images.githubusercontent.com/42478155/55014579-d8b3a100-4fb0-11e9-8bdd-622c8c9a7385.png)

It was time to remotely switch our blue led light ON and OFF by changing the state of Device #1 from our app. Although our app was publishing a 0 or 1 depending if a device was switched on or off, our subscribed program received it as a string with “true “(ON) or “false” (OFF). To keep things simple, we added a conditional to check If the string message had a “true” or “false” to it.  

![](https://user-images.githubusercontent.com/42478155/55014646-f6810600-4fb0-11e9-9d04-3182d3a41559.png)

We ran our program and hey, it worked!  

![](https://user-images.githubusercontent.com/42478155/55014695-0dbff380-4fb1-11e9-9499-9f37b2f7699a.gif)
![](https://user-images.githubusercontent.com/42478155/55014737-1fa19680-4fb1-11e9-9c3b-0e641495d3cb.gif)

## **5. If we went the extra mile…**

One of our co-writers (Amber) has experience with 3D printing, so we added a 3D model of an electrical outlet box to our repository.  

 Here’s a render of the box, courtesy of Amber:

![](https://user-images.githubusercontent.com/42478155/55014865-5d9eba80-4fb1-11e9-9130-60025121274b.png)

Here it is printed out: 

![](https://user-images.githubusercontent.com/42478155/55014943-845cf100-4fb1-11e9-83c6-dad545977d82.png)

The Python script for the raspberry pi can be adapted to include switches for all devices. We can connect the GPIO to a relay module (pictured below), which will then connect to electrical outlets. If all is connected correctly, our initial demo should be able to work in the same way to control multiple devices through this box. 

Here’s a diagram of how we could connect these different components:

![](https://user-images.githubusercontent.com/42478155/55015006-ac4c5480-4fb1-11e9-9843-63dc29e5fbb2.jpg)
![](https://user-images.githubusercontent.com/42478155/55015126-e584c480-4fb1-11e9-8fe7-52e8bc95a044.jpg)

## **Conclusion**

As we can see, MQTT is adaptable and easy to implement and comprehend. It is very lightweight and can work with many types of devices while using little bandwidth. It can be used for different real-life uses as we saw throughout our demo.  

Working with MQTT for this demo led us to dive into many other technologies in the process. Yes, it was a challenge for us and yes, we still have much to learn, but ultimately this experience has given us the confidence to work with such technologies again.  

All in all, it was a very illuminating project 😉  We would like to give a special thanks to Diego Soriano and Josué Torres for their help and guidance during the creation of our demo.

 Thanks for reading!  

 -Estefanía, Amber, Sofía

 

## **References**

https://www.zdnet.com/article/what-is-the-internet-of-things-everything-you-need-to-know-about-the-iot-right-now/ 

https://inductiveautomation.com/what-is-iiot 

https://www.hivemq.com/blog/how-to-get-started-with-mqtt 

https://www.netguru.co/codestories/mqtt-a-real-life-use-case-analysis 

https://randomnerdtutorials.com/what-is-mqtt-and-how-it-works/ 

http://blog.teamtreehouse.com/an-introduction-to-websockets
