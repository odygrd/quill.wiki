### Basic Example
```c++
#include "quill/Quill.h"

int main()
{
  // Start the logging backend thread
  quill::start();
  
  // Get a pointer to the default logger
  quill::Logger* dl = quill::get_logger();

  LOG_INFO(dl, "Welcome to Quill!");
  LOG_ERROR(dl, "An error message with error code {}, error message {}", 123, "system_error");
}
```

Quill automatically creates a default logger to ```stdout```. By default the logger name is set to “root”.  
The default logger can be accessed easily by calling ```quill::get_logger()```. The default log level is set to ```log_info```

Only asynchronous mode is supported. A single backend thread is checking for new log messages. Starting the backend thread is the responsibility of the user. The backend thread will automatically stop at the end of the ```main()``` function printing every message as long as the application is terminated gracefully.

Use of macros is unavoidable in order to achieve better runtime performance. For each log statement a static constexpr object is created containing metadata information such as filename, function name, line number etc.  

The following macros are provided for logging  
```LOG_TRACE_L3(logger_pointer*, log_message_format, args ...)```  
```LOG_TRACE_L2(logger_pointer*, log_message_format, args ...)```  
```LOG_TRACE_L1(logger_pointer*, log_message_format, args ...)```  
```LOG_DEBUG(logger_pointer*, log_message_format, args ...)```  
```LOG_INFO(logger_pointer*, log_message_format, args ...)```  
```LOG_WARNING(logger_pointer*, log_message_format, args ...)```  
```LOG_ERROR(logger_pointer*, log_message_format, args ...)```  
```LOG_CRITICAL(logger_pointer*, log_message_format, args ...)```  
