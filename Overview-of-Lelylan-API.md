##What is API

What is LELYLAN API? 
Lelylan is an IoT cloud platform based on a lightweight microservices architecture. 
The Lelylan platform is both hardware-agnostic and platform-agnostic. This means that you can connect any hardware, from the ESP8266 to the most professional embedded hardware solution and everything in between - and it can run on any public cloud, your own private datacenter, or even in a hybrid environment, whether virtualized or bare metal. 
Lelylan offers features and REST APIs for users to be able to integrate their home systems and electronic devices and be able to control them from the web. The Lelylan API allows developers to access and integrate the functionality of Lelylan with other devices, systems, and applications. Lelylan makes it easy for developers to monitor and control all devices in your house providing a simple, self descriptive and consistent representation of them. Lelylan maps every device in your house to a unique URI which will provide a simple access over it. 
With Lelylan developers can build secure applications and services that use real-time data coming from the real world to create the future connected house. 
Lelylan breaks up the Internet of Things complexities by providing a highly elastic and highly scalable way to build, deploy and manage modern iot applications based on microservices. Based on a clear API, a complete test suite, and a secure communication (HTTP, MQTT), every service is dedicated to one task (e.g. mqtt, device api, webhooks) creating an easier to maintain code and reducing the time to market by ~30%. 

http://dev.lelylan.com/

https://www.programmableweb.com/api/lelylan

http://www.rubydoc.info/gems/lelylan-rb/0.0.3

##Overview

