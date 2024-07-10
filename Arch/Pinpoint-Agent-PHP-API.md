# 0.1.0 

### Global
1, pinpoint_log(level, info)

　　Description: output info to pinpoint log file

　　level: PINPOINT_DEBUG/PINPOINT_INFO/PINPOINT_WARNING/PINPOINT_ERROR   
　　info: the information you want to output

    You can find examples at pinpoint_c_agent/quickstart/php/web/plugins/   
   
1, int pinpoint_add_api($api_name, $line_no)
   
　　return: The id of api   
　　api_name: The name of the api/function   
　　line_no: The line number of the definition of this function. If you don't care, set it -1.     
   
2, $trace = pinpoint_get_current_trace()   
   
　　Get current trace class. Notice: if current request is not sampled, $trace will be NULL.   
   
3, pinpoint_add_plugin($plugin, $file_name)      
      
　　Register your plugin.   
　　plugin: The plugin object   
　　file_name: The name of file that the plugin is defined at.    
   
## Class

### 1, \Pinpoint\Interceptor   
   
This is a abstract class, you should implement it if you want to interceptor a php function.   
      
\Pinpoint\Interceptor {   
　　public function onBefore($callId, $args)         
　　public function onEnd($callId, $data)      
　　public function onException($callId, $exceptionStr)           
}     
   
1)  onBefore: Abstract function. It'll be call before the intercepted function is call.   
         
2)  onEnd: Abstract function. It'll be call after the intercepted function is call.       
   
3)  onException: Abstract function. It'll be call when the intercepted function throw.      
　　 exceptionStr: The exception information string       
 
4) getSelf()
　　Get the object that the intercepted method belong to. If the intercepted function is not a class method, return NULL.

      
### 2, \Pinpoint\Plugin   
   
This is a abstract class. One plugin has many interceptors.   
Notice: You have to call the construct function of \Pinpoint\Plugin in its child class' construct function.   
   
\Pinpoint\Plugin {   
　　__construct()   
　　public function addInterceptor($interceptor, $function_name, $file_name)   
}   
       
1) addInterceptor:   
　　interceptor: The object of interceptor   
　　function_name: The function's name that you want to intercept   
　　file_name: The name of the file that interceptor class is defined at      
   
2) addSimpleInterceptor($function_name, $line_no)
  
　　Description: This interceptor will capture the function call's arguments and result automaticlly.
  
　　function_name: The function's name that you want to intercept  
　　line_no: The line number of the definition of this function. If you don't care, set it -1. 

### 3. \Pinpoint\Trace   
   
Notice: You just can get a trace object by call pinpoint_get_current_trace. You can not instantiate it by youself.    
　　　   
\Pinpoint\Trace {   
　　public function traceBlockBegin($callId))   
　　public function traceBlockEnd($event)       
}    

1) traceBlockBegin: Start to trace a function:   
　　return: The event class that is used to trace a function   
   
2) traceBlockEnd: End to trace the function    
　　event: The event that return from traceBlockBegin     
      
### 4. \Pinpoint\Event   
   
The event class that trace a function   
Notice: You just can get a trace object by call traceBlockBegin. You can not instantiate it by youself.     
      
\Pinpoint\Event {   
　　public function markBeforeTime()   
　　public function setApiId($api_id)   
　　public function setServiceType()   
　　public function addAnnotation($key, $value)   
　　public function markAfterTime()   
　　public function setExceptionInfo($exceptionStr)   
}   
   
1) markBeforeTime:   
　　Record the function start time   
   
2) setApiId:   
　　set the function's api id that you should get it by pinpoint_add_api   
   
3) setServiceType:    
　　set service type. Now just support PINPOINT_PHP_RPC_TYPE   
   
4) addAnnotation:   
　　We support three keys now:   
　　　PINPOINT_ANNOTATION_ARGS -- the arguments   
　　　PINPOINT_ANNOTATION_RETURN -- the result    
　　　PINPOINT_ANNOTATION_DESCRIPTION -- description    
   
5) markAfterTime:   
　　Record the function end time   
   
6) setExceptionInfo:   
　　Record exception information if function throw 
