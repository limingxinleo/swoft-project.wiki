<p align="center">
    <a href="https://github.com/swoft-cloud/swoft" target="_blank">
        <img src="http://qiniu.daydaygo.top/swoft-logo.png?imageView2/2/w/300" alt="swoft" />
    </a>
</p>

## 控制器

1. 新建控制器
~~~
$ bin/swoft gen:controller api
Class data: 
{
    "name": "api",
    "suffix": "Controller",
    "namespace": "App\\Controllers",
    "className": "ApiController",
    "prefix": "/api",
    "idVar": "{id}"
}
Target File: /Users/limx/Applications/php/swoft/swoft-project-test/app/Controllers/ApiController.php

Now, will write content to file, ensure continue ?
Please confirm (yes|no)[default:yes]: 
OK, write successful!
~~~

生成的控制器如下

~~~php
<?php
/**
 * This file is part of Swoft.
 *
 * @link https://swoft.org
 * @document https://doc.swoft.org
 * @contact group@swoft.org
 * @license https://github.com/swoft-cloud/swoft/blob/master/LICENSE
 */

namespace App\Controllers;

use Swoft\Http\Server\Bean\Annotation\Controller;
use Swoft\Http\Server\Bean\Annotation\RequestMapping;
use Swoft\Http\Server\Bean\Annotation\RequestMethod;
// use Swoft\View\Bean\Annotation\View;
// use Swoft\Http\Message\Server\Response;

/**
 * Class ApiController
 * @Controller(prefix="/api")
 * @package App\Controllers
 */
class ApiController{
    /**
     * this is a example action. access uri path: /api
     * @RequestMapping(route="/api", method=RequestMethod::GET)
     * @return array
     */
    public function index(): array
    {
        return ['item0', 'item1'];
    }
}

~~~

- Swoft的路由全部从注解上获取
- 控制器方法返回的数据需要为array或者Response
- 注解上可以对入参可以设置Validator

2. 格式化返回值
通常，我们的返回值都是有一定格式的，比如返回如下json
~~~json
{
    "code": 0,
    "data": {
        "id": 1
    }
}
~~~

data里的才是我们正常的数据，这就需要一个format来格式化这个数组。
这里，就讲一下Swoft的Response、Bean和Inject。

使用Swoole加速常规FPM框架的同学都知道，当我们把swoole_http_server的Response放到单例里时，一旦在我们的业务代码里牵扯到协程切换，
单例的Response可能就被其他请求覆写，从而导致当前的Request拿不到返回值。
这里，很常规的一个解决办法就是Response的单例，要不协程ID进行绑定。

这里我们实现一个HttpServer的Response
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

namespace App\Core\HttpServer;

use App\Core\Constants\ErrorCode;
use Swoft\Bean\Annotation\Bean;
use Swoft\Core\RequestContext;
use Swoft\Http\Message\Server\Response as HttpServerResponse;

/**
 * @Bean()
 * Class Response
 * @author  limx
 * @package App\Core\HttpServer
 */
class Response
{
    /**
     * 返回成功的数据
     * @author limx
     * @param array $data
     * @return HttpServerResponse
     */
    public function success($data = null): HttpServerResponse
    {
        $response = RequestContext::getResponse();
        return $response->json([
            'code' => ErrorCode::SUCCESS,
            'data' => $data
        ]);
    }

    /**
     * 返回失败的数据
     * @author limx
     * @param      $code
     * @param null $message
     * @return HttpServerResponse
     */
    public function fail($code, $message = null): HttpServerResponse
    {
        if (empty($message)) {
            $message = ErrorCode::getMessage($code);
        }
        $response = RequestContext::getResponse();
        return $response->json([
            'code' => $code,
            'message' => $message
        ]);
    }
}

~~~

这里的逻辑很简单，我们封装了两个方法，分别是success和fail，方法体里面拿到对应协程ID的Response，
然后我们返回一个设置了JSON的Response。

然后我们实现一个BaseController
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

namespace App\Controllers;

use Swoft\Bean\Annotation\Inject;

/**
 * Class BaseController
 * @package App\Controllers
 */
class BaseController
{
    /**
     * 注入自定义Response
     * @Inject()
     *
     * @var \App\Core\HttpServer\Response
     */
    protected $response;
}
~~~

把我们刚刚写的Response注入进来。这样当我们的控制器继承BaseController后，就可以直接使用以下代码返回固定格式的数据了。
~~~
return $this->response->success($data);
~~~

同理，我们也可以在我们自定义的控制器里，注入其他的类，比如模型Dao层，通过Dao来控制Entity。

3. 检验入参

大多数时候，我们希望我们的入参检测与逻辑层分开处理。这里Swoft给了我们一套基于注解的入参检测。

比如以下代码，我们通过注解Number和Strings来检验 test.id 和 test.name的合法性，如果不合法，会根据注解中设置的模板返回错误。
合法，则运行控制器方法中的逻辑。

~~~
/**
 * @Number(name="test.id", max=10)
 * @Strings(name="test.name", default="limx")
 * @RequestMapping(route="json", method=RequestMethod::POST)
 */
public function json(Request $request)
{
    $id = $request->json('test.id');
    $name = $request->json('test.name');

    return $this->response->success([$id, $name]);
}
~~~