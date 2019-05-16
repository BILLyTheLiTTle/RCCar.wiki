A car without electrics is still a nice car, race car probably. No one need them during the daylight apart from the signal we make with the long-range lights in order to say hello or give our priority to some other driver! Also we could say hello using the horn, but I am not in a mood to create a car which makes sounds. How do you feel when you hear an ambulance? Worried! How do you feel when you hear a police car? Guilty! So, this car will make no sounds at my home! We are getting, a bit, out of topic but it is ok. It is the introduction paragraph after all. Keep reading if you want to stay on topic!

## Problems
- **The light beams problem**: Every car has three ranges light beams. When I decided to add electrics for this car I knew I had to implement something that the user has used to. So, I stick to the common use of lights. I would like the lights to have some stages to the light beam. Low beam should a low light for the first LED, driving beam should be a full light from the first LED and a low beam from a second one, etc. I believe it is more beautiful to implement the lighting this way. How it could be done? How to implement the light beams? <!-- parallel resistors -->
- **The pins problem**: The problem which arises here is a consequence of "_The light beams problem_". I could not afford to use a lot of pins from Raspberry Pi, neither to use expensive or complicated hardware to handle the lights. They are just the lights. <!-- shift registers and uln2803a will give us a lot of pins cheaply -->
- **The hot problem again**: This is not a problem at all! How much current could an LED drain? A little, to be realistic, very little. But what happens when you use the a lot of LEDs? A lot of LEDs could push your ICs to their amperage limitation! Better safe than sorry! More info about this problem could be found at the [[Safety]] section. <!-- thermistors -->

## Solutions

## Equipment
_The numbers of the smaller parts may be with different from the following number._

## Designs
blah blah blah

## Implementation
blah blah blah

## Software
blah blah blah