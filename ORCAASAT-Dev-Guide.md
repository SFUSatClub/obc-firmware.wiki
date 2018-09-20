### Intro
This development guide outlines the software architecture and directories. It provides examples and templates to serve as a starting point during feature development. Since the core goal of the OBC firmware is reliability, all software must remain consistent with the information in this document. 


## USB Issues
**Computer will receive but not transmit to OBC**
* We've seen this happen when the USB cable is plugged into a USB hub. Try without the hub. 

**Can't send commands to OBC**
* Windows doesn't use standard line endings. Ugh. Set the line endings to `\r\n` or `carriage return and newline` in your serial terminal app. The OBC expects these characters to be sent with the enter key to register a command, and they aren't the default on Windows. 

## Prefetch entry ISR
Sometimes the OBC will start up weird when debugging. Usually the debugger will show you being at the `prefetchEntry` ISR (although others can happen too). If this happens, mash the system reset and reset buttons in the CCS toolbar a few times. It should reset and bring you to the top of main. 


## Task Templates
Template for periodic task
Template for asynchronous task

These templates would include appropriate watchdog calls to enable correct functionality. 


## FLIGHT_CONFIG and TEST_CONFIG
Flight and test configurations are used when it is impractical during testing to set a certain parameter as it should be set in flight. An example of this is a task execution frequency. We may only want to log telemetry every 3 minutes in flight, but this low frequency makes testing a task during development impractical since the task would be executed so infrequently. 

This is where `#FLIGHT_CONFIG` and `#TEST_CONFIG` come in. Whenever you are defining something that should have different flight and testing values, you should set it up using the following snippet:

```C
#ifdef FLIGHT_CONFIG
uint32_t timeout_delay_s = 30000;
#endif

#ifdef TEST_CONFIG
uint32_t timeout_delay_s = 10;
#endif
```

It's verbose, but will ensure that we don't set up any parameters incorrectly when we flash the flight firmware. 

You can set the flight vs. test config using the TODO: environment variable picker screenshot


## Built-in types
Use the types that have the bit size in the type name. These can be included with `#include 'sys_common.h'`.

It's important to use these because the bit size is important in embedded systems. It makes you think about what you're doing and how much memory you actually need. It also helps prevent errors because you will always know the size you're dealing with since it's not obfuscated.

#### Good:
``` C
#include `sys_common.h`
uint32_t foo;
int16_t bar;
```

#### Bad and horrible:
``` C
int foo;
short bar;
```

## Header Files
Think of header files as the user-facing interface to your API. Therefore, try to only include or declare items in the header file that will be of use outside the context of the .c file. 


Functions that will be called all over the place: `put in header`

Functions that are only used internally: `don't put in header`

## Commenting Style

Comment headers should be used to specify file name, creation date, author(s), description, and major sections within the code
```
/*******************************************************
 * file_name.c
 * 
 * Created on: Sept 20, 2018 
 *  Author(s): Richard.A + Steven.H 
 * 
 * This section is all about making the best comments
 *
 *******************************************************/
```


General comments should take the following form:
```
/**
 * This is a great example of 
 * a multi-line comment.
 */
```

Inline comments should only be used to clarify exceptionally complex code and should take the following form:
```
// This is an amazing in-line comment.
```

## Global Variables
Global variables must be declared in the header file using the keyword `extern`. In the `.c` file, define or initialize the variable. More info: https://www.cprogramming.com/declare_vs_define.html

To access the variable, simply include the header file with the `extern` declaration, and refer to the variable by name like usual. 

If you don't do this, you may get multiple definition errors or create multiple copies of the same variable.

#### Header: test.h
``` C
extern uint32_t foo;
```

#### C file: test.c
``` C
uint32_t foo = 234;
```

Globals should be initialized in an `init()` function, or they may be initialized at the top of the `.c` file. 

## Hardwaredefs
The hardwaredefs file is used to map HALCoGEN-created peripheral names to our own names. This allows us to give a GPIO pin a descriptive name in our code, and then to easily change which port/pin it is connected to. This is useful for supporting different board revisions with #defines, instead of changing things deep in our code. 

Please see `sfu_hardwaredefs.h` for example usage. 

**Guidance**

When dealing with peripherals, create a descriptive name in `hardwaredefs.h` and assign it to the peripheral there. Use the descriptive name in your code, not the name that comes from HALCoGEN. Be sure to `#include "sfu_hwdefs.h"`


## Typical #includes
`#include "sys_common.h"` - gives you access to the integral types. 

## Things you Should Never do
**Use a function with the suffix `noMutex`** 

Functions tagged `noMutex` are for use inside other functions that are themselves wrapped in a mutex or when mutexes are not available. There are two cases where this may happen:
 - a function executing before the scheduler is started (uncommon)
 - a function within something else that itself takes the mutex (common in low-level code)