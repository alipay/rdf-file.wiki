| 方法 | 描述  |
| ----|:-----|
|<T> T readHead(Class<?> requiredType)|将读取的头，转换成指定类型 不能是接口|
|<T> T readRow(Class<?> requiredType)|读取body数据并将每行数据转换成指定类型，不能是接口|
|String readLine()|读取一行数据，不做解析转换|
|Summary getSummary()|获取汇总字段，FileConfig.summaryEnable=false时抛异常|
|void close()|关闭流|