<p align="center">
    <a href="https://github.com/swoft-cloud/swoft" target="_blank">
        <img src="http://qiniu.daydaygo.top/swoft-logo.png?imageView2/2/w/300" alt="swoft" />
    </a>
</p>

## 目录结构
~~~
www  WEB部署目录（或者子目录）
├─app                   项目文件
│ ├─Boot                自启进程（Server前置进程）
│ ├─Breaker             熔断器
│ ├─Commands            脚本
│ ├─Controllers         Http服务控制器
│ ├─Exception           异常
│ ├─Fallback            RPC Fallback处理
│ ├─Lib                 RPC 接口协议
│ ├─Listener            监听者
│ ├─Middlewares         中间件
│ ├─Models              模型
│ │ ├─Entity            模型实体层
│ │ └─Dao               模型Dao层
│ ├─Pool                连接池
│ ├─Process             自定义进程
│ ├─Services            RPC 接口实现层
│ ├─Tasks               任务
│ └─WebSocket           WS 控制器
├─bin                   启动脚本
├─config                项目配置
├─resources             静态资源
├─test                  单元测试
├─.env                  env支持配置文件
└─composer.json         composer定义文件
~~~
