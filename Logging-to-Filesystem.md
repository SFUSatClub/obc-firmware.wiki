# Adding entry to logging queue
To log to file, use `addLogItem()`. The arguments are:
* LogType_t - enum that specifies type of log
* EncodedMessage_t - enum that encodes details with associated LogType_t

Enums are defined in "sfu_task_logging.h".

The method `addLogItem()` will also add an item with a timestamp to xLoggingQueue.  

Example: 

`#include "sfu_task_logging.h"`

`addLogItem(logtype_1, details_1); // arguments are based on an enum defined in sfu_task_logging.h`

## xLoggingQueue

The number of items that the queue accepts is limited by `LOGGING_QUEUE_LENGTH` in sfu_task_logging.h. It is currently 20.

If the queue is full, `addLogItem()` returns errQUEUE_FULL and will not log the current item.

# Logging to file system

A task is started in sfu_task_main.c to automatically receive items in xLoggingQueue. When the task finds an item available, it is received and logged into the filesystem.


