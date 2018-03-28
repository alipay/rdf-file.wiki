
# FileMerger
| 方法 | 描述  |
| ----|:-----|
|void merge(MergerConfig config)|文件合并|

# MergerConfig
| MergerConfig参数设置 | 描述  |
| ----|:-----|
|setHeadFilePaths(List<String> headFilePaths)|合并头文件列表，同存储|
|setHeadFilePathHolders(List<PathHolder> headFilePaths)|合并头文件列表，可以不同存储|
|setBodyFilePaths(List<String> bodyFilePaths)|合并body文件列表，同存储|
|setBodyFilePathHolders(List<PathHolder> bodyFilePaths)|合并body文件列表，可以不同存储|
|setTailFilePaths(List<String> tailFilePaths)|合并尾文件列表，同存储|
|setTailFilePathHolders(List<PathHolder> tailFilePaths)|合并尾文件列表，可以不同存储|
|setExistFilePaths(List<String> existFilePaths)|合并已存在完整文件列表，同存储|
|setExistFilePathHolders(List<PathHolder> existFilePaths)|合并已存在完整文件列表，可以不同存储|
|setStreamAppend(boolean streamAppend)|合并的时候是否开启流合并|