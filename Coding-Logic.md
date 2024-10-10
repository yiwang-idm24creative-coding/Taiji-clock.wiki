**1. Declare Variables：**
* MousePressed
* circles generations
* particles generations
* variables of Taiji
* Sound Variables：oscillator，volume group，frequency(pitch)，music play speed
* Time Variables


**2.Load the sound files**


**3.Establish Quantities:**
* Canvas size
* Frame rate
* Angle degree
* Click event text settings
* Circle generation position and angle
* Create multiple particles
* Taiji diagram center


**4.Start the music playback function**


**5.Stop the music playback function**


**6.Features**
* Background color
* Click UI design: font size, color, spacing
* Particle generation and drawing
* Hour variable establishment:
> Music plays based on the current hour

> Number of circles generated based on the current hour
* Taiji diagram generation and drawing: the Taiji diagram rotates 6 degrees every minute according to the current minute
* Update circle generation and drawing
* Music parameter changes

**7.Circle Function Implementation:**
* Circle generation function：
> Number of circles generated based on the current hour

> Define circle distribution angles

> Ensure circles are generated even at 0 o'clock

* Circle animation program:
> Save the index of the circle

> Save the angle of the circle

> The falling speed and position of the circle will be mapped based on the current minute: speed range is 1 to 20.

> The horizontal movement speed of the circle is also based on the current minute, with a range of -5 to 5.

> The circle's "breathing effect" (size fluctuation) will also be adjusted based on the current second, with its diameter changing between 1 and 30.

> The starting horizontal position of the circle is random

> The starting vertical position is 0

> Circle falling update: the final position will be distributed around the periphery of the Taiji diagram (starting from the 12 o'clock direction (-90 degrees), each circle's position corresponds to an hour based on its index, and it eventually settles on the periphery of the Taiji diagram)

> Smooth transition for circle movement

> Circle breathing effect: size change per second according t

* Draw circles

**8.Particle Generation Function:**
* Initialize particle position
* Initialize random horizontal movement speed for particles
* Initialize random particle size range between 2-4
* Initialize random black, white, and gray color variation
* Update particle animation:
> Particles continuously update their position according to speed

> Ensure particles remain within the canvas

* Draw particles

**9.Draw Taiji Diagram**

**10.Music Parameter Settings:**
* Volume
* Pitch
* Music playback speed

**11.Define User Click Functions:**
* Play notes corresponding to the current hour
* Generate circles

**12.Volume-Minute Mapping:**
* A function retrieves the current minute (range 0 to 59), and this value is used to determine the volume
* Ensure it does not exceed the length of the volume mapping array
* Dynamically set audio volume


**13.Pitch-Hour Mapping**
* Set the pitch based on the current hour
* pitchMap:mapped 24 hours to a specific frequency, adjusting the playback speed according to changes in pitch, using 440Hz (A4 tone) as a reference standard

**14.Playback Speed-Second Mapping**
* Map the current second to the range of 0.5 to 1.5 to adjust the playback speed, ensuring dynamic speed change as the seconds pass
* Use smooth transition lerp() to make the speed change more gradual

**15.Function Setup for Playing Notes Based on the Current Hour**
* Stop the previous note before playing a new one
* Ensure the pitch does not exceed the pitch array range
* Use the oscillator:
> Generate a sine wave tone, with the pitch mapped from the pitchMap and the current hour.
> Note playback time is 0.8 seconds
> Make the oscillator volume gradually fade out rather than stopping abruptly

**16.Stop Note Function Setup:**
* Stop the currently playing note and clear the oscillator

