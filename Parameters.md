Launch Parameters
=================
Launch parameters stored in the `launch_param` lexicon tell the launch control system how to behave.
You define them in Launch vehicle definition files, in `/lv`.

### `inclination`
Inclination is the angle of the orbital plane to the plane of the equator.
 - Scalar Value between 0 and 180

### `lan`
"Longitude of Ascending Node" also known as "Right-Ascension Ascending Node".  The angle between the Celestial Prime Meridian and the "Ascending Node" (point where the orbit crosses the equator from south to north). 
 - Scalar Value between 0 and 360

### `launchTime`
When to launch. One of the following:
 - `now` launch immediately following the [countdown](#countdown)
 - `window` launch at the window necessary for the [LAN](#lan)
 - Scalar Value: The time to launch in absolute time

### `azimuthHemisphere`
Any inclination greater than the current latitude can be achieved twice a day.  
 If `north` is specified, rocket will be launched at the Ascending Node.
 Launch azimuth will be on a northerly heading.

 If `south` is specified, rocket will be launched at the Descending Node.
 Launch azimuth will be on a southerly heading.

 If `all` or `any` is specified, rocket will be launched at the nearest Node.
 Launch azimuth will be which ever is necessary.

### `timeOfFlight`
A Fudge factor  
    Why this is needed: This script is capable of launching into inclined orbits, 
    however the inclination is not achieved instantly upon launch, which means 
    the Longitude of the Ascending node will be off slightly (in the direction of rotation).
    To compensate this factor will activate the launch sequence this number of seconds prior to the 
    calculated launch time. It is called Time of Flight, because the launch window lead time 
    should be the same as the amount of time it takes to achieve the proper inclination, which 
    will also be about the same as the amount of time needed to achieve orbital velocity.  
    For the record, this will vary with the inclination.
    - Scalar Value: seconds

# Ascent Guidance Parameters 
   Any ascent to orbit will require addressing the following considerations:
   - Roll to azimuth
     - Handled by the steering program. 
   - Pitchover
     - Any Gravity-turn will require an initial kick (pitchover) maneuver to start the rocket turning.
   - Steering program
     - A method to steer the rocket during the ascent
   - Throttle program
     - A method to manage the throttle during the ascent
   - Information about the upperstage for the final circularization maneuver
   
## `steeringProgram`
Steering functions are stored in `0:/config/launch/steering-programs.ks`.
   - `atmospheric` is used for gravity-turn/zero-lift-maneuver ascents from Kerbin
   - `munar` is a work in progress, it should allow an efficient gravity turn ascent from an airless body.  Use at your own risk.
Feel free to write a custom one.

### Parameters expected by the `atmospheric` steering program
### `pOverDeg`
   Pitchover magnitude in degrees
   - Scalar value between 0 and 90
### `pOverV0`
   Vertical speed at which to start pitchover                        
   - Scalar Value
### `pOverVf`
   Vertical speed at which to handoff steering to the `steeringProgram`.
   - Scalar Value


## Throttle program
The throttle program is constructed on the fly with reference to parameters `throttleProgramType`, `throttleProfile` and depending on `throttleProgramType` either `throttleReferenceVar` or `throttleFunction`.

### `throttleProgramType`
Tells the system how to construct the throttle program.  
    1. `setpoint` maintains a set value for the `launch_param["throttleReferenceVar"]` using a PID.
          In this case, `launch_param["throttleProfile"]` is a list of three items:
             [apo at which this function should take control], [apo of final orbit], and [setpoint for PID]

    2. `function` returns the value of a custom function defined in: `config/launch/throttle_functions.ks`
          In this case, `launch_param["throttleProfile"]` is a list of two or three items:
             [apo at which this function should take control], [apo of final orbit], and [function parameter (optional)]

    3. `table` sets the throttle from a table of values versus `throttleReferenceVar` and uses a spline function to smooth the output.
          In this case, `launch_param["throttleProfile"]` is a list (yes, list), of [ReferenceVar], [throttle] pairs.
          Note 1: The throttle setting in a row of the table is the value for the throttle up to, NOT following the reference value.  
          Note 2: This is the best method if you want the "perfect" ascent. It can be fully customized for your lift vehicle, no other method can fully account for the peculiarities of a specific rocket. Of course, the downsides include increased development time and effort. 

   Note: For comparison, MechJeb defines a curve versus altitude and forces the rocket to follow it.
         The Gravity Turn mod uses a "Zero-Lift" maneuver (Always pointing prograde), and adjusts the throttle to maintain a constant eta:apoapsis.
         Any ascent using the `atmospheric` steering program will be a "Zero-Lift" maneuver (AKA Gravity Turn).
   
### `throttleReferenceVar`
Currently accepts the following:
For `throttleProgramType`: `setpoint`
   - `etaAPO` uses eta:apoapsis as the process variable
For `throttleProgramType`: `table`
   - `APO` uses ship:apoapsis
   - `MET` uses `MISSIONTIME`

### `throttleProfile`
A list of values defining the particulars for the method chosen
For `throttleProgramType`: `setpoint` three items:
   - apo at which this function should take control (full throttle prior)
   - apo of final orbit
   - setpoint for PID
For `throttleProgramType`: `function` three items:
   - apo at which this function should take control (full throttle prior)
   - apo of final orbit
   - an optional parameter for the function
For `throttleProgramType`: `table` a series of n `throttleReferenceVar`, throttle value pairs

## Examples:

### A good default
This is a decent general ascent

      launch_param:add("throttleProgramType", "setpoint"). 
      launch_param:add("throttleReferenceVar", "etaAPO"). 
      launch_param:add("throttleProfile", list( 
                                            1000, //Apo to Activate function, max prior
                                            launchToAlt, //Apo to Deactivate function 
                                            50)).  //Setpoint

### Constant TWR
For some reason, constant TWR ascents are popular recently.  It's not a great idea (<-- My opinion, your mileage may vary.), but here ya go!
You can make your own functions too! See configs/launch/throttle-functions.ks

      launch_param:add("throttleProgramType", "function").
      launch_param:add("throttleFunction", "constantTWR").
      launch_param:add("throttleProfile", list( 
                                                2000, //Apo to Activate function, max prior
                                                launchToAlt //Apo to Deactivate function 
                                                , 1.5 //Functions can take an optional parameter, in this case the TWR to maintain is 1.5
                                                )).

### Table: MET(seconds) vs Throttle
Table based methods are the way to go, if you want exactly the right ascent for your specific rocket.
It can't be wrong if NASA uses it, right?
This table is using Mission Elapsed Time, like the Saturn V used.

      launch_param:add("throttleProgramType", "table").
      launch_param:add("throttleReferenceVar", "MET"). 
      launch_param:add("throttleProfile", list( 
                                                30, 1,
                                                60, 0.5,
                                                120, 0.5,
                                                200, 0.25,
                                                250, 0.1
                                                )).

### `upperstage`
    This tells the system which upper stage is installed.
    This information is used primarily by the circularization burn.
    Please see `0:/config/engine-stats.ks` for defined engine names.
    - String: Name of engine/cluster defined in `0:/config/engine-stats.ks`

   //The system will display a countdown of this length before any launch.
   launch_param:add("countDownLength",      20).

   //Indicates use of a stage-and-a-half design, and altitude to force staging.
   launch_param:add("stageandahalf", 34000).

   // These assume certain parts have been added to action groups
   // Activate AG1 at 60km (Jettison fairing)
   launch_param:add("AG1", 60000).
   // Activate AG2 at 65km (Activate solar panels and antennas)
   launch_param:add("AG2", 65000).
   // Force MECO Shutdown main engine and use upperstage/OMS to complete orbital insertion; after leaving atmosphere.
   launch_param:add("AG10", ship:orbit:body:atm:height).
Key|Values
---|-----
inclination|Scalar Value
lan|Longitude of Ascending Node/RAAN
launchTime|`now` or `window`
azimuthHemisphere|`north`, `south` or `any` determines the launch trajectory
timeOfFlight|Scalar fudge factor