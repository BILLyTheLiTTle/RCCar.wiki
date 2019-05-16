The steering system will make the vehicle to move at almost any (right or left!) direction. The most vehicles nowadays use the [[Ackerman steering|https://en.wikipedia.org/wiki/Ackermann_steering_geometry]]. This vehicle too, sticks with this option because we want:
- Simple mechanism
- Low power usage
- We want to avoid skidding
- Precise control
- Modify setup (caster, toe in/out, etc) according to user needs
- High speed stability
- Less coordination during turning

## Problems
- **The precision problem**: When the user wants to turn by 20° it should always turn by the same value. The system should be precise and steady at turning. It should be flexible (easy direction change) when the user wants to change direction but also, it should be sturdy enough when the vehicle passes from road bumps which tend to make the vehicle change direction.
- **The initial position problem**: The car cannot be in on state forever. During this off state and the fact that it is portable (take it to your hug and move it around) the car could hit somewhere and the front wheels will change direction. When the user turns on the car, the front wheels must point to the straight direction.
- **The torque problem**: We don't know what will be the weight at the final stage of the car. What will this vehicle carry? Also, during braking the weight distribution is reset and the front part of the car will have much more weight. Due to the above situation we must be sure that the steering mechanism will work with no problem.

## Solutions
- **The precision problem**: The only options here is to use precision controlled motors. The only options available are stepper and servo motor. Both of these could be used but we have some more problems to solve! Keep reading the solutions provided for the problems above in order to decide the best hardware to use.
- **The initial position problem**: Combining the solution of the "_The precision problem_" with the solution for this problem there is only one hardware device to use! The stepper motor does not have initial position and it needs extra hardware and software to define an initial position. There is no reason to implement something that is already implemented. The only difficulty here is that the position of the servo motor is set by the length of a pulse. But as I already said there is no reason to implement something that is already implemented. I decided to use [[ServoBlaster|https://github.com/richardghirst/PiBits/tree/master/ServoBlaster]] which is much easier and I had not to spend much time at the datasheet!
- **The torque problem**: The weight of the car at the final stage (no car guy has a project car at a final stage!) will be unknown. I will try to make it as light as possible but no one knows the weight of itself when the user decides to extend the functionality of the car (add a camera, move a bottle of beer around, etc). A servo that has enough torque and it is not expensive is [[MG996R|https://www.ebay.com/itm/MG996R-55g-Gear-Servo-Motor-Big-Torque-For-RC-Helicopter-Car-Robot-Arduino/272649661710?epid=821787708&hash=item3f7b2fad0e:g:9rwAAOSwkthZnowQ]]. Do you have any other [[suggestion|https://github.com/BILLyTheLiTTle/RCController/issues]] for the servo? Feel free to let the community know!

## Equipment
_The numbers of the smaller parts may be with different from the following number._
- 1 x [[MG996R|https://www.ebay.com/itm/MG996R-55g-Gear-Servo-Motor-Big-Torque-For-RC-Helicopter-Car-Robot-Arduino/272649661710?epid=821787708&hash=item3f7b2fad0e:g:9rwAAOSwkthZnowQ]]

## Designs
blah blah blah

## Implementation
blah blah blah

## Software
blah blah blah