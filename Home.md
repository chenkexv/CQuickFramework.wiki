# CConfig
`

        //读取配置项 
        CConfig::getInstance()->load('DB'); 
        CConfig::getInstance()->load('DB.main');
        CConfig::getInstance('site')->load('name');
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
# CRedis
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

# CReateUrl
`

        CRequest::createUrl(array('c'=>'base','a'=>'welcome','fid'=>1,'tid'=>123,'other'=>'testeste'));
        <{url c=base a=welcome}> 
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

        CLoader::registerClassMap(array('test'=>APP_PATH.'/otherClassDir/test.php','test1'=>APP_PATH.'/otherClassDir/test1.php')); 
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

<?php 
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