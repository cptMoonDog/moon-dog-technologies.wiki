# Manual

### [Launch](#Launch-control)
### [Mission Running](#Automated-Mission-Running)
### [Kernel](#kernel)

### Unique Features
It can at times be useful to maintain different names for the spacecraft, the craftfile and the launch.  For instance, the Apollo 12 mission launched atop a Saturn V and the primary spacecraft was named CSM Yankee Clipper.  As this relates to the game, the `0:/lv_boot.ks` and `0:/payload_boot.ks` bootfiles accept parameters through the nameTag of the KOS processor part.  So, you could for instance name your Apollo 12 craftfile in the VAB as SA-507, tell the launch vehicle to use the Saturn V launch routine and on launch have the vehicle name changed to Yankee Clipper. For details see below.

Launch Control
==============
Launch is controlled primarily by launch vehicle definition files in `0:/lv`.  Each file maintains the `launch_param` parameters for a particular launch vehicle.
See [Launch Parameters](Parameters) for more information.

### Usage

 1. Design a Launch Vehicle.
    - Make sure to include a KOS processor *on the upperstage*, with the bootfile `lv_boot.ks` and a probe core.
 2. Make a copy of `template.ks` in the `0:/lv` directory.
    - Name it using the following format: `[VEHICLE NAME].ks`
 3. Edit your new Launch Vehicle definition file.
    - Change any of the the default values to ones appropriate for your launch vehicle.
 4. In the VAB:
    - Set the bootfile for your launch vehicle to `lv_boot.ks`
    - Set the bootfile parameters in the nameTag of the KOS processor on your launch vehicle.

### Launch Vehicle boot parameters
 - `[VEHICLE NAME]                               ` Launch to: equatorial, 80km (default values).
 - `[VEHICLE NAME], [TARGET]                     ` Launch to: coplanar with target at 80km.
 - `[VEHICLE NAME], [INCLINATION], [RAAN]        ` Launch to: This plane, at 80km.
 - `[VEHICLE NAME], [INCLINATION], [RAAN], [SMA] ` Launch to: This plane, circularize at this SMA.

### Example
Given a craft with a KOS processor named: `Atlas, 6, 78`, and the bootfile `lv_boot.ks`, on launch this ship will run `0:/lv/Atlas.ks` and attempt to launch to an orbit coplanar with Minmus.

Automated Mission Running
====================
Automated missions are controlled by mission definition files stored in `0:/missions`.
You can put anything you want in a mission file.  When they are called, they are simply run as-is.  However...

## Mission Structure
Mission files *can* be used to create a list of [programs](#programs) to be run in order, to achieve a goal.  For instance, say you wanted to go to the Mun.  You can write up a mission to the Mun like this:

    //Load programs into memory
    runpath("0:/programs/std/lko-to-moon.ks").
    runpath("0:/programs/std/warp-to-soi.ks").
    runpath("0:/programs/std/powered-capture.ks").

    //Define the sequence in which to run them
    available_programs["lko-to-moon"]("Mun", "spark").
    available_programs["warp-to-soi"]("Mun").
    available_programs["powered-capture"]("Mun", "ant").

    //Start running the mission
    kernel_ctl["start"]().


### Usage

 1. Design your spacecraft.
    - Make sure to include a KOS processor and a probe core.
 2. In the VAB:
    - Set the bootfile for the KOS processor on the spacecraft to `payload_boot.ks`.
    - Set the nameTag of the KOS processor to `[name you want your ship to have]:[name of mission to run], [mission parameter 1], [mission parameter 2], ... [mission parameter n]`.
 3. Mount your payload to your launch vehicle.

Note: The payload KOS processor will wait until the launch vehicle delivers it to circular orbit and then run it's mission.

## Programs
Program files are intended to be concise routines for achieving a well defined objective, they can be found in `0:/programs`.  These script files contain several levels of scope.  They consist of:
 - A header
   - Ensures that the `available_programs` lexicon exists, and that the kernel is loaded.
 - An initializer delegate, itself containing the delegate(s) which will be added to the `MISSION_PLAN`, when the initializer is run.

Inside of the initializer, delegates containing the actual subroutines are added to the kernel's `MISSION_PLAN` list.  The advantage of this system, is that programs can be reused, and easily inserted into any mission with a minimum of effort.

#### Adding to the `MISSION_PLAN`
You can directly and explicitly add delegates to the `MISSION_PLAN` at anytime, like this:

    MISSION_PLAN:add({
       print "waiting...".
       wait until ship:orbit:body = body("Mun").
       print "finished waiting...".
       return OP_FINISHED.
    }).

However, this appends it to the end of the `MISSION_PLAN`.  Which is why it is generally wise to define the sequence in one place; the mission file.  
Return values control the behavior of the Kernel.  For more information, see [Kernel](#Kernel).

#### Program Example
Header:

    @lazyglobal off.
    
    local programName is "change-inc". //<------- put the name of the script here
    
    if not (defined available_programs) declare global available_programs is lexicon().
    if not (defined kernel_ctl) runpath("0:/lib/core/kernel.ks"). 
    
Initializer Delegate:

    set available_programs[programName] to {
       //One time initialization code.
      
    //======== Imports needed by the program =====
       if not (defined maneuver_ctl) runpath("0:/lib/maneuver_ctl.ks").
       if not (defined phys_lib) runpath("0:/lib/physics.ks").
       
    //======== Parameters used by the program ====
       declare parameter engineName.
       declare parameter newInc.
    
    //======== Local Variables =====
       local var is 1.

    //=============== Begin program sequence Definition ===============================
       // The actual instructions implementing the program are in delegates, Which the initializer adds to the MISSION_PLAN.
       // In this case, the first part of the program sequence
       // is given as an anonymous function, and the second part is a function implemented in the maneuver_ctl library. 
       // If you do not like anonymous functions, you could implement a named function elsewhere and add a reference
       // to it to the MISSION_PLAN instead, like so: MISSION_PLAN:add(named_function@).

     MISSION_PLAN:add({
          // Actual routine code goes here
     }).
     }.

#### Kernel
The "kernel" is a simple run-mode system or state-machine. Subroutines are placed in the `MISSION_PLAN` list, and the return value tells the system whether to advance, repeat, or go back.  It is also possible to have "background processes" execute in a quasi-concurrent fashion, with the `INTERRUPTS` list.

Subroutine return values:

 * `OP_CONTINUE` tells the kernel to run this function again.
 * `OP_FINISHED` tells the kernel to advance to the next function in the `MISSION_PLAN`.
 * `OP_PREVIOUS` tells the kernel to go back to the previous function in the `MISSION_PLAN`.
 * `OP_FAIL`     tells the kernel to panic and quit.
