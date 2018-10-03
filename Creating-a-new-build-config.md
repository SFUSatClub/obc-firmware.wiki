Build configurations 


1. Create `platform` and `build` directories
2. Make a new HALCoGEN project, place it in the new `platform` directory. Uncheck `Create directory for project` to do this. 

    Simply copy the existing `halcogen.dil` and `halogen.hcg` files as a starting point if your new build config is for a chip with an existing build config (such as for a new board revision). 

3. In CCS choose build configurations > Manage

    Create a new build config, probably based off an existing configuration that's reasonably close to the new one. Click OK and switch to it. 

4. Now it's time to set up the build configuration in the project properties. 

    - Select the right chip and a default debug connection in the CCS General section
    - Adjust *CCS Build/ARM Compiler/Include Options* settings to include the appropriate platform directory for the build config
    - In *CCS Build/ARM Compiler/Predefined Symbols*, remove the old symbol from the build config you based the new one on. Add a new one that's appropriately named: `PLATFORM_BOARD_VERSION`. This will be used in hwdefs.h and such. 

5. If you have a HALCoGEN file that's reasonably close to what the new board needs, go ahead and make the manual edits and regenerate code. If you're bringing up a new chip, here's the procedure for a clean sheet HALCoGEN file:
    - Screenshot any useful sections from an old HALCoGEN file
    - You will want to concentrate on the following sections, they have lots of details:
        - Driver enable
        - Interrupts (note vPortSWI attached to SVC, which is required by FreeRTOS)
        - VIM General and channels (there are some handlers to fill in, and enable appropriate interrupts)
        - Data formats and transfer groups for SPI and MIBSPI peripherals
        - Pulls/output enables on GIOs (and peripheral pins in GIO mode)

6. Copy all of the RTOS files from a working config into the `source` directory of your new platform. Do the same for the includes. 

7. TODO: linker command file

7. Attempt to build. You may need to exclude some directories from the build (right click, "Exclude from build"). 