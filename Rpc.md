<p align="center">
    <a href="https://github.com/swoft-cloud/swoft" target="_blank">
        <img src="http://qiniu.daydaygo.top/swoft-logo.png?imageView2/2/w/300" alt="swoft" />
    </a>
</p>

## RPC 使用

1. RPC服务提供方

首先完成接口文件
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
namespace App\Lib;

use Swoft\Core\ResultInterface;

/**
 * Interface DemoServiceInterface
 * @package App\Lib
 * @method ResultInterface deferVersion()
 */
interface DemoServiceInterface
{
    public function version();
}
~~~

其次完成接口实现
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
namespace App\Services;

use App\Lib\DemoServiceInterface;
use Swoft\Rpc\Server\Bean\Annotation\Service;
use Swoft\Core\ResultInterface;

/**
 * Class DemoService
 * @Service()
 * @method ResultInterface deferVersion()
 * @package App\Services
 */
class DemoService implements DemoServiceInterface
{
    public function version()
    {
        return '1.0.0';
    }
}
~~~

这样，当服务方启动server的时候，就会同时启动RPC Server。

2. RPC调用方

接口文件同上

完成熔断器。这里有RPC熔断的一些配置，比如失败几次等待。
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
namespace App\Breaker;

use Swoft\Sg\Bean\Annotation\Breaker;

/**
 * Class DemoServiceBreaker
 * @Breaker("demo")
 * @package App\Breaker
 */
class DemoServiceBreaker extends ServiceBreaker
{
    /**
     * @var string 服务名称
     */
    public $serviceName = 'demoService';
}
~~~

完成熔断Fallback，这里的Fallback和接口实现一样，都需要实现接口定义的方法。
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
namespace App\Fallback;

use App\Lib\DemoServiceInterface;
use Swoft\Sg\Bean\Annotation\Fallback;
use Swoft\Core\ResultInterface;

/**
 * Class DemoServiceFallback
 * @Fallback("demoFallback")
 * @method ResultInterface deferVersion
 * @package App\Fallback
 */
class DemoServiceFallback implements DemoServiceInterface
{
    public function version()
    {
        return '1.0.0.fallback';
    }
}
~~~

最后一步就是，让你的客户端知道服务方在哪里，所以需要定义服务连接池。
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

namespace App\Pool;

use App\Pool\Config\DemoServicePoolConfig;
use Swoft\Bean\Annotation\Inject;
use Swoft\Bean\Annotation\Pool;
use Swoft\Rpc\Client\Pool\ServicePool as SwoftServicePool;

/**
 * the pool of user service
 *
 * @Pool(name="demo")
 */
class DemoServicePool extends SwoftServicePool
{
    /**
     * @Inject()
     *
     * @var DemoServicePoolConfig
     */
    protected $poolConfig;
}
~~~

同理连接池的配置，也要搞一下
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

namespace App\Pool\Config;

use Swoft\Bean\Annotation\Bean;
use Swoft\Bean\Annotation\Value;

/**
 * the config of rpc default service
 *
 * @Bean()
 */
class DemoServicePoolConfig extends ServicePoolConfig
{
    /**
     * the name of pool
     *
     *
     * @Value(env="${DEMO_SERVICE_NAME}")
     * @var string
     */
    protected $name = '';

    /**
     * the addresses of connection
     *
     * <pre>
     * [
     *  '127.0.0.1:88',
     *  '127.0.0.1:88'
     * ]
     * </pre>
     *
     * @Value(env="${DEMO_SERVICE_URL}")
     * @var array
     */
    protected $uri = [];
}
~~~

RPC调用时，我们只需要将接口注入进来即可
~~~
/**
 * @Reference(name="demo", fallback="demoFallback")
 * @var DemoServiceInterface
 */
private $demoService;
~~~

> 注意，客户端注入的name就是连接池的name，客户端注入的fallback是Fallback定义的name

3. 服务注册与发现

当我们配置好第三方服务注册中心，并开启自动注册，服务提供方就可以把自身提供的服务注册到服务中心里。
~~~dotenv
AUTO_REGISTER=true
~~~

而客户端将连接池配置$useProvider设置为true，即可从服务中心里获取对应服务的IP和端口。
