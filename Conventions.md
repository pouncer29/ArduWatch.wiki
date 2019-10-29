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
/* placeNeedle()
	precond: speed is set
	postcond: speed is displayed
  
	paramaters: speedIdx - the index at which our current speed is mapped to.
 						 - speed in kilometers per hour
  
	Synopsis: Takes a speed in and puts it through a series of if statements to determine
			  which speed quadrants need to be illuminated.
			  Note- with each progressive region, the overlap is overwritten by the higher speed's colour.
  
	return: nothing
  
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


