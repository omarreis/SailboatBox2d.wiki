# SailboatBox2d wiki

This code implements a 2D sailboat model, top down view only.
To run it, compile **TestBed_FM_Mobile**,
(a fork of [FMXExpress/box2d-firemonkey](https://github.com/FMXExpress/box2d-firemonkey))

![sailboat on iphone](http://www.tecepe.com.br/nav/images/sailboat1.png)

**box2d-Firemonkey**

I made a few changes to **box2d-firemonkey** source,
so use the box2d version in this branch.

    increased the max polygon size from 8 to 10
    enabled op overload in Physics2D.inc 
    fixed a bug with 64b compilers
    added a on-screen keyboard for iOS devices
    added m_debugDrawer.DrawSmallText() to draw texts in world positions

Once you run the app, choose the first test (**aa_Sailboat**).

    Keys    
    AWSD change true wind direction and speed 
    + - Zoom 
    . Follow boat with camera
    JK trim jib sheet
    UI trim main sail sheet
    NM trim main outhaul
    FG adjust rudder. Steer the boat. If autopilot is on, inc/dec target course
    Q release boat anchor. Boat starts sailing...
    , toggle autopilot
    / show/hide joints
    V show/hide vectors (sail/keel/rudder forces/wind speed/boat speed). 

Sailboat code is inside /TestBed/Sailboat/ in files:

    USailboatTest.pas 	  - Test class
    omSailboat.pas 	  - TSailboat class
    omSailboatHelper.pas  - related classes and procedures 	 
    uLiftDragCalculator.pas - angle-of-attack --> Lift-Drag calculator 

**boat physics**

This boat has 2 sails (main and jib), hull, mast, boom,
rudder, jib traveller. Sails are jointed to boat parts
by ropeJoints and distanceJoints.

Since this is a top-down boat view, 
box2d gravity was set to zero.

Sails are build with edge shapes connected by revolute joints,
using box2d BuildRope() method. The other end of the
sail was linked to the boat by a rope joint (aka sheet) 
like on a real boat.

In order for the sails to inflate realistically, a new
wind controller was made, incorporating lift generated
by sail segments (Default box2d wind controller generates only drag).
Without lift, a sailboat cannot sail upwind.
Keel and rudder also generate lift and drag.

Shapes placed on fluid flow are subject to forces,
according to their form. Most of the time the force 
is in the direction of the flow ( drag ). 
But slender shapes, like plates or foils, 
positioned with small angles to the flow,
have little drag and a large force perpendicular 
to the flow, known as lift.

Lift grows fast with the angle of attack, but at
some point the flow pattern behind the foil collapses
and lift reduces dramatically. This is the stall angle.
Drag, on the other hand, grows more or less constantly with angle.

Each sail segment in this version has an edge shape 
and generates lift/drag force combination, as flat plates, 
free standing on steady flow of air.
A crude model for a sail, I guess. 

**Cheats**

Physical constants that appear here and there are
mostly guesses, adjusted to get boat like behavior. 
This first version  is not rigorous 
in terms of actual boat physics.

There are some cheats to prevent unrealistic behaviors.
Those should be removed in the future.

Keel and rudder are also considered flat plates
with lift/drag, but this time on the water.
Since water is much denser than air, small
angles of attack in the keel and rudder
generate large forces. So angles of attack
on those foils are generally small.

Boat hull generates a combination of form drag 
and superficial drag, proportional 
to speed squared, boat cross section and fluid density.

Boat course is controlled by actually 
changing the rudder angle. When you get bored,
you may turn on the autopilot. It will try
to keep the current course.

Auto pilot algorithm needs improvement,
as the boat course oscillates constantly.
Funny this is a problem also found in real boats.
The boat can also do scary Chinese jibes and
sails are destroyed by strong winds.

You can set the app Camera to follow the boat (press . )
In order to indicate movement in relation to the sea,
random wave particles are added. Boat also produces wake particles. 

Pressing V key activates the vectors view, with real time stats.

>>>>  [Youtube video](https://youtu.be/50Omdka_yx8)

I used Delphi 10.1 Berlin. Code compiles for VCL with minimal changes. 
Code uses operator overload for vector math (older versions of the compiler may
not work because of that)


