# Adding entry to logging queue
To log to file, use `addLogItem()`. The arguments are:
* LogType_t - enum that specifies type of log
* EncodedMessage_t - enum encoding the details with associated LogType_t

The method `addLogItem()` will also add an item with a timestamp to the logging queue, xLoggingQueue.  

Example: 

`#include "sfu_task_logging.h"`

`addLogItem(logtype_1, details_1); // an item containing current RTC time, logtype_1, and details_1 is added to queue`


