
# Overview

This project allows care givers(elderly's child/grandchild or external care giver) to monitor an independent care receiver(elderly person) who needs minimum monitoring in case of unexpected incident, such as stroke or seizure. The care receiver's mobile app is directly connected to the hardware sensors(motion sensor and door sensor) and sends a notification to the care giver associated with a given care receiver.

## Technologies Used
OS Environment: CentOS, Android OS

Hardware: Bluetooth module, Arduino UNO

Backend Technologies: Java7, Tomcat7, Spring3, Google Cloud Messaging, RabbitMQ, MySQL


### Applications/Components
1. Android app: [AgingSafeSeniorMobile](https://github.com/caesarkim/AgingSafeSeniorMobile/wiki/Project-Description)
2. Backend Stack
* [Web Component](https://github.com/caesarkim/AgingSafeSenior) : This component is Spring-based web application which provides REST API and communicates with Android app in JSON request/response format and runs on Tomcat7. This web component provides basic features, such as a care giver/receiver's activation, login and register and proprietary features, such as receiving requests for refresing/resetting sensors connected to a care receiver's mobile phone, sending a notfication to a care giver's mobile phone through Google Cloud Messaging depending on a care recever's inactivity period.

* [MessagingComponent](https://github.com/caesarkim/aging-safesenior-messaging): This standalone component runs as a standalone component in the cloud server and is responsible for running Quartz scheduler monitoring a mobile app running on a care receiver's mobile phone and JMS client (connected to the RabbitMQ broker) sending a notification (triggered by a care receiver's phone) to the care giver's/care receiver's mobile phone. The notification delivered to a care giver is triggered by a care receiver's mobile phone. Another type of notification is command notification type which refreshes/resets Bluetooth sockets to the BLE-based sensors. It is because the front-end component(Android app) runs on the Android OS which controlls the thread scheduling/maintenance. If threads connected to the sensors are down because of the Android OS's battery maintenance or phone reboot, the backend scheduler will bring up those threads running on a care receiver's mobile phone. There is a service (running on Android app) which monitors these connection threads, but the quartz scheduler is just a backup component in case this service is down.

	1. Scheduler(Quartz) component:  The quartz scheduler job is responsible for checking which care receiver's phone's connections are unresponsive and refresing/resetting those phone. Multiple threads connected to the sensors behave inconsistently depending on the Android's thread management. So this scheduler brings up the threads in the Android app by sending a command to the care receiver's mobile phone. This is just a back up feature to monitor the threads running on a care receiver's phone.

	2. JMS Notification Sender: This class is responsible for sending alert notification to multiple care giver's mobile phone associated with a given care receiver, or sending command (Connection Check Status, Locating a care receiver (if there is an alert), refresing/resetting bluetooth connections).


Tasks
- [x] Built Arduino-based sensors
- [x] Developed the Android mobile app connected to the sensors
- [x] Developed the backend component[web component and messaging component]
- [x] Set up/configured the RabbitMQ broker, MySQL, Tomcat in the server
- [ ] Need to build Bluetooth Low Energy-based sensors. The classical Bluetooth sensors consume too much battery.
