The flag file is used to hold nonvolatile flags, such as whether we've reset due to PBIST fail, and the filesystem prefix. 

Its name in the filesystem is 'zE' so as to not collide with other files. 

## Methodology
When we start up, before we create or append to any regular data files, we attempt to open the flag file. If we can't open, we create it and populate the default values. 

If the flag file does exist, we update various variables from the data contained in the flag file. 

## Usage
Please see `logPBISTFails()` in sfu_startup.c for usage. 

## Notes
- The flag file entries do not contain a timestamp
- The flag file is populated sequentially
- It is extremely important to maintain the existing sequence of entries. Otherwise, we will end up reading false flags
- dump the file with `file dump 7a45` (not currently auto-decoded in Houston, must manually review)