如果非要写mapreduce程序完成，则需要转化为两个maprecuce作业，第一个是wordcount，第二个是top K，第一个作业很简单，第二个作业的map阶段可使用大顶堆统计每片数据的top K，reduce阶段由一个task汇总top K的top K。优化点有：wordcount作业使用combiner减小map输出数据量，或者使用其他计算模型优化，比如spark、Tez等，这样，第一个作业的数据无需写到HDFS上，直接传递给第二个作业，可大大节省磁盘IO。

Partitioner的作用是决定Map Task产生的数据记录交给哪个Reduce Task处理。默认实现是：（key）mod R，其中R是Reduce Task个数。一般情况下，当需要按照key的一部分（不是全部，比如key的前三个字节）进行partition，或者按照key范围进行partition时，需要自定义Partitioner。

Combiner位于Map Task中，相当于local reducer，通常跟Reducer逻辑一样，作用是对Map Task数据进行局部汇总或者规约，以减少数据输出量。



参考链接
--
http://www.10tiao.com/html/518/201311/10000030/1.html


