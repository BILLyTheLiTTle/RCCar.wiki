As already said 4 motors will be used for this car. One motor at each wheel. Also I want this to be fast, really fast. And the problems just keep rising. Let's mention every one of them and how are solved (are they?). 

## Problems
- **The velocity problem**: The car must be fast. And with torque. Who knows how many kilograms will be carried through the chassis at the final stage of this project? Also, I forgot to mention that it should be cheap! The budget is a finite number. So, what motors to use in order to have a fast and cheap car? <!-- 775 motors -->
- **The hot problem**: Fast and torque (described above) means current. If the current is large then the current in a stall phase of the motors or during the first move of the motors this means more current. More current means heat and heat means smoke. Where there is a smoke there is fire! More info about this problem could be found at the [[Safety]] section. <!-- heat sink and thermistors -->
- **The antenna problem**: High current with excessive voltage may create the antenna phenomenon to the cables that parse logic current. I don't want to have a true state (1) due to the antenna phenomenon. <!-- extra layer of plastic in cables -->
- **The noise problem**: [[One major drawback to working with motors is the large amounts of electrical noise they produce. This noise can interfere with your sensors and can even impair your microcontroller by causing voltage dips on your regulated power line. Large enough voltage dips can corrupt the data in microcontroller registers or cause the microcontroller to reset|https://www.pololu.com/docs/0J15/9]]. I did not solve this problem by myself but at least I found that exists. <!-- present the pololu website -->
- **The PWM problem**: Trying to solve on of the above problems I found a nice, big half bridge motor controller. The only problem it has is that it needs 2 pwm pins. 2 pwm pins for one motor...that means that I need 8 pwm pins form the Raspberry Pi. But Raspberry Pi only has 4 pwm pins! Should I go with I2C? No, it is slow communication protocol. Fast car with slow communication protocol does not sound good. Should I go with software pwm? No, because the CPU of the Pi will work overtime! So, what should I do? <!-- present the multiplexor 2x1 -->
- **The differential problem**: When every car is turning each wheel turns at different speeds. That's what differential does. The problem could solved be created 2 locked differential (front and rear) and the car probably is going to go sideways all day long. This could be fun but I needed something like differential. The car should be fun for everyone, not only for me, so it has to have something close to a differential. <!-- present the TcmImpl class -->

## Solutions

## Equipment

## Designs