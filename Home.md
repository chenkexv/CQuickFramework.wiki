# CConfig
`

        //读取配置项 
        CConfig::getInstance()->load('DB'); 
        CConfig::getInstance()->load('DB.main');
        CConfig::getInstance('site')->load('name');
`


