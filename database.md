
# Database ⛁

- [Credentials](#Credentials)
- [Creation](#Creation)
    - [Create DB Config](#Create_DB_Config)
      - [Read / Write Connections](#Connections)
    - [Database](#Database)
        - [createDatabase](#createDatabase)
    - [Table Class](#Table_Class)
        - [Table Collection](#Table_Collection)
        - [Let generate an openapi yaml schema file for data type classes](#openapi)         
- [Checks](#Checks)
    - [databaseExists](#databaseExists)
    - [isConnected](#isConnected)
    - [tableExists](#tableExists)
- [Usage](#Usage)
    - [create](#create)
    - [retrieve](#retrieve)
    - [update](#update)
    - [delete](#delete)
    - [count](#count)
    - [checksum](#checksum)
    - [getFieldInfo](#getFieldInfo)
    - [getOnFieldValue](#getOnFieldValue)
    - [PDO](#PDO)
      - [prepared Statements](#prepared_Statements)
    - [SQL](#SQL)
    - [Comment](#Comment)
    - [multiple Databases](#multiple_Databases)
- [Events](#Events)
    - [Logging SQL](#Logging_SQL)

------------------------------------------------------------------------------------------------------------------------

<a id="Credentials"></a>
## Credentials

Edit the `db.*` settings in your `/.env` file.

_Example standard setup with 1 Database_  
~~~bash
#-----------------------------------------------------
# DB

db.type=mysql
db.host=127.0.0.1
db.port=3306
db.dbname=Emvicy3x
db.username=root
db.password=
~~~

_Example setup with 2 Databases: 1 Master, 1 Slave; for read/write connections_  
~~~bash
#-----------------------------------------------------
# DB

# write (master)
dbMaster.type=mysql
dbMaster.host=10.0.1.0
dbMaster.port=3306
dbMaster.dbname=Emvicy3x
dbMaster.username=root
dbMaster.password=

# read (slave)
db.type=mysql
db.host=127.0.0.1
db.port=3306
db.dbname=Emvicy3x
db.username=root
db.password=
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="Creation"></a>
## Creation

<a id="Create_DB_Config"></a>
### Create DB Config

In your main module's config environment folder edit your DB Config.
(@see [/3.x/configuration#Modules-environment-config-file](/3.x/configuration#Modules-environment-config-file))

The main config file resides in `_db.php`.

Overwrite the settings from `_db.php` in your concrete environment config file e.g. `develop.php` (depends on what your `MVC_ENV` is set to.)

For example you might want to **turn on Logging** for develop environment:

_Db Config example for `develop` environments_
~~~php

//----------------------------------------------------------------------------------------------------------------------
// DB
// watch database log; e.g.:      cd /tmp; tail -f Foo*.log

require realpath(__DIR__) . '/_db.php';

// consider a logrotate mechanism for this logfile as it may grow quickly
$aConfig['MODULE']['Foo']['DB']['logging']['general_log'] = 'ON'; // consider to set it to ON for develop or test environments only
~~~

*example: file `_db.php` - (`modules/Foo/etc/config/Foo/config/_db.php`)*    
~~~php
<?php

//######################################################################################################################
// Module DB

$aConfig['MODULE']['Foo']['DB'] = array(
    'db' => array(
        'type' => getenv('db.type'),
        'host' => getenv('db.host'),
        'port' => getenv('db.port'),
        'username' => getenv('db.username'),
        'password' => getenv('db.password'),
        'dbname' => getenv('db.dbname'),
        'charset' => 'utf8',
    ),
    'caching' => array(
        'enabled' => true,
        'lifetime' => 1, # minutes
    ),
    'logging' => array(
        'log_output' => 'FILE',

        // consider to turn it on for develop and test environments only
        'general_log' => 0, # MySQL: ("ON"|"OFF"); MariaDB: (1|0)

        // 1) make sure write access is given to the folder
        // as long as the db user is going to write and not the webserver user
        // 2) consider a logrotate mechanism for this logfile as it may grow quickly
        'general_log_file' => $aConfig['MVC_LOG_FILE_DB_DIR'] . getenv('db.dbname') . '_' . getenv('MVC_ENV') . '.log',
    ),
);
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="Connections"></a>
#### Read / Write Connections 

~~~php
<?php

//######################################################################################################################
// Module DB

$aConfig['MODULE']['Foo']['DB'] = array(
    // read connection
    'read' => [
        'host' => getenv('db.host'),
    ],
    // write connection
    'write' => [
        'host' => getenv('dbMaster.host'),
        'username' => getenv('dbMaster.username'),
        'password' => getenv('dbMaster.password'),
    ],
    'db' => array(
        'type' => getenv('db.type'),
        'host' => getenv('db.host'),
        'port' => getenv('db.port'),
        'username' => getenv('db.username'),
        'password' => getenv('db.password'),
        'dbname' => getenv('db.dbname'),
        'charset' => 'utf8',
    ),
    'sticky' => true, # true: use the write connection for subsequent reads    
    'caching' => array(
        'enabled' => true,
        'lifetime' => 1, # minutes
    ),
    'logging' => array(
        'log_output' => 'FILE',
        'general_log' => 0, # MySQL: ("ON"|"OFF"); MariaDB: (1|0)
        'general_log_file' => $aConfig['MVC_LOG_FILE_DB_DIR'] . getenv('db.dbname') . '_' . getenv('MVC_ENV') . '.log',
    ),
);
~~~
- `read`: here you can list same keys as used in the `db` section below.
- `write`: here you can list same keys as used in the `db` section below.
- `sticky`: If you set sticky to true, Emvicy will use the write connection for subsequent reads in the same request cycle to ensure data consistency, which is critical even when hosts are identical if you are simulating a replication behavior.

------------------------------------------------------------------------------------------------------------------------

<a id="Database"></a>
### Database

<a id="createDatabase"></a>
#### `createDatabase`

~~~php
\MVC\DB\Model\Db::createDatabase(array $aConfig);
~~~
- creates the database `$aConfig['db']['dbname']`
- of type `$aConfig['db']['type']`
- on host `$aConfig['db']['host']`
- with username `$aConfig['db']['username']`
- password `$aConfig['db']['password']`

------------------------------------------------------------------------------------------------------------------------

<a id="Table_Class"></a> 
### Table Class

_creates DB Table `Bar` in the given module `Foo`._  
~~~bash
php emvicy make:db:table Bar Foo
~~~
- creates the Table `Bar` in `modules/Foo/Model/DB/Table/Bar.php`
- creates the Trait `TraitBar` in `modules/Foo/Model/DB/Collection/TraitBar.php`
- 🛈 The Table fields `id`, `stampChange` and `stampCreate` are always added automatically

use this command to access the table directly:

~~~php
\Foo\Model\DB\Table\Bar::use()
~~~

_The created DB Table class file: `modules/Foo/Model/DB/Table/Bar.php`_
~~~php
<?php

namespace Foo\Model\DB\Table;

use MVC\DB\Model\Db;
use MVC\DataType\DTDBWhere;
use MVC\DataType\DTDBOption;
use MVC\DataType\DTDBWhereRelation;
use MVC\DB\Trait\TraitDbInit;

class Bar extends Db
{
    use TraitDbInit;

    /**
     * @var array
     */
    protected $aField = array(
        'uuid'          => "varchar(36)     NOT NULL DEFAULT uuid() COMMENT 'uuid'",
        "description"   => "text            NOT NULL DEFAULT ''     COMMENT 'Description'",
    );

    /**
     * @param array $aDbConfig
     * @throws \ReflectionException
     */
    public function __construct(array $aDbConfig = array())
    {
        parent::__construct(
            $this->aField,
            $aDbConfig
        );
    }

    #-------------------------------------------------------------------------------------------------------------------

    /**
     * @return void
     * @throws \ReflectionException
     */
    public function seed()
    {
        ;
    }
}
~~~

------------------------------------------------------------------------------------------------------------------------

**adding a Foreign Key**

_file: `modules/Foo/Model/Table/Bar.php`_
~~~php
/**
 * @param array $aDbConfig
 * @throws \ReflectionException
 */
public function __construct(array $aDbConfig = array())
{
    parent::__construct(
        $this->aField,
        $aDbConfig
    );
    
    $this->setForeignKey(
        Foreign::create()
            ->set_sForeignKey('id_AppTableGroup')
            ->set_sReferenceTable('AppTableGroup')
            ->set_sOnDelete(Foreign::DELETE_CASCADE)
            ->set_sComment('Group')
    );      
}
~~~
- The foreign key `id_AppTableGroup` -pointing to table `AppTableGroup`- is added by method `set_sForeignKey()`

------------------------------------------------------------------------------------------------------------------------

<a id="Table_Collection"></a>
### Table Collection

Combining table classes in a table collection class.

**create DB table collection class**

_creates DB table collection class `DBAccount` in the given module `Foo` under `/Foo/Model/DB/Collection/`_  
~~~bash
php emvicy make:db:tableCollection Account Foo
~~~
- the prefix `DB` is added to the class name if missing
- in this example `Account` will become `DBAccount`

_created DB table collection class `/Foo/Model/DB/Collection/DBAccount.php`_   
~~~php
<?php

/**
 * - add your db table classes as public properties
 * - add a doctype to each property, containing the var type information about the certain class
 * @example
 *      @var Foo\Model\Table\Example
 *      public $oFooModelTableExample;
 * ---
 * [!]  it is important to declare the var type expanded with a full path
 *      avoid to make use of `use ...` support
 *      otherwise the classes could not be read correctly
 */

namespace Foo\Model\DB\Collection;

use MVC\DB\Model\DbCollection;
use MVC\DB\Trait\TraitDbInit;

class DBAccount extends DbInit
{
    use TraitDbInit;

    #-------------------------------------------------------------------------------------------------------------------
    # tables
    
}
~~~

**implement any Table Class**


implement any Table Class into your DB collection class by adding its corresponding Trait.

_Example: `modules/Foo/Model/DBAccount.php`_
~~~php
<?php

namespace Foo\Model;

use MVC\DB\Model\DbCollection;
use MVC\DB\Trait\TraitDbInit;

/**
 * DB
 */
class DBAccount extends DbInit
{
    use TraitDbInit;

    #-------------------------------------------------------------------------------------------------------------------
    # tables
     
    use TraitBar;
}
~~~

**Access Db table collection**

_access DB table collection class and its tables via `use` command_    
~~~php
DBAccount::use()
~~~

------------------------------------------------------------------------------------------------------------------------


<a id="openapi"></a>
### Let generate an openapi yaml schema file for data type classes

This builds an openapi.yaml `DTTables.yaml` in the primary module's DataType folder based
on data type classes of the DB tables.

if not already exists, create a file `db.php` in the event folder of your Emvicy module and declare the bindings as follows.

_example: `/modules/Foo/etc/event/db.php`_
~~~php
<?php

\MVC\Event::processBindConfigStack([

    'mvc.db.model.db.construct.saveCache' => [
        /*
         * let create an openapi yaml file according to DB Table DataType Classes when the DataBase Tables setup changes
         */
        function() {
            // one-timer
            if (false === \MVC\Registry::isRegistered('DB::openapi'))
            {
                \MVC\Registry::set('DB::openapi', true);
                // generate /modules/{MODULE}/DataType/DTTables.yaml
                $sYamlFile = \MVC\DB\Model\Openapi::createDTYamlOnDTClasses(
                    // pass instance of your concrete DB Class
                    \Foo\Model\DB\Collection\DB::init()
                );
            }
        },
    ],
]);
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="Checks"></a>
## Checks

<a id="databaseExists"></a>
### `databaseExists`

~~~php
Db::databaseExists(array $aConfig = []) : bool
~~~

<a id="isConnected"></a>
### `isConnected`

~~~php
Db::isConnected(array $aConfig = []) : bool
~~~

<a id="tableExists"></a>
### `tableExists`

~~~php
Db::tableExists(string $sTable = '') : bool
~~~

  
------------------------------------------------------------------------------------------------------------------------

<a id="Usage"></a>
## Usage

access your table classes and table collection classes from everywhere - even from frontend templates:

_Example: access a table class directly_  
~~~php
\App\Table\User::use()
~~~

_Example: access a table class via table collection_
~~~php
\Foo\Model\DB\Collection\DB::use()->oAppTableUser
~~~


<a id="create"></a>  
### create

therefore an object of its related Datatype must be instanciated and given to the method `create`.
Here e.g. with Datatype "DTAppTableUser" to TableClass "modules/Foo/Model/Table/User":

_example `create`: put data into table_  
~~~php
// create DataType object
$oDTAppTableUser = \App\DataType\DTAppTableUser::create()
    ->set_id_AppTableGroup(1)
    ->set_email('foo@example.com')
    ->set_password('...password...')
    ->set_forename('foo')
    ->set_lastname('bar')
    ->set_nickname('foo')
    ->set_uuid(Strings::uuid4())
    ->set_uuidtmp(Strings::uuid4())
    ->set_active(1);
        
// put DataType object into Table and get updated object back
/** @var \App\DataType\DTAppTableUser $oDTAppTableUser */
$oDTAppTableUser = DB::use()->oAppTableUser->create(
    $oDTAppTableUser
);

// on success, `$oDTAppTableUser` now has an id (auto increment of database table) set
// on fail, id = 0
$iId = $oDTAppTableUser->get_id();
~~~

---

<a id="retrieve"></a>  
### retrieve

`getOnId`: returns tupel object or field of tupel by id

_example `getOnId`: get Object from table where `id=2`_  
~~~php
/** @var \App\DataType\DTAppTableUser $oDTAppTableUser */
$oDTAppTableUser = DB::use()->oAppTableUser->getOnId(1)
~~~

_example `getOnId`: get `email` from table where `id=2`_    
~~~php
/** @var string $sEmail */
$sEmail = DB::use()->oAppTableUser->getOnId(2, DTAppTableUser::getPropertyName_email()); # using name helper
~~~
~~~php
/** @var string $sEmail */
$sEmail = DB::use()->oAppTableUser->getOnId(2, 'email'); # plain text
~~~

---

`retrieveTupel` asks for a specific Tupel and returns the DataType Object according to the requested Table.

_example `retrieveTupel`: get Object from table where `id=2`_
~~~php
/** @var \App\DataType\DTAppTableUser $oDTAppTableUser */
$oDTAppTableUser = DB::use()->oAppTableUser->retrieveTupel(
    DTAppTableUser::create()->set_id(2)
);
~~~

---

`retrieve` returns an array of DataType Objects according to the requested Table.

_example `retrieve`: get all Datasets_
~~~php
/** @var \App\DataType\DTAppTableUser[] $aDTAppTableUser */
$aDTAppTableUser = DB::use()->oAppTableUser->retrieve();
~~~

_example `retrieve`: get specific Datasets_
~~~php
/** @var \App\DataType\DTAppTableUser[] $aDTAppTableUser */
$aDTAppTableUser = DB::use()->oAppTableUser->retrieve(
    [ // where using name helper
        DTDBWhere::create()->set_sKey( DTAppTableUser::getPropertyName_email() )->set_sRelation('LIKE')->set_sValue('%example%')
    ]
);
~~~
~~~php
/** @var \App\DataType\DTAppTableUser[] $aDTAppTableUser */
$aDTAppTableUser = DB::use()->oAppTableUser->retrieve(
    [ // where
        DTDBWhere::create()->set_sKey('email')->set_sRelation('LIKE')->set_sValue('%example%')
    ]
);
~~~

_example `retrieve`: get Datasets with options_
~~~php
/** @var \App\DataType\DTAppTableUser[] $aDTAppTableUser */
$aDTAppTableUser = DB::use()->oAppTableUser->retrieve(
    [ // where
        DTDBWhere::create()->set_sKey( DTAppTableUser::getPropertyName_email() )->set_sRelation('LIKE')->set_sValue('%example%')
    ],
    [ // option
        DTDBOption::create()->set_sValue('ORDER BY `email` ASC'),
        DTDBOption::create()->set_sValue('LIMIT 0,10'),
    ]
);
~~~

_example `retrieve`: get first 30 Datasets (LIMIT 0,30)_
~~~php
/** @var \App\DataType\DTAppTableUser[] $aDTAppTableUser */
$aDTAppTableUser = DB::use()->oAppTableUser->retrieve(aDTDBOption: [
    DTDBOption::create()->set_sValue('LIMIT 0, 30')
]);
~~~
- here the named Parameter `aDTDBOption` is used to address the right parameter correctly


<a id="update"></a>  
### update

_example `updateTupel`: update Object in table where `id=2`_
~~~php
// retrieve User object with id=2
/** @var \App\DataType\DTAppTableUser $oDTAppTableUser */
$oDTAppTableUser = DB::use()->oAppTableUser->getOnId(2);

// modify User object
$oDTAppTableUser->set_nickname('ABC');

// update tupel with modified object
$bSuccess = DB::use()->oAppTableUser->updateTupel(
    $oDTAppTableUser
);
~~~

<!--
_shortened example `updateTupel`: update this specific Tupel - identified by `id`_
~~~php
/** @var boolean $bSuccess */
$bSuccess = DB::use()->oAppTableUser->updateTupel(
    DB::use()->oAppTableUser->retrieveTupel( DTAppTableUser::create()->set_id(2) )->set_nickname('ABC')
);
~~~
-->
  
_example `update`: update **all** Tupel with data defined in **set** (array) which are affected by the **where** clause (array)_
~~~php
/** @var boolean $bSuccess */
$bSuccess = DB::use()->oAppTableUser->update(
    [ // set
        DTDBSet::create()->set_sKey( DTAppTableUser::getPropertyName_active() )->set_sValue(0),
        DTDBSet::create()->set_sKey( DTAppTableUser::getPropertyName_email() )->set_sValue('bar@example.com')
    ],
    [ // where
        DTDBWhere::create()->set_sKey( DTAppTableUser::getPropertyName_email() )->set_sRelation('LIKE')->set_sValue('%example.com')
    ]
);
~~~

_update via SQL Statement_  
~~~php
DB::use()->oDbPDO->query("UPDATE `AppTableUser` SET `active` = '0' WHERE `email` = 'foo@example.com'");
~~~
- see also: [Database Events](/3.x/events#database_events), and [Database - 3.8. SQL](#SQL)

---

<a id="delete"></a>  
### delete

_`deleteTupel`: delete this **one** specific Tupel - identified **only** by **`id`** (id is required; other values do not have an effect)_
~~~php
// delete User object (you retrieved before)
$bSuccess = DB::use()->oAppTableUser->deleteTupel(
    $oDTAppTableUser
);

// example deleting by setting object explicitly
$bSuccess = DB::use()->oAppTableUser->deleteTupel(
    DTAppTableUser::create()->set_id(2)
);
~~~

_`delete`: delete **all** Tupel which are affected by the **where** clause (array)_
~~~php
// example setting key and value directly
$bSuccess = DB::use()->oAppTableUser->delete([ // array of where clauses
    DTDBWhere::create()->set_sKey('id')->set_sValue(2),
    DTDBWhere::create()->set_sKey('active')->set_sValue(0),
]);

// example setting the key using Property getter
$bSuccess = DB::use()->oAppTableUser->delete([ // array of where clauses
    DTDBWhere::create()->set_sKey(DTAppTableUser::getPropertyName_id())->set_sValue(2),
    DTDBWhere::create()->set_sKey(DTAppTableUser::getPropertyName_active())->set_sValue(0),
]);

// example setting the key using Property getter; take values from User object (you retrieved before)
$bSuccess = DB::use()->oAppTableUser->delete([ // array of where clauses
    DTDBWhere::create()->set_sKey(DTAppTableUser::getPropertyName_id())->set_sValue($oDTAppTableUser->get_id()),
    DTDBWhere::create()->set_sKey(DTAppTableUser::getPropertyName_active())->set_sValue($oDTAppTableUser->get_active()),
]);
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="count"></a>  
### count

~~~php
// Amount of all Datasets
$iAmount = DB::use()->oAppTableUser->count();

// Amount of specific Datasets
$iAmount = DB::use()->oAppTableUser->count([
    DTDBWhere::create()->set_sKey( DTAppTableUser::getPropertyName_email() )->set_sRelation('LIKE')->set_sValue('%example.com')
]);
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="checksum"></a>  
### checksum

~~~php
// Returns a checksum of the table
$iChecksum = DB::use()->oAppTableUser->checksum();
~~~
~~~
// type: integer
1138916503
~~~


<a id="getFieldInfo"></a>  
### getFieldInfo

returns array with table fields info

_get info of certain field `email`_  
~~~php
// get info of certain field `email`
$aFieldInfo = DB::use()->oAppTableUser->getFieldInfo('email');
~~~
_example return_  
~~~
// type: array, items: 12
[
    'Field' => 'email',
    'Type' => 'varchar(255)',
    'Collation' => 'utf8_general_ci',
    'Null' => 'NO',
    'Key' => 'UNI',
    'Default' => NULL,
    'Extra' => '',
    'Privileges' => 'select,insert,update,references',
    'Comment' => '',
    '_php' => 'string',
    '_type' => 'varchar',
    '_typeValue' => 255,
]
~~~

_get info of all fields_  
~~~php
// get info of all fields
$aFieldInfo = DB::use()->oAppTableUser->getFieldInfo();
~~~
_example return (shortened)_  
~~~
// type: array, items: 9
[
    'id_TableGroup' => [
        'Field' => 'id_TableGroup',
        'Type' => 'int(11)',
        'Collation' => NULL,
        'Null' => 'YES',
        'Key' => 'MUL',
        'Default' => NULL,
        'Extra' => '',
        'Privileges' => 'select,insert,update,references',
        'Comment' => '',
        '_php' => 'int',
        '_type' => 'int',
        '_typeValue' => 11,
    ],
    'email' => [
        'Field' => 'email',
        'Type' => 'varchar(255)',
        'Collation' => 'utf8_general_ci',
        'Null' => 'NO',
        'Key' => 'UNI',
        'Default' => NULL,
        'Extra' => '',
        'Privileges' => 'select,insert,update,references',
        'Comment' => '',
        '_php' => 'string',
        '_type' => 'varchar',
        '_typeValue' => 255,
    ],
    ...
]
~~~


<a id="getOnFieldValue"></a>
### getOnFieldValue

returns value of a given field.   
works for any except `id` field; therefore you would use [`getOnId()`](#getOnId). 

_Example_  
~~~php
// when using collection "DB"
DB::use()->oAppTableUser->getOnFieldValue('email', 'emvicy@example.com');

// when addressing User Class directly
User::use()->getOnFieldValue('email', 'emvicy@example.com');
~~~

------------------------------------------------------------------------------------------------------------------------


<a id="PDO"></a>
#### PDO

_using a table collection class_  
~~~php
DB::use()->oDbPDO
~~~

[//]: # (_otherwise this always works; get PDO object from Framework's Db class_  )

[//]: # (~~~php)

[//]: # (\MVC\DB\Model\Db::getDbPdo&#40;&#41;)

[//]: # (~~~)

<a id="prepared Statements"></a>
##### prepared Statements

_sql_  
~~~php
$sSql = "
    SELECT 
        USR.* 
    FROM `AppTableUser` AS USR
    WHERE 1
        AND USR.email = :email
        AND USR.password = :password
";
~~~

_php code_  
~~~php
$oStmt = DB::use()->oDbPDO->prepare($sSql);
$oStmt->bindValue(':email', $sEmail, \PDO::PARAM_STR);
$oStmt->bindValue(':password', $sPassword, \PDO::PARAM_STR);
$oStmt->execute();
$oStmt->setFetchMode(\PDO::FETCH_ASSOC);
/** @var array $aAppTableUser */
$aAppTableUser = $oStmt->fetch();

// optional:
// put the Result Array into the table's DataType class to get a proper DataType object
/** @var DTAppTableUser $oDTAppTableUser */
$oDTAppTableUser = DTAppTableUser::create($aAppTableUser);
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="SQL"></a>  
#### SQL

**fetchRow**

_select a single tupel (a row)_  
~~~php
/** @var \App\DataType\DTAppTableUser $oDTAppTableUser */
$oDTAppTableUser = DTAppTableUser::create(
    DB::use()->oDbPDO->fetchRow("SELECT * FROM `AppTableUser` WHERE id = '2'")
);
~~~
- here we select the entry which id = 2
- we put in into the table's Datatype object of type `\App\DataType\DTAppTableUser`

---

**fetchAll**

_returns the result as regular array_
~~~php
DB::use()->oDbPDO->fetchAll("SELECT * FROM `AppTableUser`")
~~~

_returns the result as an array of DataType objects_
~~~php
DB::use()->oAppTableUser->fetchAll("SELECT * FROM `AppTableUser`", true)
~~~
- the result gets mapped into the table's Datatype object
- so here we get an array of type `DTAppTableUser[]`

**query**

_insert_  
~~~php
DB::use()->oDbPDO->query("INSERT INTO  `AppTableUser` 
    (`stampChange`,`stampCreate`,`id_TableGroup`,`email`,`active`,`uuid`,`uuidtmp`,`password`,`nickname`,`forename`,`lastname`) 
    VALUES ('2023-12-01 18:53:33',
            '2023-12-01 18:53:33',
            '1','foo2@example.com',
            '1',
            '7cb3c040-36f1-4aa0-ae3a-8ef19d0667aa',
            '236dde6b-f6a1-440f-afd2-393291331642',
            '" . password_hash('...password...', PASSWORD_DEFAULT) . "',
            'foo2',
            'foo2',
            'bar2');"
);
~~~

_update_
~~~php
DB::use()->oDbPDO->query("UPDATE `AppTableUser` SET `active` = '0' WHERE `email` = 'foo@example.com'");
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="Comment"></a>
#### Comment

**read comment from a DB Table Field**

_from Table `AppTableUser`, read the comment of field `nickname`_  
~~~php
DB::use()->oAppTableUser->getComment('nickname')
~~~
~~~
// type: string
'Abbreviation'
~~~

**read any DocComment from Db table collection class**

_from Table `oAppTableUser`, read the value of DocComment `@var`_  
~~~php
DB::use()->getDocCommentValueOfProperty('oAppTableUser', '@var')
~~~
~~~
// type: string
'\\App\\Table\\User'
~~~

------------------------------------------------------------------------------------------------------------------------

<a id="multiple_Databases"></a>
#### multiple Databases 

1. create a config for the database you want to add
2. create a separate DB Collection Class e.g. `DB2` for the DB (see [2.3. Table Collection](/3.x/database#2-3))
3. pass the config to the new `DB2::use()` method

⚠ remote DBs can only be accessed by PDO / native SQL

_create a config for the database you want to add_
~~~php
$aConfig['MODULE']['Foo']['DB2'] = array(

    'db' => array(
        'type' => getenv('db2.type'),
        'host' => getenv('db2.host'),
        'port' => getenv('db2.port'),
        'username' => getenv('db2.username'),
        'password' => getenv('db2.password'),
        'dbname' => getenv('db2.dbname'),
        'charset' => 'utf8',
    ),
    'caching' => array(
        'enabled' => true,
        'lifetime' => '1', # minutes
    ),
    'logging' => array(
        'log_output' => 'FILE',

        // consider to turn it on for develop and test environments only
        'general_log' => 'OFF',

        // 1) make sure write access is given to the folder
        // as long as the db user is going to write and not the webserver user
        // 2) consider a logrotate mechanism for this logfile as it may grow quickly
        'general_log_file' => $aConfig['MVC_LOG_FILE_DB_DIR'] . getenv('db2.dbname') . '_' . getenv('MVC_ENV') . '.log',
    ),
);
~~~

_create a separate DB Collection Class e.g. `DB2` for the DB_  
~~~bash
php emvicy make:db:tableCollection DB2 Foo
~~~

_pass the config to the new `DB2::use()` method_  
~~~php
$aResult = DB2::use(Config::MODULE()['DB2'])
  ->oDbPDO
  ->fetchAll("
    SELECT * FROM `AppTableUser`
  ")
~~~



------------------------------------------------------------------------------------------------------------------------

<a id="Events"></a> 
## Events

see [Database Events](/3.x/events#database_events)

<a id="Logging_SQL"></a>

### Logging SQL

**logging at application side** 

Consider to set to `true` for develop environments only: logging request into `MVC_LOG_FILE_SQL`.

_enable sql logging in your config file_    
~~~php
$aConfig['MVC_LOG_SQL'] = true;   
~~~

if it not already exists, create a file `db.php` in the event folder of your module
and declare the bindings as follows.

Emvicy logs each action into the logfile specified in the var `MVC_LOG_FILE_SQL`; which is per default: `application/log/sql.log`. 

_`/modules/{MODULE}/etc/event/db.php`_
~~~php
\MVC\Event::processBindConfigStack([

    'mvc.db.model.*.sql' => array(
        /*
         * log *all* SQL Statements, if enabled via config
         */
        function(string $sSql) {
            if (true === \MVC\Config::get_MVC_LOG_SQL())
            {
                \MVC\Log::write(
                    \MVC\Strings::tidy($sSql),
                    \MVC\Config::get_MVC_LOG_FILE_SQL()
                );
            }
        }
    ),
]);
~~~

**logging at database engine side**

if you set `general_log` to `ON` iny your [DB Config](/3.x/database#2-1), the database logs each action into the logfile
specified in the var `MVC_LOG_FILE_DB_DIR`.

~~~php
$aConfig['MVC_LOG_FILE_DB_DIR'] = '/tmp/';
~~~
- make sure write access is given to the folder  as long as the db user is going to write and not the webserver user
- consider a logrotate mechanism for this logfile as it may grow quickly
