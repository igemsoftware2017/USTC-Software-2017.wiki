# Abacus Restful API

----

 * **ABACUS除下载操作```download_file```外，其余操作必须要求用户已经登录**
 * **所有ABACUS的操作，均以ABACUS的ID作为唯一标识**
 * **ABACUS Restful API被设计成支持同时操作多个ABACUS，各个ABACUS相互独立，发生错误互不影响**
 * **当用户操作某个ABACUS时，会自动检查是否存在该ABACUS以及是否具有相关权限，以及处理逻辑是否正常**
 * **ABACUS如果```upload```时```CALCULATE == True```可能会耗费一点时间**
 * **当且仅当ABACUS在```get_status```时返回状态为```Abacus.FINISHED```才可下载**
 * **当ABACUS的状态处于```Abacus.QUEUING```或者```Abacus.PROCESSING```，不允许```calculate```该ABACUS和改变他的上传文件以及```delete```**
 * **ABACUS出现错误后，可以允许用户重新计算ABACUS**

----

## Data Types

 + ```*``` 必填
 + ```!``` 只读
 + ```?``` 部分对象

### type DateTime
字符串。 如： ```2017-8-15 11:40:30```

### type Abacus

```javascript
{
    id!:Integer
    tag:String | ''
    descriable:String | ''
    create_date!:DataTime
    shared:Boolean
    status!:Integer
}
```

 * **Status Constants**

|名称|数值|类型|备注|
|:----|:----|:----|:----|
|ERROR|-1|Integer|处理出现错误|
|TO_BE_START|0|Integer|刚刚建立，等待上传文件|
|UPLOADED|1|Integer|文件上传完成|
|QUEUING|2|Integer|排队等待处理|
|PROCESSING|3|Integer|正在处理|
|FINISHED|4|Integer|处理完成|

 * **Models**

|属性|类型|备注|
|:----|:----|:----|
|id|Integer|ID|
|user|User|所有者|
|tag|String|Tag,下载文件时的文件名称|
|descriable|String|描述|
|create_date|DateTime|创建时间|
|shared|Boolean|是否共享，仅用于下载共享|

## API
----
使用json交换数据。

### GET /api/abacus/index/
返回abacus主键面

### POST /api/abacus/upload/
上传文件。需以 ```multipart/form-data``` 的形式提交，文件的字段名为 ```file```。允许多文件上传无文件应置None
示例表单：
```
<form action="#" method="post" enctype="multipart/form-data">
    <input type="file" name="file">
</form>
```
js文件数据部分示例：
```
$.ajax({
         "data":'{
            "data":[[
                    tag(String),descriable(String),shared(Boolean),calculate(Boolean),has_file(Boolean)
                    ],
                    ...
                   ]
         }'  #json格式
         "files":[file1,file2]
```

 返回：
```
{'data' :
        [
            [
             INDEX(Integer),   #表次序0,1,2...
             ID(Integer, on error -1), 
             SUCCESS(Boolean), 
             ERRORMSG(String)
             ], 
             ...
        ]
 }
```

----

### POST /api/abacus/edit/

* 参数：
js文件数据部分示例：
```
$.ajax({
         "data":'{
            "data":[[
                    id(Integer),tag(String),descriable(String),shared(String),calculate(Boolean),has_file(Boolean)
                    ],
                    ...
                   ]
         }'  #json格式
         "files":[file1, file2, ...]
```

* 返回：
```
{'data' :
	[
            [
             INDEX(Integer), 
             ID(Integer, on error -1), 
             SUCCESS(Boolean), 
             ERRORMSG(String)
             ], 
            ...
        ]
 }
```

----

### /api/abacus/action/
处理链接，```method = ['GET', 'POST']```

js文件数据部分示例：
```
$.ajax({
         "data":'{
            "method":METHOD(String)
            "data":[id0, id1, id2, ...]
         }'  #json格式

METHOD 可以为：['get_download', 'get_status', 'calculate', 'delete', 'list', ]
当METHOD = 'list'时 : data数据域虽无用但不能没有！
```

|METHOD|请求类型|功能|返回值|示例|
|:--------|:--------|:--------|:--------|:--------|
|get_download|```METHOD.GET,METHOD.POST```|获得下载地址，返回的地址被quote，访问时需要unquote|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean), URL(String), ERRORMSG(String)], ]}```|```http://localhost:8000/api/download_file/?id=888``` <br /> ```http%3A//localhost%3A8000/api/download_file/%3Fid%3D888```
|get_status|```METHOD.GET,METHOD.POST```|查询当前状态|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean), STATUS(Integer), ERRORMSG(String)], ]}```|
|calculate|```METHOD.GET,METHOD.POST```|请求计算|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean),  STATUS(Integer), ERRORMSG(String)], ]}```|
|delete|```METHOD.GET,METHOD.POST```|删除|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean),  STATUS(Integer), ERRORMSG(String)], ]}```|
|list|```METHOD.GET,METHOD.POST```|获取所有ABACUS信息，按时间排序，最后添加的在最前面|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean), STATUS(Integer), TAG(String), DESCRIABLE(String), CREATE_DATE(Date)], SHARED(Boolean), ERRORMSG(String)], ]}```|

* URL为下载链接，可以直接访问下载，不过也可以利用```域名 + '/api/abacus/download_file/?id=' + str(id)```下载，例如```http://127.0.0.1:8000/api/abacus/download_file/?id=888```
----

### GET /api/abacus/download_file/

js文件数据部分示例：
```
$.ajax({
         "id":id(int)  #Query Parameters
```
  
 * 返回：
   - 成功:
   ```python
   # 当abacus.tag为空串时，filename将会为'download.pdb'，其余情况不会对其进行文件名是否合法的检查
   file_name = abacus.tag + '.pdb'
   HttpResopnse(file_stream, content_type='APPLICATION/OCTET-STREAM')
   ```
   - 失败:
   ```
   HttpResponse(ERROR_MSG)，如果文件未找到，返回HttpResponse('File not found!Please recalculate this abacus!')
   ```
   
## 流程图
   ![流程图](http://img.blog.csdn.net/20170815165336872?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvbTBfMzc3MzYyNzc=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

注：如有疑问，可找兰英杰和李思健。