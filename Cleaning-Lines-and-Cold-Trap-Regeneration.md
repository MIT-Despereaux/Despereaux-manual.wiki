After every cooldown, the cold trap should be regenerated. Make sure to record K5 after the cold trap has been left at room temperature for 1 hour, so the level of contamination after each cooldown can be tracked.

If there was a problem with the cooldown indicating dirty mix, such as a suspected blockage of the lines, then the lines and the mix should also be cleaned. Depending on the level of contamination, repeatedly cleaning the lines then regenerating the cold trap may be necessary.

# Cleaning Lines (As necessary):

1. Ensure the cold trap dewar is filled with LN
2. Circulate mix in order to move anything that was frozen in the lines into the cold trap.
    * Start with all valves in the dilution lines closed and everything off. In particular, ensure that Vm18, V32, and VB (the valve between V5 and V6 with green knob) are closed. (It is ok to pump down the OVC during this procedure. That is, if desired, you can have the OVC roughing pump on, V30 and V31 open, and the OVC turbo on). 
    * Open Vm11
    * Open V26 and V12. Open V16 to equalize pressure with K4. Open V9 to equalize pressure across the compressor. Close V16. 
    * Open V5 and V6
      * If you're circulating through the full volume, open V7, V22, and V1. Ensure that the dilution turbo is off because it will be damaged by high pressures (>100 mBar).
      * If you're circulating only through the GHS (for instance, if the fridge is cold), open V17
    * Open V2 and turn on roughing pump NX20 (pump between V2 and V3).  Turn on the compressor. 
      * If you're getting too much flow through the cold trap (and the lines are in danger of freezing), you can turn off the compressor and open V27 in order to use just the roughing pump to circulate
    * Allow circulating as needed
      * If the mix was clean, circulate for at least 15 minutes
      * If the mix needs to be cleaned, circulate for at least 24 hours
    * Ensure that the path to the tank is open (V27, V5, V6, V22/V7/V1 or V17, V2, NX20, and V26). Close V12 and V9. Collect all mixture in the tank.
    * Close Vm11. Turn off roughing pump NX20 and close all valves.

# Cold Trap Regeneration (After every cooldown):

This instruction set starts from the point that all the gas is collected into the tank, that all the valves are closed and both the pump and compressor are turned off. If this is not the case, we can collect the gas in the tank by following instructions [here](https://github.com/MIT-Despereaux/Despereaux-manual/wiki/Restarting-or-Aborting-a-Failed-Cooldown).
1. Store extra mixture between V2 and V3. Note that the indicator showing the percentage of the mix in the tank will read 0% because it uses K6 to determine the amount of mix in the tank. Check the physical gauge on the tank if you need to know the tank pressure.
    * Ensure Vm11 and Vm18 are closed. For Vm11, looking at the valve, the icon means close clockwise, open counterclockwise!
    * Start roughing pump NX20.
    * Open V2, V13, and  V12
    * Wait for K6 = 0
    * Close the valves V12, V13, and V2
    * Stop the Pump
2. Regenerate the cold trap
    * Turn off all pumps and close all valves.
    * Place the cold trap at room temperature
    * Wait one hour, then record K5
    * Note that the OVC cannot be pumped out during the rest of this procedure, so you must turn off the OVC turbo and close V31. If V31 is left open and the OVC turbo is still spinning, this procedure could damage the OVC turbo.
    * Start roughing pump NX6 (OVC roughing pump)
    * Open V30, V32, V17, and V6
    * Heat the cold trap for at least 1 hour, or leave the cold trap at room temperature for at least 3 hours.
    * Return the cold trap in the LN
    * Close V6, V17, V32, and V30. Turn off the roughing pump NX6 

Note that VB also may be used to pump out the cold trap, because it directly connects the K5 region to the OVC roughing pump. If this method is used, BE VERY CAREFUL, because if VB is left open and the fridge is started, then the mix will be pumped out.

# Control panel with NX6 and NX20 indicated.

[[https://github.com/MIT-Despereaux/Despereaux-manual/blob/master/images/frigdge_example_control.jpg]]
