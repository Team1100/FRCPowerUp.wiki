The state machine approach I am proposing uses locations as the primary states. Other state information includes the "sided-ness" of the switches and the scale, the side of the field we are operating on (the code will operate symmetrically on the other side of the field), and whether or not we are carrying a Power Cube.

Variables and states:
* initPosition - will be an enum for left, right or middle
* side = initialPosition
* switchSide - enum for left or right for our switch
* scaleSide - enum for left or right for the scale
* position = startPosition // where are we now?

Pseudo-code:
switch(position) {
case startPosition:
    if initPosition == middle
        heading = (switchSide == left) ? +angle to position #1 : -angle to position #1
        drive distance to position #1
        position = position1
        side = switchSide
    else
        if side == switchSide || side == scaleSide
            heading = (side == left) ? +angle to position #2 : -angle to position #2
            drive distance to position #2
            position = position2
        else
            heading = (side == left) ? +angle to position #3 : -angle to position #3
            drive distance to position #3
            position = position3
        end
    end
    break
case position1:
    if hasPowerCube
        heading = +/- angle to switch 
        unload to switch
        MORE TO COME