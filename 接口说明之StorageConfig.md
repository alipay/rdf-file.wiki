# 一： StorageConfig
|属性 | 值 | 描述  |
| -------|:-----| :-----|
| storageType |nas/oss|指定存储类型组件实现了nas/oss, 业务可扩展|
| param |Map<String, Object>|组件给插件透传一些值， 如oss存储实现需要提供账号信息，nas存储只需要指定类型即可|

# 二：Oss扩展配置
oss存储插件的实现，需要指定oss相关配置信息  
param通过指定key透传  
```
StorageConfig storageConfig = new StorageConfig(FileOssStorageContants.STORAGE_OSS);
storageConfig.addParam(OssConfig.OSS_STORAGE_CONFIG_KEY, ossConfig);
```

ossConfig 参数列表

|参数key | 必填 | 描述  |
| -------|:-----| :-----|
| bucketName |是|oss 命令空间|
| endpoint |是|oss 访问地址|
| accessKeyId |是|oss 访问key|
| accessKeySecret |是|oss 访问密钥|
| ossTempRoot |否|写文件时OSS本地文件根目录 写文件时会先写在本地再上传到OSS OSS本地目录为：tempRoot + OSS路径，默认值是：/home/admin/logs/ossLocal/|
| ossBigFileSize |否|oss大文件上传采用并发上传，默认大文件size是1G|
| ossAppendSizeLimit |否|追加上传的次数没有限制，文件大小有限制，默认上限为5GB|