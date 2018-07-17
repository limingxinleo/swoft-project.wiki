<p align="center">
    <a href="https://github.com/swoft-cloud/swoft" target="_blank">
        <img src="http://qiniu.daydaygo.top/swoft-logo.png?imageView2/2/w/300" alt="swoft" />
    </a>
</p>

## 模型

1. 新建模型
~~~
$ bin/swoft entity:create -h
Description:
  Auto create entity by table structure

Usage:
  entity:create -d[|--database] <database> --instance <instance>
entity:create -d[|--database] <database> --i[|--include] <table> --instnace <instnace>
entity:create -d[|--database] <database> --i[|--include] <table> -instnace <instnace>
entity:create -d[|--database] <database> --i[|--include] <table1,table2> --instnace <instnace>
entity:create -d[|--database] <database> --i[|--include] <table1,table2> -e[|--exclude] <table3> --instance <instance>
entity:create -d[|--database] <database> --i[|--include] <table1,table2> -e[|--exclude] <table3,table4> --instance <instance>
entity:create -d[|--database] <database> [table] -instnace <instnace>

Options:
  -d 数据库
--database 数据库
-i 指定特定的数据表，多表之间用逗号分隔
--include 指定特定的数据表，多表之间用逗号分隔
-e 排除指定的数据表，多表之间用逗号分隔
--exclude 排除指定的数据表，多表之间用逗号分隔
--remove-table-prefix 去除前缀
--entity-file-path 实体路径(必须在以@app开头并且在app目录下存在的目录,否则将会重定向到@app/Models/Entity)
--instance 设置数据库实例，默认default
--extends 设置模型的实体基类

Example:
  php bin/swoft entity:create -d test
~~~

2. 模型的使用

这里区别去其他框架，是因为Swoft是个协程框架，就如Controller中讲的一样，因为在不同的协程里面，他们理论上是没有交集的。
尤其是数据库层面。这条请求的连接，不能因为开了个协程调度，他的事务就会被另外一个插进来的请求所干扰。所以，Swoft在这里实现的连接池是区别于协程ID的。
幸亏所有的Mysql、Redis、RPC连接都遵循这一点。但Mysql在这里是有坑的。

~~~
$user = new User();
$user->setName('test.' . rand(0, 9999));
$id = $user->save()->getResult();
~~~

正常的Mysql保存如下，理论上save之后，当前操作就应该结束了。加入你不在后面使用getResult，然后你多新建几条数据，就会发现Mysql连接超过最大上限了。
这里是因为getResult的时候，这条请求才会结束，基于队列或者协程Channel的Mysql连接才会重回队列或者Channel。下次ORM操作，才会复用连接。

~~~php
<?php
/**
 * This file is part of Swoft.
 *
 * @link     https://swoft.org
 * @document https://doc.swoft.org
 * @contact  group@swoft.org
 * @license  https://github.com/swoft-cloud/swoft/blob/master/LICENSE
 */
namespace Swoft\Db;

use Swoft\Log\Log;

/**
 * Class DbCoResult
 *
 * @package Swoft\Db
 */
class DbCoResult extends DbResult
{
    /**
     * @param array ...$params
     * @return mixed
     */
    public function getResult(...$params)
    {
        $this->recv(true, false);
        $result = $this->getResultByClassName();
        $this->release();

        foreach ($this->decorators ?? [] as $decorator) {
            $result = value($decorator($result));
        }

        Log::profileEnd($this->profileKey);
        return $result;
    }
}
~~~
以上可以清楚的看到getResult后，才拿到Result，并且进行release操作。

当然，这个坑是对使用者而言，我们看上面的代码，起始很容易想到一个点。只要getResult的时候才回去拿数据，那也就是说，在第一条查询执行后，我们先不getResult，第二条查询执行完后一起getResult，
来达到并发调用的效果。每次与DB通讯，都会进入协程调度，这样就节省了很大的网络IO开销。

3. 模型结构

这里的实体逻辑起始很简单，其中除了定义的参数，还有一个attrs存的老数据。这样在我们更新数据的时候，可以对比新老数据更新有变更的数据。
~~~
App\Models\Entity\User Object
(
    [id:App\Models\Entity\User:private] => 1
    [name:App\Models\Entity\User:private] => limx
    [roleId:App\Models\Entity\User:private] => 1
    [createdAt:App\Models\Entity\User:private] => 2018-01-09 15:13:28
    [updatedAt:App\Models\Entity\User:private] => 2018-01-09 15:13:28
    [attrs:Swoft\Db\Model:private] => Array
        (
            [id] => 1
            [name] => limx
            [roleId] => 1
            [createdAt] => 2018-01-09 15:13:28
            [updatedAt] => 2018-01-09 15:13:28
        )

)
~~~

4. 一个简单的模型缓存

[EntityCache](https://github.com/limingxinleo/swoft-entity-cache)
