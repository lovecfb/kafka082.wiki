Welcome to the kafka082 wiki!
# # # # 6、OPERATIONS（操作、运营）

下面是一些关于将kafka作为真实的生产系统使用中的一些用法和经验。请发送给我们任何你知道的额外的小技巧。

6.1 Basic Kafka Operations（基本的kafka操作）
这部分将会回顾在kafka集群上最常见的操作。本节中回顾的所有工具都可以在kafka发行版的bin/目录下找到，并且每个工具都将在没有参数的情况下打印所有可能的命令行选项的详细信息。

Adding and removing topics（添加/移除topic）
你可以手动添加一个topic，或者当数据第一次被发布到一个不存在的topic上时，自动创建topic。如果topic是自动创建的，那么该topic将会使用默认的topic配置，那么此时你可能需要优化默认的配置。

Topics的添加和修改使用topic tool：
> bin/kafka-topics.sh 
--zookeeper zk_host:port/chroot 
--create 
--topic my_topic_name 
--partitions 20 
--replication-factor 3 
--config x=y

replication-factor：(复制因子）控制了有多少个服务器将复制所写的每条消息。如果你的复制因子为3，那么即使两台服务器挂掉了，你仍然可以访问，最大允许挂掉的机器是replication-factor减1。我们建议你复制因子为2或者3，这样可以保证你恢复挂掉的机器而不会影响数据的消费。

Partitions：(分区数)控制topic将被分成多少个日志。这里有几个分区数的影响。首先，每个分区必须完全分配在一台服务器上。因此，如果您有20个分区，那么完整的数据集（以及读取和写入负载）将由不超过20个服务器（不计算副本）处理。最后，分区数会影响到您的消费者的最大并行度。在前面的概念部分中更详细地讨论了这一点。

在命令行上添加的配置覆盖了服务器所拥有的默认配置，比如应该保留时间数据的长度。here记录了每个topic配置的完整集合。

Modifying topics（修改主题）
您可以使用topic tool来修改topic的配置或者topic的分区。添加分区你可以这样做：
> bin/kafka-topics.sh 
--zookeeper zk_host:port/chroot 
--alter 
--topic my_topic_name 
--partitions 40 
需要注意的是，分区的一个用例是按照语义对数据进行分区，并且增加新的分区不会改变现有数据的分区，因此在这种情况下，增加新的分区，可能会用户形成干扰。请注意，分区的一个用例是语义分区数据，并且增加分区不会改变现有数据的分区，因此如果依赖于该分区，这可能会干扰用户。也就是说，如果数据是通过hash（key）% number_of_partitions来划分的，那么这个分区就有可能通过添加分区来进行洗牌，但是kafka不会尝试以任何方式自动重新分配数据。

添加配置：
> bin/kafka-topics.sh 
--zookeeper zk_host:port/chroot 
--alter 
--topic my_topic_name 
--config x=y

删除配置：
> bin/kafka-topics.sh 
--zookeeper zk_host:port/chroot 
--alter 
--topic my_topic_name 
--deleteConfig x

删除一个topic：
> bin/kafka-topics.sh 
--zookeeper zk_host:port/chroot 
--delete 
--topic my_topic_name

Topic的删除操作默认是关闭的，你可以在Server配置中开启它。
delete.topic.enable=true
kafka当前版本不支持减少一个topic的分区数量或者修改一个topic的副本因子。

Graceful shutdown（正常关机）
Kafka集群会自动地检测任何的broker关闭或者失败，并为该机器上的partition选择新领导人（broker）。这将发生在服务器出现故障时，或者是为了维护或配置更改而故意降低。对于后来的案例，Kafka支持一种更优雅的机制来停止服务器，然后关掉进程。当服务器被优雅地停止时，它有两个优化，它将利用以下优势：
1、它将把所有的日志同步到磁盘，以避免在重新启动时需要进行任何日志恢复（例如，验证日志尾部所有消息的校验和）。日志恢复需要时间，因此这种操作加速了（下次）有意的重新启动。
2、在关掉kafka服务之前，
在关闭之前，它会将服务器的任何分区迁移到其他副本。这将使领导层的转移速度更快，并将每个分区不可用的时间减少到几毫秒。





Balancing leadership（领导能力的平衡）

