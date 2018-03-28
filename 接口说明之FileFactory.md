FileFactory是Rdf-File组件入口，通过FileFactory创建文件处理所需的工具对象

|FileFactory创建工具 | 参数对象 | 描述  |
| ------------------|:-----| :-----|
| FileReader | FileConfig |创建文件读工具|
| FileWriter | FileConfig |创建文件写工具|
|FileMerger |FileConfig|创建文件合并工具|
| FileValidator | FileConfig |创建文件校验工具|
| FileSorter |FileConfig|创建文件排序工具|
| FileStorage | StorageConfig |创建文件存储操作工具|
| FileSplitter | StorageConfig |创建文件分割工具|