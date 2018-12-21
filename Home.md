# CConfig
`<?php
        //读取配置项 
        CConfig::getInstance()->load('DB');                //读取主配置文件main.php下的 $main['DB']项 
        CConfig::getInstance()->load('DB.main');        //读取主配置文件main.php下的 $main['DB']['main']项 
        CConfig::getInstance('site')->load('name');        //读取APP_PATH/application/configs/site.php文件下的name项目
`

