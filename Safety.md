The safety in this project has to do with the equipment and with human beings! The car could hit any human walking around and possibly could cause severe damage. The safety is not only restricted in actions that the car could do. It has to do with the controller also. You can read more info about the safety derived by controller at its [[own wiki|https://github.com/BILLyTheLiTTle/RCController/wiki/Safety]].

## Problems
- **The connectivity problem**: The controller loses the connection with the router. The car would be running uncontrolled and it will be a danger for other people and for itself. The car should understand when the controller is disconnected and get some decision for everybody's sake. <!-- cron job -->
- **The collision problem**: The car will be used for any situation the user wants to. It could be in a track, in home or in public. In track the car should let the driver do the driving but in public it should have some electronics to help the driver. It should not crash to anything without trying, at least, to avoid it. <!-- multiple sensors -->
- **The hot problem feedback**: Every IC has limitations about the current that can pass from it. For example, Raspberry Pi has limitation at current for each pin but also at current from all the pins simultaneously. When the current goes near to this limit or above it the IC is getting warm. This project uses a lot (ok not a lot, but quite a few) of ICs so it could be easy to make a mistake about the current handling for any of them. Also the user should have a feedback about what is going wrong in order to immobilize the car and inspect it (if he wants). <!-- heatsink, thermistors -->
- **The detailed feedback problem**: A car that don't say a thing to the driver is what an every day driver wants to. A lot of info will annoy the most of the drivers. But, if you decided to give a try to this car you are not an every day driver. You want something more than the average. The car has to provide info for everything happening behind the scenes. And a simple colored item to a controller is not enough. It should be some codes, or text that inform the mechanic (not the driver) that stands behind every successful driver. That's how you win an rc car race. You always need a friend. <!-- print to console and ssh -->
- **The unfaithful problem**: You should not always believe what is written on websites in the Internet. Guess what? Now you are reading something from the Internet! Should you trust me and go and buy everything I mention here and there? Of course not. You can download the source code from [[here|https://github.com/BILLyTheLiTTle/RCCar]] and the controller from [[there|https://github.com/BILLyTheLiTTle/RCController/]]. Run the server code on your computer and if you have no problems you can start buying things. If you have any problem you could star an [[issue|https://github.com/BILLyTheLiTTle/RCCar/issues]]. <!-- This source code is written to run on any computer (not only Raspberry Pi). When this code runs on non-Raspberry Pi device it only prints the logs without using the code for pins. First try, then buy! -->

## Solutions

## Equipment
_The numbers of the smaller parts may be with different from the following number._

## Designs
blah blah blah

## Implementation
blah blah blah

## Software
blah blah blah