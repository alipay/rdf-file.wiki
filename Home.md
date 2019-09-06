# 结构化文本文件
系统间交互方式有很多如rpc、message、http、webservice等，在金融机构、监管行之间数据交互一般是文件  
  
这种文件是文本文件且文件有特定的结构
1. 国标文件[开放式基金业务数据交换协议](http://www.chinaclear.cn/zdjs/jjzysjjhpt/201801/b1b2f4f2c98e4d20b67f40a0e526aaf0.shtml)下载附件后第5章描述了交互文件的格式， 通过组件的[FUND](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E5%86%85%E7%BD%AE%E5%8D%8F%E8%AE%AE%E4%B9%8Bfund)协议（格式）能够对国标文件进行处理
2. 非标文件是与国标文件相对而言的，如[SP](      https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E5%86%85%E7%BD%AE%E5%8D%8F%E8%AE%AE%E4%B9%8BSP)、[DE](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E5%86%85%E7%BD%AE%E5%8D%8F%E8%AE%AE%E4%B9%8BDE)或者用户自定义的协议（格式）  
   有了标准文件，为什么还要非标文件  
   标准文件有如下几个特点：  
   (1) 数据字段采用定长补位方式后难于阅读   
   (2) 数据字段采用定长补位方式后浪费空间  
   (3) 因为是标准，定义的文件内容冗余很多，能用到的字段也很少，存在不必要的空间浪费   
   所以非标文件是交互双方约定一种文件交互格式，即能节约空间，又能方便阅读
     
Rdf-File处理的结构化文本文件可以有head、body、tail三部分，完整数据之间通过换行符分割， 一条完整数据又可以有多个字段组成 

# 分布式环境下的文件处理
一：数据量大了以后，单机解析或者生成文件的效率就很低，需要通过集群处理
1. 机构过来的文件：我们先对文件进行分片，在利用集群集群处理分片文件
2. 给机构文件：分库分表数据，每个分表生成一个分片文件，最终合成一个完整文件  
   分布式环境下的文件处理原理图参考[集群环境文件处理](https://github.com/alibaba/rdf-file/wiki/%E9%9B%86%E7%BE%A4%E7%8E%AF%E5%A2%83%E6%96%87%E4%BB%B6%E5%A4%84%E7%90%86)  

二：分布式下文件处理需要分布式的文件存储  
1. 目前组件内部实现了NAS/OSS分布式的文件存储操作实现    
2. 同时也欢迎对其他分布式的文件存储操作实现的贡献，组件开放相关SPI通过插件可以实现  
 
# ORM映射
  说白了结构化的文本文件数据内容跟关系型数据库数据关系类似， 在对象与关系型数据库之间我们有hibernate、mybatis(ibatis)等orm框架做自动映射类型转换，同样在对象与文本数据之间Rdf-File起到了orm映射和类型转换的作用。

# 组件功能
1. 文件个性化参数配置
2. 文件读
3. 文件写
4. 文件切分
5. 文件合并
6. 文件多存储操作
7. 文件校验
8. 文件排序
9. 文件多协议（格式）支持
10. 用户自定义文件协议
11. 自动类型转换

# 组件接入
  [https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E6%8E%A5%E5%85%A5](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E6%8E%A5%E5%85%A5)

# 招聘
蚂蚁财富通用技术，base上海，欢迎各位加入！！！  
### 职位描述
1. 负责财富分布式金融计算平台研发方向，建设任务管控、并行计算、资源调度一体的计算系统，更好的支持财富各类分布式计算场景，例如余额宝收益计算、基金清算、金融量化计算等；
2. 持续优化金融分布式计算系统，达到业界领先的性能，以及优秀的用户使用体验。调研业界相关领先技术，规划平台架构演进。
3. 负责维护高质量技术、用户、架构文档及宣传资料，日常技术支持。定期开展培训及宣传。

### 职位要求
1. 扎实的java编程基础，熟练单元测试技术和TDD，精通Java EE、SOA、OSGI等相关技术；对各种开源的框架如Spring、Hibernate、iBatis等有深入的了解，对框架本身有过开发或重构者可优先考虑。
2. 熟练掌握JAVA编程，算法基础扎实，有三年以上大型系统设计和研发经验；有分布式系统研发经验者优先；
3. 具备实际的大数据业务开发经验以及良好的项目沟通和协调能力。
4. 熟悉Hadoop/HBase/Flink/Spark等开源大数据技术，对通用技术具备热情，在开源社区活跃者优先；
5. 具备良好的软件工程研发素质、具备优秀的系统架构设计能力。

简历投递到hongwei.quhw@antfin.com   

# 文档索引
1.[组件概览](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E6%A6%82%E8%A7%88)   
2.1 [组件使用--组件默认配置](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E9%BB%98%E8%AE%A4%E9%85%8D%E7%BD%AE)  
2.2 [组件使用--数据定义模板](https://github.com/alibaba/rdf-file/wiki/%E6%95%B0%E6%8D%AE%E5%AE%9A%E4%B9%89%E6%A8%A1%E6%9D%BF)     
2.3.1 [组件使用--组件内置协议--SP](      https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E5%86%85%E7%BD%AE%E5%8D%8F%E8%AE%AE%E4%B9%8BSP)   
2.3.2 [组件使用--组件内置协议--DE](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E5%86%85%E7%BD%AE%E5%8D%8F%E8%AE%AE%E4%B9%8BDE)   
2.3.3 [组件使用--组件内置协议--fund](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E5%86%85%E7%BD%AE%E5%8D%8F%E8%AE%AE%E4%B9%8Bfund)  
2.3.4 [组件使用--组件内置协议--fund_index](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E5%86%85%E7%BD%AE%E5%8D%8F%E8%AE%AE%E4%B9%8Bfund_index)   
2.4.1 [组件使用--代码示例--读文件--简单读取](https://github.com/alibaba/rdf-file/wiki/%E8%AF%BB%E6%96%87%E4%BB%B6%E4%B9%8B%E7%AE%80%E5%8D%95%E8%AF%BB%E5%8F%96)  
2.4.2 [组件使用--代码示例--读文件--汇总读取](https://github.com/alibaba/rdf-file/wiki/%E8%AF%BB%E6%96%87%E4%BB%B6%E4%B9%8B%E6%B1%87%E6%80%BB%E8%AF%BB)  
2.4.3 [组件使用--代码示例--读文件--分片读](https://github.com/alibaba/rdf-file/wiki/%E8%AF%BB%E6%96%87%E4%BB%B6%E4%B9%8B%E5%88%86%E7%89%87%E8%AF%BB)  
2.4.4 [组件使用--代码示例--读文件--单文件有序读](https://github.com/alibaba/rdf-file/wiki/%E8%AF%BB%E6%96%87%E4%BB%B6%E4%B9%8B%E5%8D%95%E6%96%87%E4%BB%B6%E6%9C%89%E5%BA%8F%E8%AF%BB)  
2.4.5 [组件使用--代码示例--读文件--多文件有序读](https://github.com/alibaba/rdf-file/wiki/%E8%AF%BB%E6%96%87%E4%BB%B6%E4%B9%8B%E5%A4%9A%E6%96%87%E4%BB%B6%E6%9C%89%E5%BA%8F%E8%AF%BB)    
2.4.6 [组件使用--代码示例--读文件--原始读](https://github.com/alibaba/rdf-file/wiki/%E8%AF%BB%E6%96%87%E4%BB%B6%E4%B9%8B%E5%8E%9F%E5%A7%8B%E8%AF%BB)  
2.4.6 [组件使用--代码示例--写文件--简单写入](https://github.com/alibaba/rdf-file/wiki/%E5%86%99%E6%96%87%E4%BB%B6%E4%B9%8B%E6%AD%A3%E5%B8%B8%E5%86%99)  
2.4.7 [组件使用--代码示例--写文件--汇总写入](https://github.com/alibaba/rdf-file/wiki/%E5%86%99%E6%96%87%E4%BB%B6%E4%B9%8B%E6%B1%87%E6%80%BB%E5%86%99)  
2.4.8 [组件使用--代码示例--文件切分](https://github.com/alibaba/rdf-file/wiki/%E6%96%87%E4%BB%B6%E5%88%87%E5%88%86)  
2.4.9 [组件使用--代码示例--文件合并](https://github.com/alibaba/rdf-file/wiki/%E6%96%87%E4%BB%B6%E5%90%88%E5%B9%B6)  
2.4.10 [组件使用--代码示例--文件校验](https://github.com/alibaba/rdf-file/wiki/%E6%96%87%E4%BB%B6%E6%A0%A1%E9%AA%8C)  
2.4.11 [组件使用--代码示例--文件排序](https://github.com/alibaba/rdf-file/wiki/%E6%96%87%E4%BB%B6%E6%8E%92%E5%BA%8F)   
2.4.12 [组件使用--代码示例--存储操作](https://github.com/alibaba/rdf-file/wiki/%E5%AD%98%E5%82%A8%E6%93%8D%E4%BD%9C)  
2.5.1 [组件使用--接口说明--FileFactory](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileFactory)   
2.5.2 [组件使用--接口说明--FileConfig](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileConfig)   
2.5.3 [组件使用--接口说明--StorageConfig](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BStorageConfig)  
2.5.4 [组件使用--接口说明--FileReader](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileReader)  
2.5.5 [组件使用--接口说明--FileWriter](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileWriter)  
2.5.6 [组件使用--接口说明--FileMerger](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileMerger)  
2.5.7 [组件使用--接口说明--FileValidator](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileValidator)  
2.5.8 [组件使用--接口说明--FileSorter](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileSorter)  
2.5.9 [组件使用--接口说明--FileStorage](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileStorage)  
2.5.10 [组件使用--接口说明--FileSplitter](https://github.com/alibaba/rdf-file/wiki/%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E%E4%B9%8BFileSplitter)  
2.6.1 [组件使用--编码建议--常量](https://github.com/alibaba/rdf-file/wiki/%E7%BC%96%E7%A0%81%E5%BB%BA%E8%AE%AE%E4%B9%8B%E5%B8%B8%E9%87%8F)     
3.1 [组件原理设计--组件架构](https://github.com/alibaba/rdf-file/wiki/%E7%BB%84%E4%BB%B6%E6%9E%B6%E6%9E%84)  
3.2 [组件原理设计--微内核+插件机制](https://github.com/alibaba/rdf-file/wiki/%E5%BE%AE%E5%86%85%E6%A0%B8-%E6%8F%92%E4%BB%B6%E6%9C%BA%E5%88%B6)   
3.3 [组件原理设计--协议布局扩展机制](https://github.com/alibaba/rdf-file/wiki/%E5%8D%8F%E8%AE%AE%E5%B8%83%E5%B1%80%E6%89%A9%E5%B1%95%E6%9C%BA%E5%88%B6)  
3.3.1 [组件原理设计--协议布局扩展机制--xml定义](https://github.com/alibaba/rdf-file/wiki/%E5%8D%8F%E8%AE%AE%E5%B8%83%E5%B1%80%E6%89%A9%E5%B1%95%E6%9C%BA%E5%88%B6%E4%B9%8Bxml%E5%AE%9A%E4%B9%89)  
3.3.2 [组件原理设计--协议布局扩展机制--Format](https://github.com/alibaba/rdf-file/wiki/%E5%8D%8F%E8%AE%AE%E5%B8%83%E5%B1%80%E6%89%A9%E5%B1%95%E6%9C%BA%E5%88%B6%E4%B9%8BFormat%E6%9C%BA%E5%88%B6)  
3.3.3 [组件原理设计--协议布局扩展机制--Function函数](https://github.com/alibaba/rdf-file/wiki/%E5%8D%8F%E8%AE%AE%E5%B8%83%E5%B1%80%E6%89%A9%E5%B1%95%E6%9C%BA%E5%88%B6%E4%B9%8BFunction%E5%87%BD%E6%95%B0)   
3.4 [组件原理设计--Processor机制](https://github.com/alibaba/rdf-file/wiki/Processor%E6%9C%BA%E5%88%B6)      
3.5 [组件原理设计--Resource机制](https://github.com/alibaba/rdf-file/wiki/Resource%E6%9C%BA%E5%88%B6)   
3.6 [组件原理设计--集群环境文件处理](https://github.com/alibaba/rdf-file/wiki/%E9%9B%86%E7%BE%A4%E7%8E%AF%E5%A2%83%E6%96%87%E4%BB%B6%E5%A4%84%E7%90%86)  
3.7 [组件原理设计--数据核对原理](https://github.com/alibaba/rdf-file/wiki/%E6%95%B0%E6%8D%AE%E6%A0%B8%E5%AF%B9)    
3.8 [组件原理设计--文件唯一性校验原理](https://github.com/alibaba/rdf-file/wiki/%E6%96%87%E4%BB%B6%E5%94%AF%E4%B8%80%E6%80%A7%E6%A0%A1%E9%AA%8C)    

# 成员技术博客
斩秋 [https://blog.csdn.net/quhongwei_zhanqiu](https://blog.csdn.net/quhongwei_zhanqiu)  