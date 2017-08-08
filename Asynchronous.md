biohub 有两个异步相关的模块：

 + [biohub.core.tasks](./biohub.core.tasks.md)：异步任务队列模块
 + [biohub.core.websocket](./biohub.core.websocket.md)：Websocket 模块，有浏览器-服务器双向通讯能力，可以辅助异步任务队列，也可以单独使用

这两个模块都需要用到 redis，若要使用并调试相关内容请先正确安装 redis。

`config.json` 中的相关配置：

 + `MAX_TASKS`: 最多可以同时执行的任务数目，默认为 `5 * 你的 CPU 数`。
 + `TASK_MAX_TIMEOUT`：最大超时秒数，默认为 `180`。
 + `REDIS_URI`：redis 的连接 URI，形如 `redis://:<password>@127.0.0.1:6379`。
