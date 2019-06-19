## Short Description
This is the server which runs on Raspberry Pi 3 and it is responsible to respond to the actions from [[RCController|https://github.com/BILLyTheLiTTle/RCController]] and apply these actions to the hardware. I decided to control the car using HTTP and any other communication protocol because I believe it is more expandable for more use cases and for not advanced users. It will be a good choice to control it remotely (far away from your location) using port forwarding in order to keep an eye to your house. It was never made to be a camera but it is still a Raspberry Pi on it and you can use it as you want.

## Requirements
The hardware requirements will be mentioned in each section. The software requirements are:
- [[Raspbian|https://www.raspberrypi.org/downloads/raspbian/]]
- [[ServoBlaster|https://github.com/richardghirst/PiBits/tree/master/ServoBlaster]]
- Oracle JDK 8 or newer
- Most recent version of [[Kotlin compiler|https://kotlinlang.org/docs/tutorials/command-line.html]]
- Any other software needed is already included (pi4j library) or will be downloaded automatically (gradle) during the first run.

## Run
<!--./gradlew bootrun -->

## Engine
The server listens for requests to change the engine state. Starting the engine works like a handshake between the client and the server. Stopping the engine works as a goodbye between the client and the server.

## Steering
The steering systems could be implemented in various ways. The most common ways are:
- Differential steering: You rotate the wheels with different speeds at each side of the vehicle.
- Skid steering: You rotate the wheels at both sides, but to the opposite direction.
- Ackerman steering: You point the front wheels at the direction you want the vehicle to follow.
I decided to go with the Ackerman steering, because the majority of the people find it easier. I also think that it is more fun to drive with this kind of steering setup. If you agree with me keep reading [[here|Steering-System]] but if you don't, I wish you luck in drifting with other steering setups!

## Transmission
This car is going to be 4WD (or AWD if I could). In order to achieve it I am going to use 4 motors. Anything less would be a compromise. There will be a difficulty about simulating the differential. Each speed must have a different speed according to the angle of steering wheel and not only! Keep reading [[here|Transmission-System]] to find out what is going on behind the scenes!

## Safety
Some times I noticed that the controller (handheld device) loses the WiFi signal for a short time period. Imagine what could happen in case you are in full throttle (with fasts motors), you need to prepare the car to attack to the corner and suddenly you lose connection. You have to build everything from the beginning! Keep reading [[here|Safety-System]] more information!

## Electrics
Who needs an RC car with small lights on it which cannot lights even themselves? The answer is obvious, everybody! This car is made to be fun. So, it will have some cheap LEDs on it, with a base circuit which could be easy understood and expendable. Read [[here|Electrics-System]] and let me light up your way!

## Cooling System
As every car so this one has a way to cool down the things. It uses water cooling for batteries and air cooling for motors. Read [[here|Cooling System]] for more details.

## Power System
Where all this power comes from? How do generate this power? Read [[here|Power System]] for more details.

## Suspension System
Nothing nifty [[here|Suspension System]]. Just a regular double wishbone geometry.

## FAQ
Here you can find answers in questions that I had received a lot. I hope to receive more questions to add to [[this section|FAQ]].