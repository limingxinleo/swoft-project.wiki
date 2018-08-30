<p align="center">
    <a href="https://github.com/swoft-cloud/swoft" target="_blank">
        <img src="http://qiniu.daydaygo.top/swoft-logo.png?imageView2/2/w/300" alt="swoft" />
    </a>
</p>

## 注意事项
- Redis客户端尽量不适用select方法
> 因为协程下使用的客户端是CoRedis，所以每次执行Redis方法都会进入协程切换，所以你刚切换到其他db时，可能又会被其他请求拿到。但是他认为，这个Redis客户端还是停留在之前的db上。
