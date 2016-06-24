- [The Concept of Messages](#the-concept-of-messages)
- [Dispatching a Message](#dispatching-a-message)
- [Multiple Recipients](#multiple-recipients)
- [Return Receipt](#return-receipt)
- [Updating the Dispatcher](#updating-the-dispatcher)
- [Receiving a Message](#receiving-a-message)
- [Telegram Providers](#telegram-providers)
- [Saving and Restoring Pending Messages](#saving-and-restoring-pending-messages)


好游戏都是事件驱动的.  有了事件处理, 每个实体可以做他们日常的工作直到收到事件. 如果事件是相关的, 实体就可以做出反应.
智能实体可以用这个机制相互交流.

## The Concept of Messages ##

本质上, 一个消息是一个可枚举的类型. 但是, 问题是这些数字在不同系统中有公共的语义, 所以提供了一个共同的interface.
高层次上, 一条消息是一个数据结构 包含 像 _sender_, _recipient_, _time stamp_, 和 其他信息. 这种数据结构叫做 **telegram**.
有2种telegrams: 
- **Immediate Telegrams**: 立即发送. 非常简单直观，没啥好讲的.
- **Delayed Telegrams**: 延迟发送. 邮局收到以后保留直到指定时间才发送, 它使用定时器. 可以自己给自己发, 也叫 **event timer**（你就不用自己维护定时器了）.

你可以 _send 一个 telegram_ 给游戏里面的任何实体或者系统.
比如, 如果一个 character 打了一个 enemy,  `Attacked` 消息就被发给那个 enemy 然后 那个 enemy 对这个消息做出反应. 通过这样的方式, 深度 AI 就能实现. 更重要的是, 这种技术使得整个游戏事件驱动, which is important for efficiency reasons.


## Dispatching a Message ##

创建/分发/管理 telegrams 由这个 class 来实现 [MessageDispatcher](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/MessageDispatcher.html).

你可以同时实例化多个邮局, 但是如果你全局只要一个邮局你可以用 singleton class [MessageManager](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/MessageManager.html). 也就是说下面的所有 `messageDispatcher` 都可以被替换为 `MessageManager.getInstance()` 单例.

你要发消息，你就调用 [dispatchMessage](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/MessageDispatcher.html#dispatchMessage-float-com.badlogic.gdx.ai.msg.Telegraph-com.badlogic.gdx.ai.msg.Telegraph-int-java.lang.Object-int) 像这样
````java
	messageDispatcher.dispatchMessage(
		delay,               // Immediate message if <= 0; delayed otherwise
		sender,              // It can be null
		recipient,           // It can be null, see the "Multiple Recipients" section below
		messageType,         // Any user-defined int code
		extraInfo,           // Optional data accompanying the message; it can be null
		needsReturnReceipt); // Whether the sender needs the return receipt or not
````
这里 _delay_ 用秒计. MessageDispatcher 用这些信息创一个 [Telegram](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html), 要么被立即发送 (如果 delay  <= 0) 或 放在一个队列里 (如果 delay  > 0) 待时发送.

为了方便有很多重载的 `dispatchMessage` . 它们只有一个入口参数是必须的，就是 `messageType`. 

### Multiple Recipients ###
如果你的消息没有收件人，那么这个消息就会被送给所有监听同类型消息的实体. 实体可以跟邮局注册或者取消监听.
看下面例子.
````java
// Lets the agent listent to msgCode
messageDispatcher.addListener(agent, msgCode);

// Lets the agent listent to the given selection of msgCodes
messageDispatcher.addListener(agent, msgCode1, msgCode2, ...);

// Removes msgCode from the interests of the agent
messageDispatcher.removeListener(agent, msgCode);

// Removes the given msgCodes from the interests of the agent
messageDispatcher.removeListener(agent, msgCode1, msgCode2, ...);

// Removes all the agents listening to msgCode
messageDispatcher.clearListeners(msgCode);

// Removes all the agents listening to the given selection of msgCodes
messageDispatcher.clearListeners(msgCode1, msgCode2, ...);

// Removes all the agents listening to any message type
messageDispatcher.clearListeners();
````

### Return Receipt ###
当所有收件人处理完消息后邮局可以立刻发一个回执给寄件人. 回执跟原始消息一样，除了这几个地方不同:
- [returnReceiptStatus](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#returnReceiptStatus) 设为 [RETURN_RECEIPT_SENT](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#RETURN_RECEIPT_SENT)
- [sender](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#sender) 设为 MessageDispatcher
- [receiver](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#receiver) 设为原始寄件人

其他地方，比如 [message](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#message) and [extraInfo](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#extraInfo), 不变. 

回执可以让寄件人释放 `extraInfo` (我们假设这些资源是池的).

注意
- 回执一般用于延迟寄件. 因为对于立即寄件的情况，你寄件以后可以立马释放资源 `extraInfo`.
- 如果寄件人和收件人是同一个人, 在同一帧内会收到2个邮件: 第一个就是原件 带`returnReceiptStatus` 是 [RETURN_RECEIPT_NEEDED](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#RETURN_RECEIPT_NEEDED), 第二次在所有收件人都收件以后 带 `returnReceiptStatus` 是 [RETURN_RECEIPT_SENT](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegram.html#RETURN_RECEIPT_SENT). 第二次就是回执，你可以释放资源. 


### Updating the Dispatcher ###
每步时钟邮寄会处理邮件队列通过 [MessageDispatcher.update()](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/MessageDispatcher.html#update--) 这个函数看队列头，然后看要不要发送.
The following call
````java
	messageDispatcher.update();
````
**必须放在游戏的主心跳循环** 来正确及时的处理邮件.
注意，邮局内部使用 [GdxAI.getTimepiece()](https://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/GdxAI.html#getTimepiece--) 得到时间并进行处理. 这意味着
- 如果你忘了更新时钟，那么邮件不会寄送.
- 时钟要在邮局之前更新.

## Receiving a Message ##

当收件人受到一个消息的时候 (一个 [Telegraph](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegraph.html)), 它的函数 [handleMessage(telegram)](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/Telegraph.html#handleMessage-com.badlogic.gdx.ai.msg.Telegram-) 被调用.
这个函数返回一个boolean表示消息是不是被处理了.

**IMPORTANT NOTE:**
- **Pooling:**
邮件是池的，所以可以复用. 那么 **你要持有消息的句柄**.

## Telegram Providers ##

In event driven games, new agents might want to gather informations of specific types as soon as they are created (or as soon as they start listening to that type of event) as well as during their whole lifecycle. When registering, a `Telegraph` cannot access some informations without hard references to the sources of those informations:
- informations carried by `Telegram` dispatched before its registration
- informations held by other agents 

A [TelegramProvider](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/TelegramProvider.html) allows the `MessageDispatcher` to provide newly registered `Telegraph` with immediate `Telegram`. 
Providers can register and unregister their ability to provide informations for specific message types. The following methods allow you to manage provider's abilities:
````java
// Lets the provider respond when a new Telegraph starts listening to msgCode
messageDispatcher.addProvider(provider, msgCode);

// Lets the provider respond when a new Telegraph starts listening to msgCode1, msgCode2, ...
messageDispatcher.addProviders(provider, msgCode1, msgCode2, ...);

// Removes all the providers
messageDispatcher.clearProviders();

// Removes all the providers responding to new Telegraph listening to msgCode
messageDispatcher.clearProviders(msgCode);

// Removes all the providers responding to new Telegraph listening to msgCode1, msgCode2, ...
messageDispatcher.clearProviders(msgCode1, msgCode2, ...);
````

When a new `Telegraph` starts listening to a specific type of message, the `TelegramProvider` can decide to provide or not extra information that will be **immediately** delivered to the `Telegraph` by the `MessageDispatcher`.
````java
	Object provideMessageInfo (int msg, Telegraph receiver);
````
... when returning `null`, there's no `Telegram` dispatch to the `Telegraph` by the `TelegramProvider`.


## Saving and Restoring Pending Messages ##
Some games need to save a snapshot of the level at a given time `T` so it can be loaded later. In this situation you have to serialize and deserialize the status of the queue at time `T`, i.e. its pending messages. 

You can save pending messages with the following code
````java
	messageDispatcher.scanQueue(new PendingMessageCallback() {
		@Override
		public void report (float delay, Telegraph sender, Telegraph receiver, int message, Object extraInfo) {
			// Here you can serialize the pending message.
			// Notice that pending messages are reported in any particular order.
		}
	});
````
To restore pending messages on deserialization you can simply add them to the queue through the [dispatchMessage](http://libgdx.badlogicgames.com/gdx-ai/docs/com/badlogic/gdx/ai/msg/MessageDispatcher.html#dispatchMessage-float-com.badlogic.gdx.ai.msg.Telegraph-com.badlogic.gdx.ai.msg.Telegraph-int-java.lang.Object-) method as usual. 