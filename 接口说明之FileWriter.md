| 方法 | 描述  |
| :----|:-----|
|void writeHead(Object headBean)|写入头部信息, 传入一个javabean对象或者map|
|void writeRow(Object rowBean)|写入一行记录, 传入一个javabean对象或者map|
|void writeTail(Object tailBean)|写入尾部信息, 传入一个javabean对象或者map|
|void writeLine(String line)|直接写入一行字符串|
|Summary geSummary()|获取写入的汇总信息|
|void close()|关闭流|