[Lelylan API](https://dev.lelylan.com/api) lets you monitor and control any physical devices such as cameras, locks, coffee machines etc. in real time. It is based on three key concepts: devices, physicals and types. 

### Devices

The term "Device" is used for everything you interact with in your daily life like sensors, lights, thermostats, locks, bikes, cars and much more. Using Device API, you can create, monitor and control any of those objects you interact with.

### Physicals

Physicals are the real objects you interact with, whereas Devices are their virtual representations. In order to start using Lelylan and interacting with the physical world, the physical device needs to have an Internet connection and implement the Physical API.

### Types

Types describe the structure of a device. Basically, every Type is a collection of three key elements: properties (what vary during time), functions (what a device can do) and statuses (the status of the device at a specific time)

The developer can use Lelylan API in a variety of environments including Python, Ruby, AngularJS, Node.js and Curl.

## Device API

The Device API allows one to interact with devices. Using this API, one can define, monitor, update and activate or deactivate a device. Remember that a device need not be connected physically to the real world, it may just be a representation of any object.

### Functions

There are several functions under the Device API. For the CURL user, all functions are called by accessing some directory of the URL https://api.lelylan.com - so, for example, the first GET function will be called as follows:

    GET https://api.lelylan.com/devices/:id

Most functions have optional additional arguments, but it's quite tedious to have a UNIX-style "man page" here, so these can be found at the [Lelylan API Center](http://http://dev.lelylan.com/api) for the curious reader.

The functions are listed below:

#### GET /devices/:id
Returns extended information for the device with the given ID. An example output can be found at the end of this section.

#### GET /devices/:id/privates 
Returns private information for the device with the given ID.

#### GET /devices
Returns a list of all owned devices.

#### POST /devices
Creates a device and then retrieves extended information from the newly-created device (i.e. GET it).

#### PUT /devices/:id
Updates a device, then GETs it.

#### PUT /devices/:id/properties
Updates a device's properties, then GETs it. This change is also propagated into the real world, if applicable.

#### DELETE /devices/:id
Deletes a device and GETs it ("shoot first, ask questions later").

#### POST /activations
Activates a device through its activation code and then GETs it.

Activation codes to devices are similar to keys - the initial creator of the device is given the activation code upon creation and is considered the owner of that device until they deactivate the said device. Upon deactivation, the "ownership" passes to whomever activates the device next.

#### DELETE /activations/:activation-code
Deactivates a device, then GETs it. The device remains under the current owner's ownership until it is claimed (activated) by someone else.

### Example API Usage: retrieve a lightbulb's information

Let us say we have a lightbulb represented with device ID 5042344b95fc441000000001. (Note the mind-bogglingly large hexadecimal identifier - there are a **lot** of things on the Internet of things.) We can use the GET function via curl as follows to get information for the bulb:

    curl https://api.lelylan.com/devices/5042344b95fc441000000001 \
     -H 'Authorization: Bearer <token>'

An example HTML body response is below:

    {
      "uri": "https://api.lelylan.com/devices/5042344b95fc441000000001",
      "id": "5042344b95fc441000000001",
      "name": "Light",
      "type": {
        "id": "5042310470eda60a0000000d",
        "uri": "https://api.lelylan.com/types/5042310470eda60a0000000d"
      },
      "categories": ["lights"],
      "physical": { "uri": "https://arduino.house.com/5042205c70eda61" },
      "pending": false,
      "properties": [{
        "uri": "https://api.lelylan.com/properties/518be5a700045e1521000001",
        "id": "518be5a700045e1521000001",
        "value": "off",
        "expected": "off",
        "pending": false,
        "accepted": [
          { "key": "on", "value": "On" },
          { "key": "off", "value": "Off" }
        ]
      }, {
        "uri": "https://api.lelylan.com/properties/50420c3a267ff51300000001",
        "id": "50420c3a267ff51300000001",
        "value": "100",
        "expected": "100",
        "pending": false,
        "accepted": []
      }],
      "owner": {
        "id": "5036227a4f1b030200000001",
        "uri": "https://api.lelylan.com/people/5036227a4f1b030200000001"
      },
      "maker": {
        "id": "5036227a4f1b030200000001",
        "uri": "https://api.lelylan.com/people/5036227a4f1b030200000001"
      },
      "activated": true,
      "created_at": "2013-05-13T14:22:11Z",
      "updated_at": "2013-05-13T16:41:57Z",
      "updated_from": "Alice"
    }

The body response is of the format "<variable_name>" : "<variable_value>" and pretty self-explanatory. A close inspection of the above reply will reveal that the device has the name Light, is of the category "Lights", represents a physical lightbulb that can be found at the URI `https://arduino.house.com/5042205c70eda61`, has an owner that has some ID can be found at yet another URI `https://api.lelylan.com/people/5036227a4f1b030200000001` and was activated by Alice. Note that the way everything is linked provides easy access from a physical object to its virtual representation to its owner.

A more detailed explanation of variables can be found at the [Lelylan API Center](http://dev.lelylan.com/api#get-a-device).

## Physical API

###What is a Physical Device

Physical devices are the objects you touch and interact with everyday of your life like lights, bikes, cars and more. Physical devices are characterized only by their properties. This way physical devices are easy to build, still giving the chance to extend their functionalities by adding new services (e.g. functions, rules engines, sceneries, etc.) on top of Lelylan.
![Abstraction of physical block](http://dev.lelylan.com/assets/architecture-2-a8973428d5e9aa39d14b4f3ab8a38bfc.png)
###How does it work

Any request sent to the Lelylan API is forwarded to the physical device, which is in charge of applying the desired changes and of sending back a confirmation message when those are made. The physical device also needs to send to communicate to Lelylan when its status changes (for example somebody turns a light on using a physical switch). 

###MQTT
MQTT is a publish/subscribe, extremely simple and lightweight messaging protocol, designed for constrained devices and low-bandwidth, high-latency or unreliable networks. It provides full API interaction, as well as push notifications and subscriptions.

###URI Flow
If MQTT isn't available use the URI Flow. It makes the physical device accessible through a Public IP Address and if you do not have one, you can create a tunnel with solutions like ngrock, Forward or Pagekite.

##Type API
Lelylan's type API describes devices' structure. Type is consist of following three key  elements; properties, functions and statuses. Properties are what may vary in time, like  status of device, or brightness of a displaY etc. Functions are what the device is capable of like turning on-off, changing brightness etc. Statuses are what the device is doing in a specific time, like a device can be busy, on, off etc.

Type API's functions break down in 4.

###Type API
 
This part is about getting extended information about a type, listing owned types, creating new types, or deleting types.

###Properties API

This part is about getting detailed information about the properties of a device, listing properties, creating and deleting properties.

###Functions API

This is the part where user can have information about functions of a device, create a function delete a function, or list the owned functions.

###Status API

This part is for getting detailed information about status of a device, deleting a status, creating a status, listing the owned statuses.


You can have more information about Type API functions from [here](http://dev.lelylan.com/api#api-type).



##Realtime API
..
###Overview
Leylan’s real-time updates give us capability of getting notifications instantly. The API has two basic features:

1)It posts to consumer’s servers new data when it is available rather than polling the Lelylan servers to detect to perceive what's going on.

2)Developers running servers like AngularJS can provide real-time experiences to their users.
###How to Start
Register a client to obtain a Client ID and Client Secret and create a callback URL. It is that simple.

Note: This callback URL must support the post method.
###Events
To get real-time updates you should subscribe to a resource its related event. The table below describes the available resources and event that you can subscribe.

![Table](http://i.imgur.com/BjohJEf.png)
###Receiving Updates
When a user creates an event, a post request is sent to the callback URL defined in the subscription.
####Payload Example
    {
      "subscription": { "id": "50f54f5f5e74ef2873000006" },
      "resource": "devices",
      "event": "create",
      "nonce": "6c84fb90-12c4-11e1-840d-7b25c5ee775a",
      "data": {
         "uri": "http://api.lelylan.com/devices/5042344b95fc441000000001",
         "id": "5042344b95fc441000000001",
         "name": "Closet dimmer",
         "type": { "uri": "http://api.lelylan.com/types/5042310470eda60a0000000d" },
         "pending": false,
         "created_at": "2012-09-01T16:00:32Z",
         "updated_at": "2012-09-01T16:00:32Z",
         "properties": [{
            "uri": "http://api.lelylan.com/properties/50420c7e267ff51000000001",
            "id": "50420c7e267ff51000000001",
            "value": "on", "physical": "on" }],
         "physical": {
            "uri": "http://nodes.lelylan.com/mqtt/devices/5042205c70eda61000000003"
         }
      }
    }

####Explanation

![Explanation](http://i.imgur.com/jhmk6Zz.png)

####Callback response
When the callback URL is called, it is responded with a 2xx HTTP status. If a different HTTP status is received, Lelylan will try to re-send the payload 10 times with an exponentially growing delay between the requests (1 sec, 3 secs, 9 secs, 27 secs, ..., 16 hours). If there will be 10 failed call attempt the event is set as processed and no more calls are made.

####Security check
Verify the X-Hub-Signature header to see if the received payload comes from Lelylan. This is a SHA-1 signed hexadecimal digest using your client secret as key and the payload as message.

###Subscribtion API
In order to get realtime notification, one should need to create a subscription. Check out the Subscriptions API above to undestand how to receive the desired updates.
###Get a Subscribtion

GET /subscriptions/:id

Returns extended information for a given subscription identified from its ID. Here, the only parameter is id.

`GET http://api.lelylan.com/subscriptions/:id`

Example request in Python
    
    import lelylan
    from lelylan import oauth, subscriptions
    oauth.oauth('<client_id>', '<client_secret>')
    
    subscription = subscriptions.get_sub('<id>')
Example respons

`HTTP/1.1 200 OK`

Example Body Request

    {
      "uri": "http://api.lelylan.com/subscriptions/508acdffd033a9ea77000026",
      "id": "508acdffd033a9ea77000026",
      "client": { "uri": "http://people.lelylan.com/oauth/applications/508acdffd033a9ea77025" },
      "resource": "devices",
      "event": "property-update",
      "callback_uri": "http://callback.com/lelylan",
      "created_at": "2012-10-26T17:53:03Z",
      "updated_at": "2012-10-26T17:53:03Z"
    }

The response is explained in the following table:

![Table2](blob:http://imgur.com/9a4c8c2f-b824-4d2d-9278-4f5789d7c9c4)
## Resources

* [Lelylan Dev Center](http://dev.lelylan.com/)