# General Information

## Restarting a Failed Cooldown

Once automation is stopped, it can be restarted by clicking on the Cryoconcepts logo in the top left of the software. This will require the user to enter the fridge software password, then it will bring up a menu with advanced options. Select restart, select the current step where the automation was stopped, and click OK to restart the cooldown.

## Cleaning Lines and Cold Trap Regeneration

After every cooldown, the cold trap should be regenerated. Make sure to record K5 after the cold trap has been left at room temperature for 1 hour, so the level of contamination after each cooldown can be tracked.

If there was a problem with the cooldown indicating dirty mix, such as a suspected blockage of the lines, then the lines and the mix should also be cleaned. Depending on the level of contamination, repeatedly cleaning the lines then regenerating the cold trap may be necessary.

### Cleaning Lines (As necessary):

1. Ensure the cold trap dewar is filled with LN
2. Circulate mix in order to move anything that was frozen in the lines into the cold trap.
    * Ensure that Vm18, V32, and VB (valve between V5 and V6 with green knob) are closed
    * Open Vm11
    * Open V26 and V12. Open V16 to equalize pressure with K4. Open V9 to equalize pressure across compressor. Close V16. 
    * Open V5 and V6
      * If you're circulating through the full volume, open V7, V22, and V1. Ensure that the dilution turbo is off, because it will be damaged by high pressures (>100 mBar).
      * If you're circulating only through the GHS (for instance, if the fridge is cold), open V17
    * Open V2 and turn on roughing pump NX20 (pump between V2 and V3).  Turn on compressor. 
      * If you're getting too much flow through the cold trap (and the lines are in danger of freezing), you can turn off the compressor and open V27 in order to use just the roughing pump to circulate
    * Allow to circulate as needed
      * If the mix was clean, circulate for at least 15 minutes
      * If the mix needs to be cleaned, circulate for at least 24 hours
    * Open V26. Close V12 and V9. Collect all mixture in the tank.
    * Close Vm11. Turn off roughing pump NX20 and close all valves.

### Cold Trap Regeneration (After every cooldown):

1. Store extra mixture between V2 and V3. Note that the indicator showing the percentage of mix in the tank will read 0%, because it uses K6 to determine the amount of mix in the tank. Check the physical gauge on the tank if you need to know the tank pressure.
    * Ensure Vm11 and Vm18 are closed.
    * Start roughing pump NX20.
    * Open V2, V13, and  V12
    * Wait for K6 = 0
    * Close the valves V12, V13, and V2
    * Stop the Pump
2. Regenerate the cold trap
    * Turn off all pumps and close all valves
    * Place the cold trap at room temperature
    * Wait one hour, then record K5
    * Start roughing pump NX6 (OVC roughing pump)
    * Open V30, V32, V17, and V6
    * Heat the cold trap for at least 1 hour, or leave the cold trap at room temperature for at least 3 hours.
    * Close V6, V17, V32, and V30. Turn off the roughing pump NX6 

Note that VB also may be used to pump out the cold trap, because it directly connects the K5 region to the OVC roughing pump. If this method is used, BE VERY CAREFUL, because if VB is left open and the fridge is started, then mix will be pumped out.


