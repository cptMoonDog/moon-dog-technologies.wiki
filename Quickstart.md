KOS Mission Running System
===========================
A comprehensive system for rapid development and deployment of automated space missions in Kerbal Space Program, using Kerbal Operating System (KOS).
Primarily focused on reducing non-reusable code, while maintaining significant flexibility.

Features
========
 - Rapid launch script development
   - Customize launch profile for each Launch Vehicle
   - Fast and easy Gravity Turns 
   - Linear tangent steering capable
   - Easily target different orbital planes with the same script.
 - Modular, pluggable mission scripting
 - Yet, easily customize firmware for any craft!
 - Interactive mode, for those who would rather make the mission plan up as they go along.

Videos of it in action
======================

[Launch and deployment of Relays at both moons](https://youtu.be/_q7M74phcO4)

[Example Mission to Minmus Orbit](https://youtu.be/8BtfHxGP5ns)

[Gravity Turn Versus Linear Tangent Steering](https://youtu.be/coE-mWIxKf0)

[Automated Satellite Constellation Deployment](https://youtu.be/qGqwPPf2U3M)
[Constellation designer](https://docs.google.com/spreadsheets/d/1LfuaOlbYhqdkZ5u4zmiUqkcERuGFl3m6GwSdb_gjIsI/edit?usp=sharing)

Quickstart
==========

Set your kOS core boot file to `ish.ks` to start in interactive mode.  Once at the prompt, type `setup-launch` or `display commands` to get an idea how it works.

What follows describes fully automatic mode.

Launch Vehicles
--------
 1. Make a Launch Vehicle, make sure to include a KOS processor on the upper stage.
 2. Make a copy of `template.ks` in the `lv` directory. 
 3. Edit your new Launch Vehicle definition file, and change any of the the default values to ones appropriate for your launch vehicle.
 4. In the VAB:
    - Set the bootfile for the processor on your launch vehicle to `lv.ks`
    - You can pass arguments to the script one of two ways:
       - Using the nameTag of the KOS processor on your launch vehicle.
       - Or in the “0:/launch.conf/current.launch” file under the “//launch” line. This option exists for two reasons, argument strings are often longer than the text box, and it allows the single core to accept responsibility for the “payload.ks” routine, if desired.  See Payloads and Missions for more information.
    - Wherever you set it, the argument string should be one of the following:
      - `[LAUNCH SCRIPT]                               ` Launch to: equatorial, 80km (default values).
      - `[LAUNCH SCRIPT], [TARGET]                     ` Launch to: coplanar with target at 80km.
      - `[LAUNCH SCRIPT], [INCLINATION], [LAN/RAAN]        ` Launch to: This plane, at 80km.
      - `[LAUNCH SCRIPT], [INCLINATION], [LAN/RAAN], [ALTITUDE] ` Launch to: This plane, circularize at this Altitude.
      - `[LAUNCH SCRIPT], [INCLINATION], [LAN/RAAN], to:[APOAPSIS(km)] ` Launch to: This plane, but do not circularize; Tranfer Orbit altitude in km.


Example: Given a craft with a KOS processor named: `Atlas, 6, 78`, and the bootfile `lv.ks`, on launch this ship will run `0:/lv/Atlas.ks` and attempt to launch to an orbit with inclination 6 degrees and Longitude of Ascending node 78 degrees which just happens to be coplanar with Minmus.

Payloads and Missions
--------------------
 1. Make your spacecraft, and make sure to include a KOS processor and a probe core.
 2. In the VAB:
    - Set the bootfile for the KOS processor on the spacecraft to `payload.ks`.
       - Note: If the upper stage would be a good choice for the duties of the payload, you have two options:
          - Add a second core to the upper stage and give it the “payload.ks” boot file.
          - Or, if you only want to use the one core, under the “//payload” line in the “0:/launch.conf/current.launch” file provide the payload arguments.  This will cause the “lv.ks” boot file to directly run the payload boot file rather than send a message to the core that has that boot file.
    - Set the nameTag of the KOS processor to `[name you want your ship to have]:[name of mission to run], [mission parameter 1], [mission parameter 2], ... [mission parameter n]`.
 3. Mount your payload to your launch vehicle. The payload will wait until the launch vehicle delivers it to circular orbit and then run it's mission.

Mission Structure
=================
Think of `0:/missions` them as your space craft's firmware.  That is, the `payload.ks` boot file will compile the mission file to the core
and assign it as the bootfile before liftoff.  Once the handoff from the booster computer to the payload computer
core is complete, the `payload.ks` boot file will reboot the system, leaving the `mission` in command.

The advantages of this, is that you need not clutter up the `boot` folder with custom boot files for each mission.

The `boot/payload.ks` file will always run the `missions` file once during `STATUS:PRELAUNCH`.  For best effect, `missions` should have a very specific structure:


    if ship:status = "PRELAUNCH" {
       // Prepare the core for flight and stow mission requirements
       global mission_abort is {
         // Abort programs here
       }.
    
    } else if ship:status = ... {
      // Mission firmware for situation 1 here
    } else {
      // Mission firmware for default situation here
    }

The mission_abort delegate is only called by `payload.ks` in the event that `payload.ks` receives an Abort signal.  This abort method will likely be changed in the future.

Standalone Operation
====================
There is an interactive mode.  
To launch the system set your core bootfile to `ish.ks` or invoke one of the the following commands in the kOS window:

    runpath("0:/lib/core/kernel.ks", true).

Or just:

    runpath("0:/ish.ks").

Commands are still in the process of being implemented, but it is working fairly well.
For instance, to travel from the launch pad to orbit of the Mun with a launch vehicle named `Atlas` and a `terrier` upper stage engine, type the following:

    setup-launch<ENTER>
    <ENTER>
    <ENTER>
    <ENTER>
    Atlas<ENTER>
    add-program lko-to-moon terrier Mun<ENTER>
    add-program powered-capture terrier Mun<ENTER>
    start

This gives the default values to the launch system, and then adds two programs.  The program should terminate when the spacecraft is in a 200km orbit of the Mun.
    
`setup-launch` will ask you for launch parameters and will add the launch routines to the MISSION_PLAN.
Any `add-program` commands will append their routines for that particular program to the end of the MISSION_PLAN, so you can keep adding items to the running plan, if you want, even in flight.

The kernel will not begin running the MISSION_PLAN until you call `start`, but the command processor will remain interactive even while running.  Try running `display altitude` during ascent, for instance.

Libraries
---------
The libraries are Scope-Lexicon-Delegate libraries inspired by [gisikw's KNU system.](https://www.youtube.com/watch?v=cqtMpk2GaIY&list=PLb6UbFXBdbCrvdXVgY_3jp5swtvW24fYv&index=44)


Disclaimer
==========
While I have used these routines successfully in my own missions, some may still be in an alpha state.  Use at your own risk.


Updates
=======
08JUN2023
After sometime away have restarted development.  The advent of KSP2 may make all this effort pointless eventually, but I have learned a lot, and kOS is actually a very good language, believe it or not.

This latest update (4 Oct 2021), has involved some fairly major refactoring.  Everything should function generally the same as it has, but paths may have changed, so watch for that.

(11 Oct 2021) Made a policy where programs only accept one string parameter.  This requires some minimal string processing in program definitions, but increases runtime safety; allowing the system to fail safely in the case of spurious user input.

(20 May 2022) The Spaceman Spiff update includes internal changes, and improvements to the usability of the `ish` system.

(22 May 2022) We are depreciating the lv_unicore.ks boot script as redundant.  Just add a second core to the upper stage running payload.ks.

Note: I understand and apologize for the inconsistent naming styles, etc you will find.  I have been more concerned with functionality. Maybe someday I will get around to beautification.