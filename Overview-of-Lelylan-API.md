##What is API
..
##Overview and Device API

Overview

[Lelylan API](https://dev.lelylan.com/api) lets you monitor and control any physical devices such as cameras, locks, coffee machines etc. in real time. It is based on three key concepts: devices, physicals and types. 

Devices

The term "Device" is used for everything you interact with in your daily life like sensors, lights, thermostats, locks, bikes, cars and much more. Using Device API, you can create, monitor and control any of those objects you interact with.

Physicals

Physicals are the real objects you interact with, whereas Devices are their virtual representations. In order to start using Lelylan and interacting with the physical world, the physical device needs to have an Internet connection and implement the Physical API.

Types

Types describe the structure of a device. Basically, every Type is a collection of three key elements: properties (what vary during time), functions (what a device can do) and statuses (the status of the device at a specific time)

You can use Lelylan API in a variety of environments including Python, Ruby, AngularJS, Node.js and Curl.

##Physical API

###What is a Physical Device

Physical devices are the objects you touch and interact with everyday of your life like lights, bikes, cars and more. Physical devices are characterized only by their properties. This way physical devices are easy to build, still giving the chance to extend their functionalities by adding new services (e.g. functions, rules engines, sceneries, etc.) on top of Lelylan.
![Abstraction of physical block](http://dev.lelylan.com/assets/architecture-2-a8973428d5e9aa39d14b4f3ab8a38bfc.png)
###How does it work

Any request sent to the Lelylan API is forwarded to the physical device, which is in charge of applying the desired changes and of sending back a confirmation message when those are made. The physical device also needs to send to communicate to Lelylan when its status changes (for example somebody turns a light on using a physical switch). 
##Type API
..
##Realtime API
..

## Resources

* [Lelylan Dev Center](http://dev.lelylan.com/)