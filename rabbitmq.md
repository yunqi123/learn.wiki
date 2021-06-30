应用解耦
异步增速
削峰填谷

一、rabbitmq的工作模式

不同的工作模式：即消息的路由策略和方式（消息的分发方式）
1.简单模式：一个生产者对应一个消费者，内部使用默认的交换机（可以理解为没有交换机）
  一条消息只能被一个消费者消费

2.工作模式：多个消费者监听同一个队列，一条消息只能被其中的某一个消费者消费，消费规则为轮询方式。
  一个生产者对应多个消费者（一个队列），消费者为竞争关系，消息被消费后就会从队列中删除，即一条消息只会被一个消费者消费
  对于任务过重或任务较多情况下使用工作队列可以任务处理的速度
  例如1000条消息，多个消费者处理，可以提高处理速度
  不需要交换机

3.发布/订阅模式：消息为广播，可被所有消费者接收到。引入交换机，交换机类型为fanout类型， 每一个消费者单独监听自己的队列，每一个消费者都能收到同一条消息。
  一个生产者对应多个消费者（多个队列），生产者和队列之间增加了路由的机制(交换机)
  生产者将消息发送给交换机，交换机再把消息路由分发给不同的队列，消费者监听队列获取消息
  交换机只负责转发消息，不具备存储消息的能力，因此没有与交换机绑定的队列或者不符合转发规则的队列，消息将会丢失
  常见的交换机有四种：
    1）Fanout：广播，将消息转发给所有绑定到交换机的队列
    2）Direct：定向，把消息转发给符合指定routing key的队列
    3）Topics：通配符，把消息转发给符合指定routing pattern（路由规则）的队列
    4）headers：参数匹配，将消息转发给符合指定参数的队列

4.Routing 路由模式：交换机类型为direct类型，每一个消费者监听自己的队列，消息的routing key和队列的routing key一致时，消息可被队列接收
  队列与交换机的绑定，不再是任意绑定，而是指定一个routing key
  要求队列在与交换机进行绑定时，要绑定routing key，消息会转发到对应routing key的队列。交换机的类型必须为direct
  生产者在向交换机发送消息时，也必须指定消息的routing key
  交换机不再把消息交给每一个绑定的队列，而是根据消息的routing key进行判断，只有队列的routing key与消息的routing key完全一致，才会接受到消息
    例子：不同级别的日志信息，分发不同的消费者

5.Topics通配符模式：交换机类型为topic，routing key由多部分组成时，用点分隔，让路由的配置更加灵活，可以实现pub/sub、routing功能
        *.news.#
  *：一个单词
  #：0或多个单词
     例如：除了error级别的信息外，来自订单系统的所有信息都需要监控，即routing key由两部分组成，系统名称  日志级别
           所有来自订单系统order的信息存入数据库，所有error级别的日志也存入数据库
           则队列要绑定以下两个通配routing key
           #.error
           order.#

6.RPC模式


二、可靠性（生产者和rabbitmq之间） 发送方发送消息给broker的可靠性保障

1.确认模式 confirm：生产者和exchange之间
  确认模式，步骤：
    1）交换机确认模式开启：connectionFactory中开启publisher-confirms="true"
    2）在rabbitmqTemplate定义confirmCallback回调函数

2.退回模式 return： exchange和queue之间（没有符合条件的routing key等）
  当消息发送给exchange后，exchange路由到queue时候时，才会执行 returnCallback
  步骤：
    1）开启回退模式 connectionFactory中开启publisher-returns="true"
    2）rabbitmqTemplate设置returnCallback
    3）rabbitmqTemplate设置exchange处理消息的模式
       如果消息没有路由到queue，则丢弃消息（默认的处理方式）
       如果消息没有路由到queue，返回给消息的发送方（即执行 returnCallback）


