# Requirement 

```
Pinpoint: 
APACHE: 2.2.x 2.4.x
PHP: php 5.4.x 5.5.x 5.6.x 7x
OS: 64bit only
Boost library： 1.6.3+
Thirft：0.11.0+
gcc: 4.4.7+
```


# Installation
## Pre-install
- Download(or git clone ) pinpoint_c_agent
- cd pinpoint_php

## Build php-agent

1. Checking phpize is in your PATH.
    If not, install phpize and export in your system PATH.(eg:export PATH=/path to phpize/:$PATH)
2. Specifying BOOST and THRIFT path  
    
    ```
    export WITH_BOOST_PATH='/usr/local/include'
    export WITH_THRIFT_PATH='/usr/local/include' 
    ```

3. Run ./Build.sh --enable-debug --always-make && make install
4. If **_3_** running successfully, agent had installed into php module.

## Startup 
1. Modifying below options in the "pinpoint_agent.conf" (eg:pinpoint_c_agent/quickstart/conf/pinpoint_agent.conf.example)
```
      AgentID= the same as pinpoint-java
      ApplicationName= the same as pinpoint-java​
      Collector*= pinpoint collector information  
      LogFileRootPath=/absolute ​path where logging to/
      PluginRootDir​=/absolute path to /web/plugins/​
```
2. Enable pinpoint-agent-php into php.ini, and configuring extension and pinpoint_agent.config_full_name (eg:pinpoint_c_agent/quickstart/conf/php.ini.example)
3. Restart php-fpm/Apache
4. After restart php-fpm/Apache, if you meet "xxx pinpoint_api.cpp:158 [INFO] common.AgentID=php_pinpoint ...." in your LogFileRootPath/pinpoint_log.txt, pinpoint-agent-php installed successfully. If not, contract us without hesitation. 

## Collect result from the Pinpoint 
1. Configure pinpoint_c_agent/quickstart/php/web/ as your web side.
2. Access Http://localhost/index.php 
3. Log into pinpoint-web and choose the right ApplicationList 

## Server Map
![](https://github.com/naver/pinpoint-c-agent/blob/master/images/1.png)

## Call Stack
![](https://github.com/naver/pinpoint-c-agent/blob/master/images/2.png)



