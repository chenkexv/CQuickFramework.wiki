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
