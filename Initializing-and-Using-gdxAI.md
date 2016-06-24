尽管这个ai框架是作为libgdx的扩展包开始开发的, 但是它现在可以不要libgdx的环境也能跑. 为什么会这样？ 因为 [GdxAI](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/GdxAI.html) class 作为一个 [service locator](http://gameprogrammingpatterns.com/service-locator.html) 关联了3个 services, 每一个service实现了一个interface. 这些 services 提供了跟环境交互的方法. 它们是
- [Timepiece](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/Timepiece.html) 是一个 AI 时钟 这个钟给你当前时间和跟上次时钟脉冲的间隔时间 i.e., 用秒计的当前帧跟上一帧的时间间隔. 这是唯一的不用依赖环境的 service provider , 不论是不是跟libgdx一起用. 这是必须的因为 gdx-ai (比如 [MessageDispatcher](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/msg/MessageDispatcher.html), [Jump](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/steer/behaviors/Jump.html) steering behavior 和 [Wait](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/btree/leaf/Wait.html) task) 需要过去一帧的时间 并且 我们需要实现游戏暂停的功能. **在游戏循环中更新时间是你的工作而不是ai框架的. 你可以暂停时钟来实现游戏暂停的功能.**
- [Logger](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/Logger.html) 提供日志功能
- [FileSystem](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/FileSystem.html) 提供文件系统功能

如上所述 gdx-ai 内部用 service locator 让你能跟libgdx一起使用或者不跟libgdx一起使用.

另外 `GdxAI` service locator 在下述情况下能自动配置它自己:
- **Libgdx application**, 如果你在libgdx环境中 (不论你是什么后台) . 你要确保先初始化libgdx再装载 GdxAI class. 也就是说在 [ApplicationListener.create](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/ApplicationListener.html#create--) 函数被调用以前，你不要碰这个ai的任何部分. 在这种情况下, service providers 比如 `Logger` 和 `FileSystem` 会分别关联到 `Gdx.app` 和 `Gdx.files` . 
- **Non-libgdx desktop application**, 如果你不在libgdx环境中，但是后台是desktop. 这种情况下, libgdx jar 包在 classpath 但是你不用本地库 因为libgdx没有初始化. 注意 `Logger` service provider 实际上是一个 [NullLogger](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/NullLogger.html) 对象, 也就是说没有日志功能. 如果你要这个功能你就要设置给它一个 [StdoutLogger](https://libgdx.badlogicgames.com/gdx-ai/docs/index.html?com/badlogic/gdx/ai/StdoutLogger.html) 或者其他的实现对象, 比如 Slf4jLogger 或 其他.

另一方面, 如果你要在Android (或其他非desktop后台)但是又不是 libgdx 环境中使用 gdx-ai ，你就要自己搞定所有的设置.