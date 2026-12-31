---
title: "WB40"
github: "ur here already"
description: "A wired Backlit 40% keyboard"
created upon: "2026-12-28"
---

# December 28: Starting schematics for the keyboard  
In this session of early locking in, i begannnnn: THE SCHEMATICSSS. and gosh i hate datasheets. I decided to use the NRF52840 for its wirelessness, so i can make the keyboard wireless. i had to read the datasheet on it and it wasnt very fun and i understood like 5% of it. but im supposed to be learning so like yea. I finished the keyboard matrix and the battery charging/data transfer from usbc stuff and next to do is simply the leds and make my wiring alot better and like add somemore decoupling caps bc the datasheet said so.  
![schematic](images/12-28-2026.png)  
**time spent: ~40 mins**   

# December 29: Finishing schematics + nearly finishing pcb layout   
Turns outttt, i cant make my keyboard wireless bc i need to use the raspberry pi pico as the mcu rather than the nrf something-something that i had. So i had to implement the rasperry pi pico into the schematic, remove all of the lipo charging logic and stuff because the pi pico doesnt have ble and lipo charging capabilities. I then added the leds to finish off the schematics. I then assigned the components which took a while bc i needed to find the right components but eventually i figured it out. then the thing that took the longest. ALIGNING ALL THE KEY SWITCHES OMG THEY NEVER WANTED TO SNAP TO THE GRID THE WAY I WANTED THEM TOOO!! but after a while doing that ~1 hr i think, i had the keyboard layed out with all the switches, diodes, leds and corresponding resistors. Then. The wiring. i had to somehow wire all the rows together, the collumns together, get them to the correct pins on the raspberry pi pico, while also wiring the extra leds. yea really fun. but im nearly done with that and will likely finish that by tommorow, and then on to either parts research or firmware.
![pcbbb](images/12-29-2026-1.png)  
![schematics](images/12-29-2026-2.png)  
**time spent: ~2:35 **

# December 30: Finishing up the pcb layout + BOM + starting case/plate  
After a lot of struggling to make my wiring as clean as i could, i managed to connect all the leds to their resistors, to power and gnd. without using like 50 vias per led to get around the keyboard matrix's traces. i then exported the gerbers and drill files and started upon the bom. Idk why, but it took really long to find decent component, at a decent price without an extra like 500$ of shipping which is kinda stupid. anyways, i sourced the resistors and diodes from digikey, with some of the prices being kinda funny like how i only need 22 470Ω resistors, but 25 of them is cheaper that 22 of them which incentivises me to buy more ig, but its also nice to have some extra incase i lose or break some as it would be my first time soldering smd components.
