Launch Control
==============
Launch is controlled primarily by launch vehicle definition files in `0:/lv`.  Each file maintains the `launch_param` parameters for a particular launch vehicle.
See [Launch Parameters](Parameters) for more information.

Automated Mission Running
====================
### Writing Additions to the `MISSION_PLAN`
You can also add your own routines to the mission sequence in the following way:

    MISSION_PLAN:add({
       print "waiting...".
       wait until ship:orbit:body = body("Mun").
       print "finished waiting...".
       return OP_FINISHED.
    }).

#### Return values tell the kernel how to behave.

 * `OP_CONTINUE` tells the kernel to run this function again.
 * `OP_FINISHED` tells the kernel to advance to the next function in the `MISSION_PLAN`.
 * `OP_PREVIOUS` tells the kernel to go back to the previous function in the `MISSION_PLAN`.
 * `OP_FAIL`     tells the kernel to panic and quit.

Programs
--------