三、consumer ACK 消费端收到消息后的确认方式，broker（中间件）发送消息给消费端的可靠性的保障
有三种方式  connectFactory设置

 1.自动确认：acknowledge="none" (默认)
   当消费者收到消息后，消费者会给broker一个自动回执，不管消息处理成功与否。

 2.手动确认： acknowledge="manual"
   等待业务处理没有问题的时候再去手动调用代码的方式去通知 broker消息收到。
   如果业务处理失败或者出现异常，可以做一些额外的操作，如： 让broker重新发送消息
   步骤：
     1)设置acknowledge="manual"
     2)让监听器类实现 ChannelAwareMessageListener
       如果消息成功处理，则调用channel basicAck()签收
       如果消息处理失败，则调用channel的 basicNack()拒绝签收，broker重新发送给consumer

 3.根据异常情况确认： acknowledge="auto" （使用麻烦）
   根据抛出异常的类型判断需要做何种操作

四、消费端限流
1.consumer 限流机制
  1)确保consumer ack机制为手动确认
  2)listener-container 配置属性 pprefect=1
    消费端每次从broker拉取一条消息来消费，直到确认消息处理完毕后，才会继续拉取下一条消息

五、TTL(Tile To Live 存活时间/过期时间)
   当消息到达存活时间后，还没有被消费，会被自动清除
   rabbitmq可以对消息设置过期时间，也可以对整个队列（queue）设置过期时间（队列里的所有消息都被清除 ）
     例如：订单支付时间倒计时

     如果设置了消息的过期时间，也设置了队列的过期时间，这条消息以时间短的为准
     如果两者都进行了设置，以时间短的为准

     消息过期后，之后消息在队列的顶端，才会判断其是否过期（移除掉），即消息的过期时间比队列的过期时间短时，当消息在队列的中部，此条消息也不会被移除


 1.队列统一过期
   在队列指定参数x-message-ttl
   <rabbit:queue id="test_queue_ttl" name="test_queue_ttl">
        <!--设置队列的参数-->
        <rabbit:queue-arguments>
            <!--x-message-ttl指队列的过期时间-->
            <entry key="x-message-ttl" value="10000" value-type="java.lang.Integer"></entry>
        </rabbit:queue-arguments>
    </rabbit:queue>

 2.消息单独过期
  生产者在发送消息时进行配置
  可参看 QosProducer
  当该消息在队列的头部时（消费时），会单独判断这一消息是否过期

、死信队列 DLX （Dead Letter Exchange 死信交换机）
  当消息称为Dead Message后，可以重新被发送到另一个交换机，这个交换机就是DLX
    例如：队列可以绑定一个交换机，如果队列中的消息到达过期时间后还没有被消费掉，可以通过这个交换机再发送给另一个队列，从而可以被绑定队列的消费端消费掉，这个交换机就叫做DLX

 1.消息在什么情况下会成为死信
   1）队列消息长度到达限制
      队列满了后，再接收到消息就会成为死信
   2）消费者拒接消费消息，basicNack/baskReject，并且不把消息重新放入原目标队列 requeue=false
   3）原队列存在过期设置，当消息到达超时时间未被消费

 2.队列如何绑定死信交换机
   给队列设置参数：x-dead-letter-exchange、x-dead-letter-routing-key
   x-dead-letter-exchange：死信交换机的名称
   x-dead-letter-routing-key：死信所在队列给交换机发送信息时指定的routingKey(此时队列相当于生产端)

    1）.声明正常的队列test_queue_dlx和交换机test_exchange_dlx
    2）.声明死信队列queue_dlx和死信交换机exchange_dlx
    3）.正常队列绑定死信交换机
       设置两个参数：
         x-dead-letter-exchange 死信交换机名称
         x-dead-letter-routing-key 发送给死信交换机的routingKey
    4）.为了让正常队列可以有消息成为死信，队列需设置一些参数
       设置队列的过期时间ttl x-message-ttl
       设置队列的长度现在 x-max-length


六、延迟队列
   延迟队列，即消息进入队列后，不会被立即消费，只有到达指定时间后，才会被消费
   例如：
      订单超过30分钟未支付会被取消
      新用户注册成功7天后，发送短信问候
        实现方式
         1）定时器
         2）延迟队列
            订单系统发送订单到延迟队列，延迟队列30分钟后将消息发送给库存系统，让库存信息判断订单状态

 1.rabbit未提供延迟队列的功能
   可以使用 ttl+死信队列组合实现延迟队列的效果
   延迟队列效果的实现：消费者监听的是死信队列
 2.