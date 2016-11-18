SailboatBox2d wiki

 To run this code, compile the testbed fmx for mobile app

I made a few changes to box2d-firemonkey source,
so use the box2d version in this branch.

Choose the first test (aa-Sailboat)

    Keys
    JK adjust jib sheet
    UI adjust main sail sheet
    NM adjust main outhaul
    FG adjust rudder. Steer the boat. 
       If autopilot is engaged, inc/dec target course
    Q release boat anchor. Boat starts sailing
    . Follow boat with camera
    , toggle autopilot
    / show/hide joints
    V show vectors (sail/keel/rudder forces/wind speed/boat speed). 

Sails are build with edges connected by revolute joints,
using BuildRope().

Boat has 2 sails (main and jib), hull, mast, boom,
rudder, jib traveller. Sails are jointed to boat parts
by ropeJoints and distanceJoints.

In order for the sails to inflate realisticaly, a new
wind controller was made, incorporating lift generated
by sail segments (Default box2d wind controller generates only drag).
Without lift, a sailboat cannot sail upwind.

I'm using delphi 10.1 Berlin. Code compiles for VCL 
with minimal changes. Code uses operator overload
for vector math (older versions of the compiler may
not work because of that)


