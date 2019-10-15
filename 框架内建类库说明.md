# CConfig
CConfig类用于在php代码中获取application/configs/下定义的配置文件.框架配置文件分为2类,一类位于php.ini中,与框架本身相关.一类位于application/configs/*.php文件中,与程序业务逻辑相关.
位于php.ini中的预设配置如下:
* **CQuickFramework.open_shell_check=1** 默认为1,为1时框架将对exec、shell_exec之类易被webshell利用的函数进行阻止,当检测到此类函数尝试被调用时,将触发HOOKS_SAFE_STOP钩子,同时检测watch配置文件的notify项,若此项符合配置,系统将发送告警邮件.

在程序中获取配置的调用示例
`

        //读取配置项 
        CConfig::getInstance()->load('DB'); 
        CConfig::getInstance()->load('DB.main');
        CConfig::getInstance()->load('DB.main',"defaultValue"); //获取不到指定配置时返回默认值
        CConfig::getInstance('site')->load('name');
        CConfig::getInstance('site')->set('name',"newVal");
`

主配置文件 重要配置项说明

* DEBUG : 是否启动Debug模式,Debug模式会输出错误信息,并记录Notice、warn等信息.
* DEBUG_IP : 数组,在此白名单的IP请求页面时候可通过附加get参数debug,查看调试信息.
* USE_QUICKTEMPLATE : 布尔,为1时 使用框架自带视图.为0时使用smarty.
* LOAD_PLUGIN : 布尔,为1时将加载插件.
* AUTO_SESSION : 布尔,自动开启SESSION

* 更多配置参见附件的代码.


# CDebug
调试器,提供类似XDebug在PHP内的调试功能.
* 此类记录SQL执行记录和效能可优化SQL语句.
* 此类亦会从内核中Hooks所有函数执行记录并统计效能记录.
* 此类可打印框架所有内建类的Map.
* 开启dumpTrace需增加配置php.ini, CQuickFramework.open_trace=1  默认关闭, 为1开启
* 关闭高危函数检测需要增加配置 CQuickFramework.open_shell_check=0 默认开启,为0关闭

`

        //临时开启或关闭DEBUG,效果等于mainConfig中的DEBUG,此方法仅对调用时的请求有效.
        CDebug::debug(true);

        //直接打印变量
        CDebug::dump($a);  //等同于CDump($a)

        //以下方法默认直接printf,传入参数true关闭printf
        CDebug::dumpErrors();
        CDebug::dumpIncludeFiles();
        CDebug::dumpMemoryUsed();
        CDebug::dumpDBExecute();       //以HTML表现SQL执行和效能
        CDebug::dumpInternalClass();   //以HTML表现框架内建类Map
        CDebug::dumpClass();           //以HTML输出某个类的Map信息
        CDebug::dumpZval();            //输出一个变量的refcount引用计数值
        CDebug::dumpTrace();           //以HTML输出函数调用类库和效能 cli下无效,仅当当前请求IP符合DEBUG_IP白名单时记录
`

# Exception
* CException	异常基类,该类继承Exception,所有框架异常类均有此类派生.
* CIOException    IO异常,在读取文件、读取网络套接字等情况时可能引发此异常
* CPluginException	注册Hooks、调用Hooks及插件相关错误将引发此异常.
* CacheException	Memcached相关错误将引发此异常
* CRedisException	操作Redis发生错误时将引发此异常.
* CClassNotFoundException	无法找到对象时将引发此异常.
* CDbException	DB操作做任何语法或者类型都将引发该异常.
* CModelException	使用CModel类时可能引发此异常.
* CRouteException	对系统路由对象进行操作可能引发此异常.
* CSessionCookieException	操作由框架提供的CSession对象时可能引发该异常.
* CViewException	操作视图对象时可能引发该异常.
* CShellException	执行进程守护时可能引发此异常.
* CHttpException	发送HTTP请求时候可能引发此异常.
* CMailException	处理邮件发送时可能引发此异常.
* CQueueException	使用消息队列时可能引发此异常.
* CMicroServerException  使用框架提供的web微服务时可能引发此异常.
* CRejectException   使用线程池拒绝策略设POOL_REJECT_THROWEXCEPTION时引发此异常.
* CPoolException 使用进程池时可能引发此异常

# CHOOKS
* HOOKS_ROUTE_START路由开始前触发
* HOOKS_ROUTE_END路由结束后触发
* HOOKS_ROUTE_ERROR找不到指定路由时触发
* HOOKS_CONTROLLER_INIT控制器初始化完成后触发
* HOOKS_ACTION_INIT执行方法完成后触发
* HOOKS_EXECUTE_BEFORE执行DB操作前触发
* HOOKS_EXECUTE_END执行DB操作后触发
* HOOKS_EXECUTE_ERROR发生DB错误时触发
* HOOKS_ERROR_HAPPEN系统发生错误时触发
* HOOKS_EXCEPTION_HAPPEN系统发生异常时触发
* HOOKS_SYSTEM_SHUTDOWN请求被卸载时触发
* HOOKS_CACHE_SET设置缓存前触发
* HOOKS_CACHE_GET获取缓存前触发
* HOOKS_LOADER_START自动加载器初始化时触发
* HOOKS_VIEW_GET获取视图前触发
* HOOKS_VIEW_SHOW驱动呈现视图前触发
* HOOKS_URL_CREATE创建URL前触发
* HOOKS_MONITOR_END CGuardController在获取到硬件信息后触发,用于获取硬件信息
* HOOKS_MAIL_BEFORE CGuardController在发送告警邮件前触发,用以设置邮件模板
* HOOKS_SAFE_STOP 系统检测到webshell函数尝试执行时触发此钩子,用以安全监控.函数列表如下
* HOOKS_BASH_BEFORE 系统执行bash命令前触发,传入准备执行的命令
* HOOKS_BASH_END 系统执行bash命令完成后触发,传入执行的命令和响应的结果

备注:
系统禁止的函数 exec,passthru,phpinfo,popen,proc_open,shell_exec,system,parse_ini_file,show_source,assert,pcntl_exec,proc_get_status,dl,putenv

其他函数
`

        $pluginListFail = CHooks::getPluginLoadFail();
        $pluginListSuccess = CHooks::getPluginLoadSuccess();

        //布置一个钩子 调用此方法将会触发所有注册到"MY_HOOKS_NAME"的组件方法,并传递可变参数
        CHooks::callHooks("MY_HOOKS_NAME","params1","params2",...); 
`

# CHashTable
面向对象的Map封装

`

        $s = new CHashTable();
        $s = new CHashTable(array(1,2,3,4)); //构造时传入一个数组
        $s->setData(array(1,2,4,5)); //设置一个数组
        $s->set('test',array('k'=>'123321'));
        $s->remove('test');
        $s->set('test',array('k'=>'123321'));
        $s->get("test.k"); //支持以.的形式直接获取多维数组的子健值
        $s->clear();
        $s->set(0,array('id'=>1));
        $s->toString();  //转为符合http协议的参数字符串如 k1=v1&k2=v2
        $s->toJson();
        $s->toArray();
        $s->toSerialize();
        $s->contains(1);  //判断是否包含值为1的数据
        $s->exist('1'); //判断键名存在
        $s->count();
        $s->isEmpty();
        $s->keys();   //返回所有键名
        $s->values();  //返回所有键值
        $s->sortByField('id'); //二维数据排序 默认ASC正序,
        $s->sortByField('id',"desc"); //desc反序 ASC正序
        $s->sort();  //以键值排序生成索引数组
        $s->ksort(); //以键名首字母升序排序

        //可通过getInstance设置数组的名称来获取单例对象
        $s1 = CHashTable::getInstance("array1");
        $s2 = CHashTable::getInstance("array1");
        CDump($s1 === $s2); //将是同一个对象

`

# CString
针对宽字节UTF8中文字符串的封装

`
        
        //2种方式构造函数
        $s = new CString('我是中国人abc');
        $s = new CString();
        $s = CString::getInstance()->setData("我的中国人");
        $s->setData('我是中国人abc');
        $s->getFirstChar();   //返回第一个中文的首字母
        $s->getFirstChar(true);  //返回整个字符串的首字母
        $s->getCharst(); //获取编码方式
        $s->toAscii();   //转为ascill数据
        $s->toChar();   //转为字符数组
        $s->at(2);    //获取指定下标的中文
        $s->substr(1,4);  //截取中文
        $s->length();   //获取中文长度
        $s->toUTF8();   //转为UTF8
        $s->toGBK();   //转为GB2312
        $s->toArray();  //转为逐字数组 如{"我","是","中","国","人"}
        $s->toString(); //转为字符串
        $s->isUTF8();  //返回布尔,检查是否为UTF8
        $s->isGBK();   
        $s->isSimpleString();
        $s->isComplexString();
        $s->isIp();
        $s->isUrl();
        $s->isEmail();
        $s->isDate();
        $s->isJson();
        $s->isPhone();
        $s->isIDCard();
        $s->isNumber();

`

# CDatabase
`
        
        $defauleDBObject = CDatabase::getInstance();
        $testDBObject = CDatabase::getInstance(false,'test');
        $testDBObject = CDatabase::getInstance(true,'test'); 
        $db = CDatabase::getInstance(); 
        $db->select();
        $db->select(array('id','name','content'));
        $db->select('id','name');
        $db->select('id',array('name'=>'truename'));
        $db->select(array(COUNT(`id`)=>'num'),array(SUM(`uid`)=>'name')); 

        $db = CDatabase::getInstance(); 
        $db->prepare('SELECT * FROM `users` WHERE uid = :uid'); 
        $db->execute(array(':uid'=>1)); 

        $db->prepare('SELECT * FROM `users` WHERE uid = ?');
        $db->execute(array(1)); 
        $userData = $db->asArray(); 

        $db = CDatabase::getInstance(); 
        $db->distinct('uid'); 

        $db = CDatabase::getInstance(); 
        $db->query('SELECT * FROM `users` WHERE uid = 1'); 
        $userData = $db->asArray(); 

        $insertObject = CDatabase::getInstance() 
                            ->insert() 
                            ->from('users') 
                            ->value(array('name'=>'test','username'=>'testrun')) 
                            ->execute(); 
                             
        $insertStatus = $insertObject->isSuccess();
        $insertId = $insertObject->lastInsertId(); 
        $insertId = $insertObject->getSql(); 
         
        //当操作为insert时 value支持二维数组从而完成一次插入多条记录 
        $inserList[0] = array('name'=>'test0','username'=>'testrun0'); 
        $inserList[1] = array('name'=>'test1','username'=>'testrun1'); 
        $inserList[2] = array('name'=>'test2','username'=>'testrun2'); 
         
        $insertObject = CDatabase::getInstance() 
                            ->insert() 
                            ->from('users') 
                            ->value($inserList) 
                            ->execute(); 

        $findObject = CDatabase::getInstance() 
                            ->select() 
                            ->from(array('users'=>'a')) 
                            ->join(array('user_profile'=>'b')) 
                            ->on('a.uid','=','b.uid'); 

        $findObject = CDatabase::getInstance() 
                            ->select() 
                            ->from('users')) 
                            ->where('id','=',5) 
                            ->where('id','>=',5) 
                            ->where(array('id'=>5)) 
                            ->where(array('id >=' => 5)); 

        $findObject = CDatabase::getInstance() 
                            ->select() 
                            ->from('users')) 
                            ->groupBy('uid , username'); 

        
        $findObject = CDatabase::getInstance() 
                            ->select() 
                            ->from('users')) 
                            ->orderBy('uid')        //默认为DESC 
                            ->orderBy('uid','ASC') 
                            ->orderBy('uid','DESC') 

        $findObject = CDatabase::getInstance() 
                            ->select() 
                            ->from('users')) 
                            ->cache("userCache",86400) //设置缓存 优先读取缓存 在miss后读取数据库并写入缓存 缓存时间默认3600
                            ->where('id','=',1) 
                            ->execute(); 
         
        //select操作时 返回CResult对象 
        $user = $findObject->asArray(); 
         
        $execObject = CDatabase::getInstance() 
                            ->insert() 
                            ->from('users')) 
                            ->value(array('id'=>1)) 
                            ->execute(); 
         
        //insert操作时 返回CExec对象 
        $status = $execObject->isSuccess(); 
         
        //prepare时 需要绑定参数 
        $prepareObject = CDatabase::getInstance() 
                            ->prepare('SELECT * FROM `users` WHERE uid = :uid ') 
                            ->execute(array(':uid'=>1)); 
         
        $prepareObject = CDatabase::getInstance() 
                            ->prepare('SELECT * FROM `users` WHERE uid = ? AND name = ? ') 
                            ->execute(array(1,'username')); 

        try{ 
                CDatabase::getInstance()->beginTransaction(); 
                CDatabase::getInstance() 
                                ->insert() 
                                ->from('users')) 
                                ->value(array('name'=>'123')) 
                                ->execute(); 
                CDatabase::getInstance() 
                                ->insert() 
                                ->from('user_profiles')) 
                                ->value(array('name'=>'123')) 
                                ->execute(); 
                CDatabase::getInstance()->commit();           
        }catch(CDbException $e){ 
                CDatabase::getInstance()->rollback(); 
        }    
`
# CResult
`
        
        $indUserObject = CDatabase::getInstance()->select()->from('users')->execute();
        $data = $findUserObject->asArray();
        $data = $findUserObject->getKey('uid');
        $data = $findUserObject->offsetGet(1);
        $data = $findUserObject->current();
        $data = $findUserObject->getCastTime();
        $data = $findUserObject->count();
        $data = $findUserObject->getIsMaster();
        $data = $findUserObject->isCache();
        $data = $findUserObject->setCache('test',30);
        $data = $findUserObject->getSql();
        $data = $findUserObject->getWhere();
`
# CExec
`

        $execObject = CDatabase::getInstance()->insert()->value(array('id'=>1))->from('users')->execute(); 
        $data = $execObject->isSuccess(); 
        $data = $execObject->lastInsertId();
        $data = $execObject->getSql();
`
# CActiveRecord
`

        $userModel = CModel::factory('userModel'); 
        $userModel = new userModel(); 
        $userModel->name = 'name'; 
        $userModel->content = 'testAdd'; 
        $userModel->save(); 
        CModel::factory('userModel')->add(array('name'=>'name','content'=>'test'));

        $userModel = CModel::factory('userModel'); 
        $userData = $userModel->find('id = :id',array(':id'=>1))->current();
        $userList = $userModel->findAll()->asArray();
        $where = array('id'=>1); 
        $userList = $userModel->findByAttributes($where)->asArray();
        
        $userModel = CModel::factory('userModel')->find('id = :id',array(':id'=>1)); 
        echo 'UserName:'.$userModel->username; 
        echo 'UserSex:'.$userModel->sex; 
        $userModel->sex = 'woman'; 
        $userModel->save();

        $where = array('id'=>1);
        $userModel = CModel::factory('userModel')->delete($where);
`

# PDO
`

        $pdo = CDatabase::getDatabase(); 
        $runObject = $pdo->prepare('SELECT * FROM `users` WHERE id = ? AND name = ?'); 
        $runObject->bindParam(1,$id,PDO::PARAM_INT); 
        $runObject->bindParam(2,$name,PDO::PARAM_STR); 
        $dataObject = $runObject->execute(); 
        $data = $dataObject->fetch(); 
`

# CRoute
`

       'LIST' => array( 
             'product/<pid:\\d+>.html' => 'base@welcome',
             'thread-<fid:\\d+>-<tid:\\d+>.html' => 'base@welcome', 
             '<username:\\w+>' => 'base@welcome', 
             'welcome.xhtml' => 'base@welcome', 
       ),
`

# 模板中封装的方法
模板中支持smarty常见的所有修饰符、函数.此处仅罗列较之smarty框架新增的模板方法
`

        
        //创建URL 等同后端CRequest::createUrl() 
        <{url c=base a=welcome params1=1 params2=2 page=1}> 

        //字符串处理
        <{substr str="12345567" l="3" append="..."}> //中文截取
        <{showHTML c=$html}>   //显示html内容 不会被转码

        //快捷判断
        <{if $date|isWeekend}>周末<{/if}>  //判断日期是否为周末
        <{if '13800138000'|isPhone}><p>isPhone</p><{/if}>
        <{if '2019-05-02'|isWeekend}><p>isWeekend</p><{/if}>
        <{if 'test@qq.com'|isEmail}><p>isEmail</p><{/if}>  //判断strlen是否大于0
        <{if 'https://www.baidu.com'|isUrl}><p>isUrl</p><{/if}>
        <{if $year|isLeapYear}><p>isLeapYear</p><{/if}>

        //判断配置文件
        <{if CConfig::getInstance()->load("debug") == true}>is open debug<{/if}>

`

# 多语言本地化
* 多语言的语言包放置于 APP_PATH/application/languages/ 下
* 例如 APP_PATH/application/languages/zh-cn.php.
* 可通过main配置文件DEFAULT_LANG 设置默认语言包.当存在DEFAULT_LANG配置时,系统将开启多语言侦测.
* 框架会依次获取GET POST COOKIE中的lang键来识别当前语言.识别后 优先加载本地请求指定的语言包.若找不到则使用DEFAULT_LANG.
* 可在控制器的__before中$this->langType 来强制指定语言包.

语言包加载后.可通过如下代码调用.


`

        $this->lang["my"];  //控制器中
        <{$lang.my}>     //模板中
        <{showHTML c=$lang.my}>  //模板中

`


# CRequest
`

        CRequest::getController();
        CRequest::getAction();
        CRequest::getModule();
        CRequest::closeRouter();
        CRequest::openRouter();
        CRequest::getUseRouterStatus();
        CRequest::Args('id');
        CRequest::getUrl();
        CRequest::getUri();
        CRequest::getIp();
        CRequest::getPreUrl();
        CRequest::getAgent();
        CRequest::getHost();
        CRequest::getStartTime();
        CRequest::getRegisterEventTime();
        CRequest::getPath();
        CRequest::createUrl();
        CRequest::disablePOST();
        CRequest::disableGET();
        CRequest::isWap();
        CRequest::isCli();  
`

# CRedis
`

        CRedis::getInstance("redis2")->set('test',array('test'),30); 
        CRedis::getInstance()->rpush('test','test'); 
        CRedis::getInstance()->lpush('test','test');
`

# CLoader
* 默认加载器不需要做任何配置,开发者可以直接在项目尝试new任何一个类,加载器会自动进行搜寻和加载.
* 可以对加载器进行配置,以便其更快的完成类目搜寻.
* 可以完全关闭默认加载器,使用自定义加载器.

`

    CLoader::registerClassMap(array('test'=>APP_PATH.'/otherClassDir/test.php'));
    CLoader::registerClassMap('test',APP_PATH.'/otherClassDir/test.php'); 

`

通过配置文件设置自动装载的目录
`

        'IMPORT'=>array( 
             'application.otherClassDir.*', 
             'application.classes.childDir.*', 
        ),
`
位于APP_PATH/application/classes/test/test/test.php的类文件.
可以采用方法2中,向加载器注册 application.classes.test.test.* 加载目录,也可以通过类名对其路径进行映射

`
        
        class test_test_test{ 
            public function hello(){ 
            } 
        }
`

若不想使用默认加载器,可以关闭默认加载器,使用自定加载器,自定加载以插件形式存在.
对于插件机制问题,请参考[插件]章节.

`

        //注册路由前的钩子 
        CHooks::registerHook(HOOKS_LOADER_START,'autoload',$this);

        //发生自动加载前,该方法将会被框架调用 
        public function autoload($className){ 
            if($className == 'test'){ 
                CLoader::importFile(APP_PATH.'/myAutoloadDir/test.php'); 
            } 
            return true; 
        }
`

# CDiContainer
通过配置文件自动注入
CRequest、CResponse两个内建对象默认会被注入到CDiContainer容器

`

        'components' => array{ 
            'CLog' => FRAME_PATH.'/components/CLog.php', 
            'CLog' => 'CLog:::getInstance', 
        }, 
`

手动注入

`

        CDiContainer::getInstance()->set('CLog',FRAME_PATH.'/components/CLog.php','otherParams'); 
        CDiContainer::getInstance()->set('CLog','CLog:::getInstance'); 
        $logObject = CLog::getInstance(); 
        CDiContainer::getInstance()->set('CLog',$logObject); 

        $this->di = CDiContainer::getInstance(); 
        $exist = $this->di->has('CLog'); 
        $this->di->get('CLog','CLog\'s Params');//第二个参数将传递给CLog构造函数 
        $this->di->singleton('CLog','CLog\'s Params'); 
        $this->di->del('CLog');    
`

# CWather

`

        //监视cli脚本 脚本死掉或不足数量时 重新启动
        $watch = new CWatcher(APP_PATH.'/index.php','QueueConsumer/processMessage');
        $watch->setRunNum(5);
        $watch->setLogFile(APP_PATH.'/logs/userlog/'.date('Ym').'/runLog.log');
        $watch->run();
`

# CRabbitMQ

RabbitConfig示例

`

    'RABBITMQ'  => array(
        'main' => array(
                'connection' => array('host' => '127.0.0.1','port' => '5672','login' => 'user','password' => 'password','vhost'=>'/','consolePort'=>15672),
        )
    )

`

`
    
        //将消息提交到默认的Rabbit链接、testExchange交换机、route1路由器 
        CRabbit::getInstance()->getExchange('testExchange')->publish('route1','messageContent'); 
        CRabbit::getInstance('server2')->getExchange('testExchange')->publish('route2','messageContent');
        
        try{ 
                //提取默认Rabbit链接、testExchange交换机、route1/queue1上的消息,需手动进行消费确定 
                //交换机默认类型为direct 
                CRabbit::getInstance()->getExchange('testExchange')->get('route1','queue1',false); 
                CRabbit::getInstance()->getExchange('testExchange')->bind('route1','queue1')->get(); 
                 
                //获取(并创建一个其他类型的交换机) 
                //AMQP_EX_TYPE_DIRECT 直连交换机 
                //AMQP_EX_TYPE_FANOUT 扇形交换机 
                //AMQP_EX_TYPE_TOPIC 没用过 
                //AMQP_EX_TYPE_HEADER 没用过   
                CRabbit::getInstance()->getExchange('testExchange',AMQP_EX_TYPE_FANOUT)->bind('route1','queue1')->get(); 
                 
                //阻塞型 等待回调 传入回调函数  
                CRabbit::getInstance()->getExchange('testExchange')->bind('route1','queue1')->consume(function(){}); 
                 
                //确认消息已处理 
                CRabbit::getInstance()->getExchange('testExchange')->bind('route1','queue1')->ack($AMQPEnvelope); 
                CRabbit::getInstance()->getExchange('testExchange')->ack($AMQPEnvelope,'route1','queue1'); 
             
            }catch(CQueueException $e){ 
             
                //引发消息队列操作异常 
             
            }catch(AMQPQueueException $ae){ 
             
                //引发消息队列连接异常 
            }
`

# CRabbitHelper
此类用于获取消息队列各类运行信息,如消费速度、生成速度、处理失败速度,便于监控或发现队列异常.
`

        try{
                $s = CRabbitHelper::getInstance();
                $r1 = $s->getNodes();
                $r2 = $s->getNodeInfo('rabbit@127-0-0-1');
                $r3 = $s->getNodeMemoryUsedRate('rabbit@127-0-0-1');
                $r4 = $s->getNodeFdUsedRate('rabbit@127-0-0-1');
                $r5 = $s->getNodeSocketUsedRate('rabbit@127-0-0-1');
                $r6 = $s->getNodeErlangProcessUsedRate('rabbit@127-0-0-1');
                $r7 = $s->getQueues();
                $r8 = $s->getQueueInfo('mainQueue');
                $r9 = $s->getQueueGetRate('mainQueue');
                $r10 = $s->getQueuePublishRate('mainQueue');
                $r11 = $s->getQueueDeliverGetRate('mainQueue');
                $r12 = $s->getQueueUnAckRate('mainQueue');
                $r13 = $s->getQueueUnAckNum('mainQueue');
                $r14 = $s->getQueueIdleSince('mainQueue');
                $r15 = $s->getQueueState('mainQueue');
                $r16 = $s->getQueueConsumerNum('mainQueue');
                $r17 = $s->getOverview();
                $r18 = $s->getQueueAckRate('mainQueue');
                $r19 = $s->getAckRate();
                $r20 = $s->getGetRate();
                $r21 = $s->getPublishRate();
                $r22 = $s->getDeliverGetRate();
                $r23 = $s->getUnAckRate();
                $r24 = $s->getUnAckNum();
        }catch(CException $e){
        }


`

# CHttp
发送HTTP请求封装,此类在CResponse中也有实现

`

    try{

        //静态方法快捷调用
        $content = CHttp::sendHttpRequest('https://www.baidu.com',array('id'=>1),'GET',array('User-Agent:iPhone'),5);

        //获取单列对象 可以给对象定义名字 相同的名字将取到同一个对象
        $content = CHttp::getInstance('objectName');
        $content = CHttp::getInstance('objectName')
                       ->setUesrAgentAndroid()  //设置UA头为Android
                       ->setUesrAgentiPhone()
                       ->setUesrAgentiPad()
                       ->setUesrAgentChrome()
                       ->setUesrAgentFireFox()
                       ->setMethod("POST")
                       ->setCertificate(APP_PATH.'/data/ssl/site.crt') //设置验证CA证书 默认不验证
                       ->fllowRedirect(true) //是否跟进重定向 默认为true跟进
                       ->setParams(array('page'=>1)) //设置请求参数 支持数组
                       ->setParams("page=1&start=20") //设置请求参数 支持标准参数拼接
                       ->setCookie('PHPSESSID=sessionId')
                       ->setCookie(array('TID=1','FID=2'))
                       ->setHeader('X-CODE-FROM:URLENCODE')
                       ->setHeader(array('PowerBy:CQuickFramework','X-VIA:Support 4.0.1'))
                       ->setUrl('http://www.baidu.com?keyword=123321')
                       ->setTimeout(3)
                       ->send();

        $content->isSuccess();   //返回bool 表示是否请求成功
        $content->getContent();    //返回网页内容
        $content->getHttpCode();   //httpcode
        $content->getCastInfo();   //执行信息
        $content->getNamelookTime();   //域名解析时间
        $content->getTotalTime();  //总耗时
        $content->getRedirect();  //重定向日志
        $content->getPrimaryIp();  //获取请求的服务器IP
        $content->getConnectTime();  //获取链接时间
        $content->getContentType();  //获取返回的页面类型 如text/html
        $content->getRequestHeader(true);  //获取原始的请求头,传入true返回raw值,不传返回解析后的数组
        $content->getResponseHeader(true);  //获取原始的响应头,传入true返回raw值,不传返回解析后的数组

    }catch(CHttpException $e){
        //引发的异常
    }

`

# CPool
多进程池,用以并行执行函数,此类仅在cli模式下会被注册,不应在网页应用中使用任何多线程/多进程技术  
* CPool是基于多进程的,使用管道或可选Redis作为进程间通信.
* CPool默认会启动CPU核心*2的进程数,进程名为CQuickFramePool
* CPool会自动维护进程,在意外结束后重启或释放以确保合适的总进程数
* CPool的执行对象必须是一个实现CPoolRunable接口的对象

进程同步即IPC,默认采用Unix pipe管道,首次调用 CPool::getInstance(4,2)时,第个参数为2可指定使用Redis作为IPC的共享存储.  
使用pipe管道时,当异步函数执行耗时较久,会造成主进程阻塞,并等待异步进程执行完毕.应用重启后,管道buffer中的数据会丢失.  
使用Redis时,当异步函数执行耗时较久,主进程不会阻塞,消息会堆积在redis的list结构中.应用重启后,继续从redis取消息并触发异步执行.  


`

        class task implements CPoolRunable{
            public funtion run(){
                //执行耗时任务
                CHttpResponse::sendHttpRequest("");
            }
        }

        $task = new task("test");

        //持续将任务加入到进程池中 由进程池并行执行任务
        while(1){
            try{
               CPool::getInstance()->add($task);
            }catch(CRejectException $e){
            }
        }

        //主动销毁 
        //进程池会在当前程序集成结束后 自动销毁
        CPool::getInstance()->destory();

        //此外 CPool同时也支持自由设定启动的进程数
        CPool::getInstnace(32); //缺省参数时,默认为CPU核心*2
        CPool::getInstnace(32);
        CPool::getInstance(32,2); //指定IPC介质为Redis,默认为管道

`


# CHttpPool
HTTP发送线程池,此类仅在cli模式时被注册.CHttpPool是线程安全的,不论php为NTS或ZTS均可运行.
* 所有添加进线程池的任务会放入一个链表之中,线程依次读取,当链表堆积时会触发拒绝策略.
* 拒绝策略有3种,1阻塞并直到队列达到可写入状态后返回,2抛出异常,3丢弃.
* 任务执行完毕后,执行结果可选择写入文件或Redis或触发回调函数,触发回调函数依赖Redis.
* 细节描述,执行http请求是多线程的.因为libcurl是线程安全的,此时若要在线程中回调php,则php必须是ZTS才可以,为兼容NTS,回调函数的触发是使用多进程来实现的,执行完http请求线程将请求push到redis,主程序fork出CPU core*2的进程来读取redis数据并触发php的回调函数.

`

        //线程池接受CHttp对象 故在发送前先创建对象
        //此类的创建参见CHttp章节的说明
        $request = new CHttp();
        $request->setMethod('GET');
        $request->setParams('{"name":"testParams"}');
        $request->setUrl('https://www.baidu.com?keyword=123321');
        $request->setHeader('Cache-Control:max-age=0');
        $request->setCookie('username=sessionId');

        //获取线程池对象 两种方法均可
        $pool = CHttpPool::getInstance();
        $pool = new CHttpPool();

        //设置线程池
        $pool->setThreadMaxNum(100);  //设置最大线程数,默认50
        $pool->setRejectedTaskNum(100000); //设置列队最大容量,超过后触发拒绝策略,默认10000
    
        //拒绝策略,枚举POOL_REJECT_WAIT、POOL_REJECT_THROWEXCEPTION、POOL_REJECT_DISCARD
        //默认为POOL_REJECT_WAIT
        //POOL_REJECT_WAIT 当触发拒绝时 阻塞程序,直至队列可加入后将任务加入队列并返回
        //POOL_REJECT_THROWEXCEPTION 抛出异常,可捕获异常后,调用getPoolStatus判断可加入后再次加入
        //POOL_REJECT_DISCARD 直接丢弃
        $pool->setRejectedPolicy(POOL_REJECT_WAIT); 

        //将执行结果写入redis的httpRedis键 将读取默认redis配置并使用rpush写入
        //以json写入,其中网页返回内容被编码成base64
        $pool->setResultToRedis("httpResult");

        //设置回调函数
        //执行完成后将触发base类中的callbackFunc方法
        //回调函数的触发是依赖Redis的,若无法链接redis 注册回调会抛出异常
        //若回调函数处理缓慢 同样会触发拒绝策略
        //响应会以一个数组传入到callbackFunc函数中
        $pool->registerCallback("base::callbackFunc");

        //将执行结果写入logs/userlog/201901/httpLogs.log文件
        $pool->setResultToFile("httpLogs");

        //加入线程池
        //taskKey可以自定 以便在回调中确定当前回调数据的身份
        //返回加入状态  拒绝策略为丢弃时返回false
        $status = $pool->add($request,"otherParams");

        //调用示例
        $pool = CDatabase::getInstance()
                        ->setRejectedTaskNum(100000)
                        ->setRejectedPolicy(POOL_REJECT_WAIT)
                        ->registerCallback("base::callback")
                        ->setResultToRedis("httpPoolResultList");

        for($i = 0;$i <= 5000 ;$i++){
            try{
                $status = $pool->add($request,"params:".$i);
            }catch(CRejectException $e){
                $poolStatus = $pool->getPoolStatus();
                $nowTask = $poolStatus["taskNum"];
            }
        }

`



# CConsumer

* 消费者对象目前支持后端的队列有RabbitMQ、Redis的List结构.
* 通过调用 setMQType("redis") 指定后端队列类型,参数目前可为 redis/rabbit   缺省时默认rabbit
* setMQType为Redis时 应调用setListKey("listName","lpop") 指定list的名称和出队列的方向 默认为左出
* setMQType为Rabbit时 应调用setProducter('QuickDeviceExchange','appInstallRoute','getDeviceQueue')


`

    class demoConsumer{ 

            //开始执行 
              public function run(){ 
             
                  //获取一个消费对象 
                  $consumer = new CConsumer(); 
                  $consumer->setMQType("rabbit")       //队列类型 默认或缺省时为rabbit ,支持redis/rabbit 2个枚举值
                  $consumer->setEmptySleepTime(1);    //设置队列空闲时沉睡时间1秒 
                  $consumer->setMQId('main');        //设置链接的Rabbit对象为main 
                  $consumer->setProcessMaxNum(100000);    //设置程序最大处理次数 超过次数 程序中止 传0则不限制 
                  $consumer->setMemoryLimit('8048M');    //设置程序执行所能使用的最大内存 超过时程序中止 
                  $consumer->setTimeLimit(0);        //设置程序执行的最大时间 超过时程序中止 
                  $consumer->setLogName('consuerLog');    //设置日志名称 
                  $consumer->setProducer('QuickDeviceExchange','appInstallRoute','getDeviceQueue');        //设置生产者的交换路由信息 
                  $consumer->setListKey("listName","rpop");   //队列为redis时需调用此方法指定list名称和出list方向 默认为lpop
                  $consumer->registerHeartbeatCallback($this,'heartbeat',60);        //注册心跳回调 空闲时每60秒或每次消息处理前触发心跳函数 
                  $consumer->registerMessageCallback($this,'messageProcess');        //注册消息回调 
                  $consumer->run();    //开始执行 执行后 程序将处于阻塞状态 有消息时候则会触发消息回调  
              } 
             
              //心跳函数 用于检查或保持数据库连接、Redis链接等 
              //当检查到数据库链接断掉时 可重连数据库 也可中止脚本 等待守护进程将之重启 
              public function heartbeat(){ 
                    //检查MySQl 
                    try{ 
                     
                            CDatabase::getInsatnce()->select(); 
                     
                  }catch(CDbException $e){ 
                          if(false !== stripos($e->getMessage(),'gone away')){ 
                               
                              //处理方法1.MySQL链接已断开 可增加MySQL的wait_time配置 
                               
                              //处理方法2.杀死自己 等待重启 
                              exit(); 
                               
                              //处理方法3.销毁此链接 等待下次DB操作时重新创建 
                              CDatabase::getInsatnce()->detory(); 
                          } 
                  } 
              } 
               
              //当有消息时 此函数会被执行 
              public function messageProcess($message){ 
                   
                      //消息内容 
                      $messageContent = $message->getBody(); 
                       
                      //处理消息 
                       
                      //发现处理确认 
                      $message->ack(); 
              } 
        }
`


# CMonitor

`

        CMonitor::getCPU();        //返回cpu时间、us、id等 
        CMonitor::getMemory();        //返回内存状态 
        CMonitor::getSwap();        //返回swap虚拟内存状态 
        CMonitor::getNetworkStat();        //返回网卡接收数据包状态 
        CMonitor::getDisk();        //返回磁盘信息 
        CMonitor::getProcess();        //返回进程信息 
        CMonitor::getLoadAverage();        //返回系统负载 
        CMonitor::getNetConnection();        //返回网络链接状态
`

# CTemplate
框架使用C代码实现了一个视图模板，此模板兼容smarty常用的大部分语法。

`

        'USE_QUICKTEMPLATE' => 1,
        'TEMPLATE'=>array(
		'CQuickTemplate' => array(
			'CONF_INFO'=>array(
				 'template_dir' => APP_PATH.'/application/views/default',
				 'compile_dir' => APP_PATH.'/__runtime/script',
				 'cache_dir' => APP_PATH.'/__runtime/html',
				 'left_delimiter' => '<{',
			         'right_delimiter' => '}>',
			)
		),
		
	),
`

# CImage
对图片处理封装 
支持缩略图、水印、变灰几个操作


`

    $object = new CImage(APP_PATH.'/static/1.png');   //加载图片
    $object->show(); //显示图片
    $object->resize(700,0)->show();  //宽度为700 等比计算高度缩小图片后 显示图片

    //缩小图片 并在右下角添加水印后 保存到新路径
    //setWaterMask第2个参数为枚举 可为123456 代表水印位置 分为左上 右上 左下 右下 中间 随机
    $object->resize(700,0)->setWaterMask(APP_PATH.'/static/shuiyin.png',4)->save(APP_PAHT."/static/new.png");
    
    //先添加水印 再等比缩小
    $object->setWaterMask(APP_PATH.'/static/shuiyin.png',4)->resize(700,0)->save(APP_PAHT."/static/new.png");

    //将图片变灰后 显示或保存
    $object->setGrayScale()->show();

    //设置保存图片的质量 取值为0-100
    $object->setQuality()->save(APP_PAHT."/static/new.png");

    //对图片添加滤镜 更多滤镜参见php官方文档
    $object->setFilter(IMG_FILTER_BRIGHTNESS)->show();
`

# CQrcode
二维码生成库,需编译时添加 --enable-qrcode 此类才会被注册

`

        //带名字的单列对象
        CQrcode::getInstance();
        CQrcode::getInstance("myName");

        //发送图片响应头 展示二维码图片
        //size为图片大小 为1-10的数字 建议为6
        CQrcode::getInstance()->setContent('http://www.baidu.com')->create($size)->show();

        //创建二维码后 返回图片路径
        //$useAbsolutePath 默认为0 返回图片相对路径 为1时返回绝对路径
        CQrcode::getInstance()->setContent('http://www.baidu.com')
                ->create($size)->getFilePath($useAbsolutePath);

        //二维码中间添加logo
        CQrcode::getInstance()
                ->setContent('http://www.baidu.com')
                ->setIcon(APP_PATH."/data/logo.png")
                ->setIcon(APP_PATH."/data/logo.png",$iconsize) //iconsize 默认为50px
                ->create($size)->show();
`

# CFile
对文件操作的封装
`

        $f = new CFile(APP_PATH.'/CQuickFramework.php');
        $f->getPath();  //获取文件所在目录
        $f->getFileName();  //获取文件名 
        $f->getFileType();  //获取文件扩展名
        $f->readAll();  //将文件读取一个字符串返回
        $f->append('FDSAFDASFDASFDSFADSAFA'); //在文件后面追加字符串
        $f->setContent('123321321')->save();  //重设内容并保存
        $f->copy(APP_PATH.'/test.php');   //将文件复制到目标文件
        $f->delete();  //删除文件
        $f->rename(APP_PATH.'/test2.php'); //将文件重命名
        $f->writeAll('end content'); //以字符串覆盖文件

`

# CFtp
对FTP函数的封装
FTP的配置信息读取main配置文件的ftp键.默认取ftp.main可通过getInstance('key')指定使用ftp配置.
`

    'ftp'=>array(
        'main'=>array('hostname'=>'xxx','username'=>'xx','password'=>'xx','port'=>21,'passive'=>true);
    )

    CFtp::getInstance()->mkdir('ftpTest1');
    CFtp::getInstance()->upload('/ftpTest1/index.php',APP_PATH.'/index.php');

    //other function
    CFtp::getInstance()->chdir('ftpTest1');
    CFtp::getInstance()->getConnection();
    CFtp::getInstance()->deleteDir('ftpTest1');
    CFtp::getInstance()->deleteFile('/ftpTest1/1.txt');
    CFtp::getInstance()->chmod('ftpTest1','0755');
    CFtp::getInstance()->list('ftpTest1');

`

# CValidate
验证器,用来验证一个输入是否符合预设的验证的规则.
验证器的规则,可以通过 validate 配置文件来定义,也可以在获取验证器对象后通过set方法设置.
`

        //获取一个名为user的验证器单例对象
        //如果存在application/configs/validate.php 配置文件,此验证器构造时
        //将自动装载配置文件中名为user的配置项.
        CValidate::getInstance('user');

        //配置文件demo
        return array(
	    'user' => array(
		'username' => array('type'=>'username','match'=>'','minLength'=>4,'maxLength'=>12,'tips'=>'username'),
		'password' => array('type'=>'password','match'=>'','minLength'=>6,'maxLength'=>22,'tips'=>'password'),
		'phone' => array('type'=>'phone','match'=>'','minLength'=>11,'maxLength'=>11,'tips'=>'phone'),
		'amount' => array('type'=>'float','minVal'=>0.01,'maxVal'=>15,'tips'=>'amount'),
		'regTime' => array('type'=>'timestamp','tips'=>'regTime','must'=>true),
		'nickName' => array('type'=>'string','must'=>true),
	    ),
        );
        
        //也可通过set方法添加验证规则
        CValidate::getInstance()->set('amount',array('type'=>'float','minVal'=>0.05,'maxVal'=>05,'tips'=>'amount error'));

        //传入数据进行验证
        $data['username'] = 'a123_A';
        $data['password'] = '11a2345^%67';
        $data['email'] = '2528219@12';
        $data['simpleString'] = 'a1231FDS';
        $data['idcard'] = '510824199005030213';
        $data['phone'] = '18812341234';
        $data['url'] = 'http://www.baidu.com';
        $data['amount'] = '0.11';
        $data['json'] = '{2}';
        $data['number'] = '2123';
        $data['timestamp'] = time();
        //验证失败时返回FALSE
        CDump($s1->check($data));

        //返回出错的提示,此值为若验证规则中包含tips,则返回tips,没有则返回失败的验证规则名称
        $s1->getLastError();
        //返回失败的节点,是一个枚举值: "" "type" "length" "val" "match" "must"
        //组合这2个字段 可以明确知道某个字段在验证某项规则时候出现了什么错误
        //比如 username length 是判断username长度时失败
        $s1->getLastErrorCode();

        //其他静态方法
        CValidate::isPhone('13700000000');
        CValidate::isEmail('xx@m.com');
        CValidate::isBetween('username',3,6); //判断字符串长度
        CValidate::isIDCard('510800xxxxxxx');//是否为公民合法身份证
        CValidate::isNumber(5);
        CValidate::isUrl('http://xxx.com');
        CValidate::isSimpleString();  //   数字字母和下划线/^[A-Za-z]{1}([A-Za-z0-9]|[_])+$/
        CValidate::isComplexString(); //   数字字母特殊符号 /(?=.*[\\d]+)(?=.*[a-zA-Z]+)(?=.*[^a-zA-Z0-9]+)/
        CValidate::checkMustField(array(array("id"=>1,'name'=>"name")),array("id")); //检查二维数组的每一个值是否必有后面的key 
        CValidate::checkMustKeys(array("id"=>1,'name'=>"name"),array("id")); //检查数据是否必有后面的键
`

# CLog、CSession、CCookie、CResponse、CArrayHelper、CEncrypt、CSmtp、CPagination、CApplication、CHash、CDate、CWord、CTree、CSecurityCode

`


        CSession::get('user');
        CSession::set('user',$user);
        CSession::del('user');

        //write立即写入文件,set写入缓存，save时候写入文件
        CLog::write('error',$e->getMessage(),"content2","content3"); //接受可变参数
        CLog::getInstance()->set("errorlog","errorInfo");
        CLog::getInstance()->set("errorlog1","errorInfo2");
        CLog::getInstance()->save();
        CLog::parse("/logs/userlog/errorlog1.log"); //将日志文件 解析成php数组

        CResponse::sendHttpRequest("http://www.baidu.com",array("search"=>'test'),"GET",array("USER-AGENT":"test"),30);

        CArrayHelper::sortArrByOneField($array,'key','DESC');
        CArrayHelper::get($array,'key1.key2',"defaultval");
        CArrayHelper::resetKey($array,'key1'); //以key1作为键名重新组装一个数组

        //AES加密 
        $encodeString = CEncrypt::AesDecode('string',$key); 
        $decodeString = CEncrypt::AesDecode($encodeString,$key);

        //邮件
        $smtp = new CSmtp('smtp.exmail.qq.com',25,'noreply@xx.com','xxxxxxxx'); 
        $smtp->send('xxx@qq.com',,'标题','内容' , "其他邮件头" , "HTML");

        //分页方法
        $pageObject = new CPagination('总页码','20'); 
        $pageObject->setRoute(array('c'=>'base','a'=>'list','type'=>'params')); 
        $pagestr = $pageObject->fpage(array(3,4,5,6,7)); 
        $this->assign('page',$pagestr);

        //执行类
        CApplication::setTimeLimit(0); 
        CApplication::setTimeLimit(30);    //最大执行30秒 
        CApplication::setMemoryLimit('1024M'); //最大可用内存1024M 
        CApplication::setDaemon(); //设定程序以守护进程运行,即脱离当前用户状态和控制,类似nohup
        CApplication::setBootParams(array('DB'=>array()));     //设置启动参数 
        CApplication::runBash('ls /data');   //调用此函数必然生成一条位于logs/safe/runBash.log下的日志记录

        CHash::rand(15,-1);//随机码类型：0，数字+大小写字母；1，数字；2，小写字母；3，大写字母；4，特殊字符；-1，数字+大小写字母+特殊字符

        //口语化时间
        CDate::getTimestampToSay(time()-86400*2-1);  // 返回   1天前 13:32
        CDate::getTimeareaToSay(time()-86402,time()); //返回 2天2小时
        CDate::getAllDaysInDates('2019-04-03','2019-05-04'); //返回2个日期间所有的天数
        CDate::isWeekend('2019-01-01'); //返回布尔 检查是否为周末
        CDate::isLeapYear('2019'); //返回布尔 返回是否为闰年
        CDate::daysInYear('2019'); //返回int 一年中有多少天 365或366
        CDate::daysInMonth('2019-01'); //返回int 此年份中有多少天 30/31/28/29
        CDate::parseNginxDate('28/May/2019:13:00:00 +0800'); //提取Nginx日志中的日期 返回2019-05-28 13:00:00

        //图形验证码
        CSecurityCode::entry(); //展示一张验证码
        CSecurityCode::check('ABCDEF'); //传入玩家输入的验证码 返回是否布尔 是否匹配

        //获取中文拼音字母
        CWord::getStringFirstChar("中文字母"); // 返回Z
        CWord::getStringFirstChar("中文字母",true); //返回 ZWZM

        //采用DFA算法 通过词库 检查敏感词
        $s = CWord::getInstance()
			->setDictionary(APP_PATH.'/data/sex.txt') //设置词典 词典格式为一行一个
			->setDictionary(array(APP_PATH.'/data/sex.txt',APP_PATH.'/data/politics.txt'));

        //不设置此方法时 系统自动缓存Redis 第一个参数为false时禁用缓存
        $s->cache("cacheKey",3600);   
        $s->clearCache();  //清除已有的redis缓存
        $s->getHitWord($content);  //返回命中的敏感词数组
        $s->check($content);  //返回bool是否包含敏感词,true为包含
        $s->replace($content,"***"); //模糊敏感词
        $s->mark($content,"<span class='mark'>","</span>"); //标记敏感词

        //生成二维平行的树形结构 在名字前进行填充 形成缩进
        $data = array(
                array('id'=>1,'names'=>'name1','parentId'=>0),
                array('id'=>2,'names'=>'name2','parentId'=>1),
                array('id'=>3,'names'=>'name3','parentId'=>1),
                array('id'=>4,'names'=>'name4','parentId'=>2),
                array('id'=>5,'names'=>'name5','parentId'=>2),
        );
        $tree = CTree::getLeftPaddingTree($data,array('prefix'=>'&nbsp;&nbsp')); //子节点依次递进缩进2个空格
        //生成竖向的tree子结构
        $tree = CTree::getTreeArray($data);
        //可通过setConfig告知类库传入的数据中主键、名字、父节点ID所使用的数组键名
        //若传入的数据 键名与系统默认的id、parent_id、name一致,则无需额外调用setConfigs函数
        CTree::setConfigs(array(
                'primary_key' => 'id',        //主键的键名  默认为id
                'parent_key' => 'parentId',   //父节点ID的键名 默认为parent_id
                'name'=>'names',              //缩进名称的键名  默认为name
                'children_key' => 'children'  //子节点数目的键名  默认children
        ));
`

# CController、CCrontabController
控制器基类、所有控制器应继承CController.CCtrontabController是框架实现的基类,亦由CController派生.
*  执行crontab任务的类可继承 CCtrontabController 将自动设置内存限制、超时、仅可cli模式.


# CGuardController
此控制依照/application/configs/watch.php配置文件 进行守护检测,当发现telnet不同、或进程意外结束后,重启此进程.
此控制器可crontab定时运行 php index.php CGuardController/run
注意,在crontab中运行的脚本 没有加载PATH变量,可执行文件 需使用绝对目录  如 /usr/bin/php  /etc/init.d/php-fpm restart

`

    return array(

	    'telnet' => array( 
		    'redis' => array('start'=>'/usr/redis/redis-server /etc/redis.conf','host'=>'10.10.26.248','port'=>6379,'sendMail'=>true,'interval'=>5),
		    'php' => array('start'=>'/etc/init.d/php-fpm restart','host'=>'10.10.26.248','port'=>9000,'sendMail'=>true,'interval'=>5),
		    'mysql' => array('start'=>'','host'=>'10.10.26.248','port'=>3305,'sendMail'=>true,'interval'=>5),
	    ),

	    'http' => array(
		    'website' => array('host' => 'https://www.baidu.com','method'=>'GET','params' => '','timeout' => 3,'sendMail' => true),
	    ),
	
	    'process' => array(
		    'Crontab' => array('host'=>'/data/test.php','params'=>'base/test','num'=>1,'logs'=>'/data/watch.log'),
	    ),
        'moniter' => array(
		    'run' => true,
		    'save' => true,
		    'dbName' => 'main',
		    'sendMail' => true,
		    'warn' => '{"cpuUsed":90,"memoryUsed":99,"swapUsed":60,"wlanNetInUsed":1,"wlanNetOutUsed":1,"netInUsed":20,"netOutUsed":20,"diskDataUsed":90,"diskSystemUsed":90,"processNum":1,"blockProcessNum":1,"runProcessNum":1,"tcpTimeWaitNum":1,"loadAverage1":4,"loadAverage5":0,"loadAverage15":0,"dbConnection":600,"dbQps":0,"dbTps":0,"dbSlowQuery":100,"dbSlaveDelay":0,"dbLock":0,"cacheHit":0,"cacheMemUsed":0,"cacheConnection":2000,"cacheQps":0,"cacheForverKeyNum":0,"fpmNum":200,"cliNum":45,"queueLen":2000,"queueUnAck":200,"queuePushRate":1000,"queueGetRate":1000}'
	    ),
	
	    'notify' => array(
		    'to'=>array('xxx@xxx.com'),
		    'from'=>'xxx@xxx.com',
		    'host'=>'mail.xxx.com',
		    'port'=>465,
		    'user'=>'xxx',
		    'pass'=>'xxx',
		    'delay' => 300,
		    'title' => '运维异常告警',
                    'template' => 'mail/watchMail' //可选,邮件样式模板,有则使用框架的模板渲染此HTML,没有则使用简单的说明文本
	    ),
    );
`

# CMicroServer
框架提供一个基于epoll的HTTP服务器
* 适用于快速的入队列场景或微型服务、是一种更接近nodeJS的使用方法
* 定义 http.php 文件,代码如下文 cli命令行执行 php http.php ,即可开启http服务器并监听对应端口
* 执行 php http.php --daemon 将以守护进程方式启动HTTP服务器.
* 若此文件位于框架结构的路径下,则可直接调用CDatabase、CConfig等方法,等同在控制器中.
* 注意 在ZTS中框架会使用多线程,NTS版本在是单线程调用,此时若运行大量同步任务会大幅降低服务器效率

`


    CMicroServer::getInstance()->bind('127.0.0.1',82)->onRequest(function(){

        //所有请求均为触发onRequest回调函数 
        //可在此处通过判断 CRequest::getPath() 来进行不同逻辑或世界 onRoute()回调方法
        if(CRequest::getPath() == "/test/pushQueue"){
            CRabbit::getInstance()->getExchange('testExchange')->get('route1','queue1',true); 
        }

    })->onRoute('/',function(){

        //当请求的URL路径为 / 时触发此函数
        //$data = CRabbit::getInstance()->getExchange('testExchange')->publish('route1','messageContent');
        //CRedis::getInstance()->rpush('test','messageContent');
        //CView::factory('CQuickTemplate')->display('base/index.html');

    })->listen();


`

# 主配置文件模板

`

    return array(

        /**
         * 数据库配置  默认配置键为 main
         * 调用 CDatabase::getInstance() 时默认获取main的配置
         * 可配置N个 以 CDatabase::getInstance('db2') 形式获取
         */
        'DB'=>array(

                'main'=>array(
                        'slaves'=>array(
                                'connectionString' => 'mysql:host=127.0.0.1;dbname=test',
                                'masterRead' => false,
                                'username' => 'xxxx',
                                'password' => 'xxxx',
                                'charset' => 'utf8',
                                'tablePrefix' => 'xx_',
                        ),
                        'master'=>array(
                                'connectionString' => 'mysql:host=127.0.0.1;dbname=test',
                                'slavesWrite' => false,
                                'username' => 'xxxx',
                                'password' => 'xxxx',
                                'charset' => 'utf8',
                                'tablePrefix' => 'xx_',
                        ),
                ),
        ),
        
        /**
         * 视图相关配置
         * 框架使用C语言实现了一个编译型视图引擎,此视图支持绝大部分smarty语言.使用smarty的模板可直接移植.
         * USE_QUICKTEMPLATE 为 1时使用系统自带引擎.
         */
        'USE_QUICKTEMPLATE' => 1,
        'TEMPLATE'=>array(
                
                //smarty模板
                'smarty' => array(
                        'TEMPLATE_PATH'=> APP_PATH.'/vendors/smarty/libs/Smarty.class.php',
                        'CONF_INFO'=>array(
                                 'template_dir' => APP_PATH.'/application/views/default',
                                 'compile_dir' => APP_PATH.'/__runtime/script',
                                 'cache_dir' => APP_PATH.'/__runtime/html',
                                 'left_delimiter' => '<{',
                                 'right_delimiter' => '}>',
                                 'allow_php_tag' => true,
                                 'caching'=>false,
                                 'cache_lifetime'=>100,
                        )
                ),
                
                'CQuickTemplate' => array(
                        'CONF_INFO'=>array(
                                 'template_dir' => APP_PATH.'/application/views/default',
                                 'compile_dir' => APP_PATH.'/__runtime/script', 
                                 'cache_dir' => APP_PATH.'/__runtime/html',
                                 'left_delimiter' => '<{',
                                 'right_delimiter' => '}>',
                                 'caching'=>false,
                                 'cache_lifetime'=>100,
                        )
                ),
                
        ),
        
        /**
         * 路由重写
         * OPEN 是否开重写
         * TYPE 默认的重写规则,即如果重写规则不含有某URL,但框架却又开启重写时的默认规则,0为index.php?a=1&b=2;1为 a/1/b/2 格式;2为 a-1-b-2.html格式;
         */
        'URLRewrite'=>array(
                'OPEN' => 'on',
                'TYPE' => 1,
                'LIST' => array(
                        'login.html' => 'base@login',
                        'space/<username:\\w+>.html' =>'space@detail',
                        'news-<id:\\d+>.html' => 'news@detail',
                ),
        ),
        
        /**
         * 注册到系统类目录 此目录下的类自动载入 
         */
        'IMPORT'=>array(
                'application.models.*',
                'application.classes.*',
        ),
        
        /**
         * sesion cookiep配置
         * AutoSession为true时 将自动开启session 
         * session是极大降低系统效率,API之类的系统应关闭session
         */ 
        'AUTO_SESSION'                        => true,
        'SESSION_MEMCACHE'                => false,
        'SESSION_MEMCAHCE_HOST' => '127.0.0.1:11211',
        
        /**
         * 调试配置
         * debug打开时 将报错错误界面,并记录warn、notice等信息
         * 请求IP位于DEBUG_IP中时, 可附加get参数debug 显示信息调试信息
         * close_debuger 默认为false,设为true时,系统不再加载使用C扩展编写的Debug插件
         */
        'DEBUG'                                 => true,
        'DEBUG_IP'                                => array('10.0.18.4','125.71.211.185'),
        'CLOSE_DEBUGER'                        => false,
        
        /**
         * 插件配置 
         * load_plugin为true时 系统将加载位于plugin_path下的合法插件
         */
        'LOAD_PLUGIN'                        => true,
        'PLUGIN_PATH'                        => 'plugins',
        
        
        /**
         * GZIP配置 默认关闭
         * gzip 布尔型,是否开启
         * GZIP_LEVEL 数字1-10 压缩级别
         * 通常在nginx开启后 不需在程序中开启GZIP
         */
        'GZIP'                                        => true,
        'GZIP_LEVEL'                        => 6,
        
        
        /**
         * 默认路由配置
         * default_controller 首页控制器
         * default_action 首页方法
         * action_prefix 控制器前缀
         * use_module 是否启动多模块 子域名项目
         * default_index 生成路由地址时,默认生成的首页样式
         * allow_index 允许通过的首页地址,
         */
        'DEFAULT_CONTROLLER'         => 'website',        
        'DEFAULT_ACTION'                 => 'index',
        'ACTION_PREFIX'                        => 'Action_',
        'DEFAULT_MODLUE'                 => 'test',
        'USE_MODULE'                        => false,
        'DEFALUT_INDEX'                 => 'index',        
        'ALLOW_INDEX'                        => array('index.html','index.asp','index'),        
        
        /**
         * 杂项配置
         * 字符集和时区
         */
        'CHARSET'                                 => 'utf-8',        
        'TIME_ZONE'                         => 'PRC',
        
        
        /**
         * Redis配置
         * redis_host redispost redispassword 定义使用的redis 对应CRedis::getInstance()
         * 多个redis可配置在redis_server中 对应CRedis::getInstance('redis2')
         * 没有密码时 无需配置redis_password键即可
         */
        'REDIS_HOST'                        => '127.0.0.1',
        'REDIS_PORT'                        => 6379,
        'REDIS_PASSWORD'                => 'xxxx',
        'REDIS_TIMEOUT'                        =>3,
        'REDIS_SERVER'                 => array(
                'redis2' => array('host'=>'127.0.0.1','port'=>6379,'timeout'=>3,'passwrod'=>'xxxx'),
         ),
        
        /**
         * 消息队列配置
         * 多个队列用多个键配置
         * 默认为main 对应 CRabbit::getInstance();
         * 其他的UI对应  CRabbit::getInstance('other');
         */
        'RABBITMQ'  => array(
                'main' => array(
                        'connection' => array('host' => '127.0.0.1','port' => '5672','login' => 'xxx','password' => 'xxx','vhost'=>'/'),
                )
        ), 

        /**
        * FTP相关配置 使用时才需要
        */
        'ftp'=>array(
            'main'=>array('hostname'=>'xxx','username'=>'xx','password'=>'xx','port'=>21,'passive'=>true);
        )
    );

    
`
