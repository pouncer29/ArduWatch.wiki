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
void Clock::placeHands(uint8_t hrIdx,uint8_t minIdx,uint8_t secIdx,Adafruit_NeoPixel* ring){

	//Grab our modified minute colour.
	face->modMinColour(gears->getCurTime(),ring); 

	//Assign colours accordingly
	//Base case: No Overlap regular
	ring->setPixelColor(hrIdx,face->hrColour);
	ring->setPixelColor(minIdx,face->minColour);
	ring->setPixelColor(secIdx,face->secColour);

	// Otherwise: If Hands Cross, Their indicies will be the same so I average their set colours.
	//This particularly nasty block is only so nasty because I take the average of an average. will work on shortening
	if (secIdx == minIdx && minIdx == hrIdx)
		ring->setPixelColor(minIdx,face->getAverageCross((face->getAverageCross(face->secColour,face->minColour)),face->hrColour));
	else if(secIdx == minIdx)
		ring->setPixelColor(minIdx,face->getAverageCross(face->secColour,face->minColour));
	else if(secIdx == hrIdx)
		ring->setPixelColor(hrIdx,face->getAverageCross(face->secColour,face->hrColour));
	else if(hrIdx == minIdx)
		ring->setPixelColor(hrIdx, face->getAverageCross(face->hrColour,face->minColour));
	
	//Remove Tail
	removeTail(hrIdx-1,hrIdx,minIdx,secIdx,ring);
	removeTail(minIdx-1,hrIdx,minIdx,secIdx,ring);
	removeTail(secIdx-1,hrIdx,minIdx,secIdx,ring);
	
	ring->show();	
	return;
}
```


