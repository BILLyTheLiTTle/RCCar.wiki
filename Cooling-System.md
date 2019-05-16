As any ambitious person I tried to look other companies how are cooling their systems (combustion and electric engines). I decided to continue with Tesla's industry idea. It is really good and I really liked it. Soon enough I understood that this was way out of my budget and I should keep the same  principle but with a different implementation.

## Equipment
_The numbers of the smaller parts may be with different from the following number._
- 1 x [[MG996R|https://www.ebay.com/itm/MG996R-55g-Gear-Servo-Motor-Big-Torque-For-RC-Helicopter-Car-Robot-Arduino/272649661710?epid=821787708&hash=item3f7b2fad0e:g:9rwAAOSwkthZnowQ]]

## Designs
I did not designed this system in any software application! I used the old school pen-n-paper technique! Of course I am not going to show you my handwriting designs but the main idea was the following:

### Circuit
Water tank outlet -> Water pump inlet -> Water pump outlet-> Cooling block inlet -> Cooling block outlet -> Radiator inlet -> Radiator outlet -> Water tank inlet

### Details of circuit
1. Water tank outlet: Get the water from the lower hole of the tank and pass it to the circuit.
2. Water pump inlet: Get the water from the tank.
3. Water pump outlet: Pass the water to the circuit.
4. Cooling block inlet: The water just enters the block to cool the batteries.
5. Cooling block outlet: The water just exits the block in a higher temperature due to the batteries heat dissipation.
6. Radiator inlet: The water passes to the radiator through its higher hole.
7. Radiator outlet: After the water gets cool it leaves the radiator from the lower hole to the circuit.
8. Water tank inlet: The cooler water will enter the tank.

### More details
The **water tank** will be used for filling water in case of leakage. Also if anything is wrong with the pressure in the circuit the most vulnerable bit for leakage of the circuit will be the cap of the water tank, so the circuit will have a controlled leak. The water tank must always receive the cooler water because it is plastic and I want less pressure in it.

At front of the car there is the **radiator** with a fan at the back side. The fan "inhales" from the radiator area and "exhales" back and up. This way the water will decrease its temperature before leaving the radiator.

The **water block** will be in touch implicitly (using the bottom part of an aluminium food container) with the batteries in order to lower their temperature.

## Implementation