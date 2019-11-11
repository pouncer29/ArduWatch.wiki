# Conventions

## Constructors
#### Items
* parameters
     - Parameters requireed for construction
* synopsis
     - A brief description of the method

```CPP
/* Clock()
  	Paramaters: None
  	Synopsis: The Controller for the clock feature parses data in Gears, Displays in Face
 */
Clock::Clock(){
	face = new Clock_Face();
	gears = new Clock_Gears();
}
```

## Method Headers
* Parameters
     - Parameters required for execution - Description
* precond
     - Preconditions/environment that method must be run under
* postcond
     - The result expected after method has executed
* synopsis
     - a brief description of the method and its purpose
* return 
     - the value being returned

```CPP
/** placeHands()
   @precond:  None
   @postcond: Color values are assigned to their designated indicies (times)
  
   @param: hrIdx - representing the position of the hour hand on our ring.
   @param: minIdx - representing the position of the minute hand on our ring.
   @param: secIdx - representing the position of the second hand on our ring.
   @param  ring - the NeoPixel ring to display the time on.
  
   @Synopsis: Grabs the current time from gears and uses it to modify the minute colour. then
   		     assigns the appropriate colour of hand to each 'hand' or 'index' in the ring.
  	         in the case that the hands overlap we call getAverageCross() with the two (or sometimes
  	         three) colour values of the hands that intersect there.

 */
  
 */
void Speedometer::setDial(uint8_t speedIdx,Adafruit_NeoPixel* ring){	
	
	//Regular offset Assignment
	if(speedIdx >= 6 && speedIdx < 9){
		setRegionA(speedIdx,ring);
	}
	else if(speedIdx >= 9 && speedIdx < 12){
		setRegionA(8,ring);
		setRegionB(speedIdx,ring);
	}
	else if(speedIdx >= 0 && speedIdx < 4){
		setRegionA(8,ring);
		setRegionB(12,ring); // ensuring complete zone coverage by giving upper range bound
		setRegionC(speedIdx,ring); 
	}	
	return;
}
```


