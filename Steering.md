The steering system will make the vehicle to move at almost any (right or left!) direction. The most vehicles nowadays use the [[Ackerman steering|https://en.wikipedia.org/wiki/Ackermann_steering_geometry]]. This vehicle too, sticks with this option because we want:
- Simple mechanism
- Low power usage
- We want to avoid skidding
- Precise control
- Modify setup (caster, toe in/out, etc) according to user needs
- High speed stability
- Less coordination during turning

## Problems
- **The precision problem**: When the user wants to turn by 20° it should always turn by the same value. The system should be precise and steady at turning. It should be flexible (easy direction change) when the user wants to change direction but also, it should be sturdy enough when the vehicle passes from road bumps which tend to make the vehicle change direction. <!-- something with precision, stepper or servo -->
- **The torque problem**: We don't know what will be the weight at the final stage of the car. What will this vehicle carry? Also, during braking the weight distribution is reset and the front part of the car will have much more weight. Due to the above situation we must be sure that the steering mechanism will work with no problem. <!-- Present the super strong servo you found -->
- **The initial position problem**: The car cannot be in on state forever. During this off state and the fact that it is portable (take it to your hug and move it around) the car could hit somewhere and the front wheels will change direction. When the user turns on the car, the front wheels must point to the straight direction. <!-- present the servoblaster library -->

## Solutions
- **The precision problem**: The only options here is to use precision controlled motors. The only options available are stepper and servo motor. Both of these could be used but we have some more problems to solve! Keep reading the solutions provided for the problems above in order to decide the best hardware to use.
- **The torque problem**: We don't know what will be the weight at the final stage of the car. What will this vehicle carry? Also, during braking the weight distribution is reset and the front part of the car will have much more weight. Due to the above situation we must be sure that the steering mechanism will work with no problem. <!-- Present the super strong servo you found -->
- **The initial position problem**: The car cannot be in on state forever. During this off state and the fact that it is portable (take it to your hug and move it around) the car could hit somewhere and the front wheels will change direction. When the user turns on the car, the front wheels must point to the straight direction. <!-- present the servoblaster library -->

## Equipment
_The numbers of the smaller parts may be with different from the following number._

## Designs