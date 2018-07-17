# CCP OBC Requirements

This document outlines the design and implementation requirements of the OBC for ORCA2Sat. 

Each requirement has an ID for tracking. Requirements are referred to as DRs, meaning "design requirements." Requirements can reference other requirements for clarity, but should stand on their own. Requirements should follow the [EARS syntax](https://aaltodoc.aalto.fi/bitstream/handle/123456789/12861/D5_uusitalo_eero_2012.pdf?sequence=1&isAllowed=y), which basically just means that they are concise, clear, and encapsulate only the required information to determine their scope. 

To add an unknown item, please tag it as `todo:` and wrap with [ ].

Conditions or signals can be defined as all caps such as `OFF_STATE` and can be used in requirements. They must have a DR that defines them. 

-----

### Hardware
#### OBC.HW.MEM.1
The OBC will have enough nonvolatile storage to save 7 days of telemetry logs and flags with 40 % magin.

#### OBC.HW.RTC.1
The OBC will have a realtime clock with minimum 1 second resolution. 

#### OBC.HW.RTC.2
The RTC will start counting at 0 upon the first system power-on. 

#### OBC.HW.RTC.3
The RTC shall be provided with a backup power source good for at least 7 days of backup power at the beginning of the mission. 

#### OBC.HW.RTC.4
A check every [todo: interval] will ensure that the RTC time is incrementing. If RTC is not incrementing, STATE_SAFE will be invoked.


#### OBC.HW.RTC.5
The RTC shall communicate with the OBC over an SPI interface. 

#### OBC.HW.RTC.6
The RTC shall have a customizable alarm with an ALERT pin that will go HIGH when the alarm triggers. The OBC will configure the alarm to generate the ALERT signal at some point (defined in seconds) in the future. The OBC can also cancel an alarm. 

#### OBC.HW.FF.1
The OBC shall conform to the UVIC backplane standard and will be a single blade. 

-----

### State Handling

#### OBC.STATE.1

This is the STATE_SAFE condition.
The following conditions will trigger entry into SAFE mode:
- RTC time not incrementing
- 


-----

### Low Power

#### OBC.LP.1
The OBC shall have a LOW_POWER state that suspends all substantial activity [todo: define this better] and places the MCU in a low power state with wakeup conditions that are consistent with OBC.LP.2.

Note: this will probably use tickless idle

#### OBC.LP.2
The LOW_POWER state can be exited on the following conditions:
- RTC ALERT 
- Message received over the radio 

#### OBC.LP.3
The OBC shall utilize the FreeRTOS idle task hook to place itself in a lower power mode as frequently as possible. 

------

### General Software
#### OBC.SW.RTOS.1
The OBC shall run FreeRTOS version 10. Unless a critical bug fix comes out, the version will not be upgraded during the life of the project. 


### Filesystem
#### OBC.FS.1
The OBC shall implement a file system for access to nonvolatile storage. The filesystem will allow creation, deletion and retrieval of files.

#### OBC.FS.2
Two categories of files will be used. Log files will contain timestamped data. Flag files will be persistent and will contain backups of system configuration parameters. 

#### OBC.FS.3
All entries to log files will be automatically timestamped with the mission epoch at time of write. 

#### OBC.FS.4 
An estimate of space remaining on the file system will be available by command. 

#### OBC.FS.5
A new set of log files will be created every 24 hours. 

#### OBC.FS.6
If there is insufficient space on the filesystem to support a write, the oldest set of log files will be deleted and a message logged. 

#### OBC.FS.7
The filesystem shall have a convenient, printf-style API for writing to telemetry log files. 

#### OBC.FS.9
The chosen filesystem library shall provide error checks and codes. 

#### OBC.FS.10
If a filesystem operation does not succeed, it shall not be reattempted. An error will be logged. A filesystem clean operation will be executed.

#### OBC.FS.11
The number of failed filesystem operations will be logged. If it exceeds 5 since last hard reset, the STATE_SAFE condition will be invoked and an error will be logged.

#### OBC.FS.12
If it is detected that a filesystem clean operation returns an error, nothing will be done. This is to prevent a loop of filesystem cleaning. Repeated errors will be caught by OBC.FS.11