# Abacus Restful API

----

register name: api:biohub

## Abacus Data Structure:

 * **Models**

|属性|类型|备注|
|:----|:----|:----|
|id|Integer|ID|
|user|User|所有者|
|tag|String|Tag,下载文件时的文件名称|
|descriable|String|描述|
|create_date|Date|创建时间|
|shared|Boolean|是否共享|
|status|Integer|当前状态(参看下表)|
 * **Status Constants**

|名称|数值|类型|备注|
|:----|:----|:----|:----|
|ERROR|-1|Integer|处理出现错误|
|TO_BE_START|0|Integer|刚刚建立，等待上传文件|
|UPLOADED|1|Integer|文件上传完成|
|QUEUING|2|Integer|排队等待处理|
|PROCESSING|3|Integer|正在处理|
|FINISHED|4|Integer|处理完成|

## URL

#### **ERROR MSG Constants**

|名称|数值|类型|备注|
|:----|:----|:----|:----|
|ACCESS_DENY_MSG|'Access denied!'|String|没有访问权限|
|NONE_ABACUS_MSG|'No such abacus was found!'|String|找不到相应的Abacus|
|STATE_IN_BLOCK_MSG|'Abacus state is not ready,please wait it finished or ask administrator for help!'|String|Abacus操作方法当前不被允许|
|WRONG_OCCURRED_MSG|'Some wrong occurred,please ask administrator for help'|String|未知错误|

----

### upload_file

上传链接，```method = POST```
* 参数：
```
{'data' : 
		[
      	  [
           TAG(String, default ""),
           DESCRIBLE(String, default ""), 
           SHARED(Boolean),
           CALCULATE(Boolean)
          ],
        ]
}

with request.FILES.getlist('files')  FILE(File)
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
        ]
 }
```

----

### edit

修改链接，```method = POST```
* 参数：
```
{'data' : 
		[
      	  [  
           ID(Integer),
           TAG(String, default ""),
           DESCRIBLE(String, default ""), 
           SHARED(Boolean),
           CALCULATE(Boolean)
          ],
        ]
}

with request.FILES.getlist('files')  FILE(File)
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
        ]
 }
```

----

### action
处理链接，```method = ['GET', 'POST']

```
{'method' : METHOD, 
 'data' : [ID(Integer), ]
}
METHOD 可以为：['get_download_file', 'get_status', 'calculate', 'delete_file', 'list_abacus', ]
当METHOD = 'list_abacus'时 : data数据域无用不过不可缺少，

```
|URL|请求类型|功能|返回值|
|:----|:----|:----|:----|
|get_download_file|```METHOD.GET```|获得下载地址|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean), URL(String), ERRORMSG(String)], ]}```|
|get_status|```METHOD.GET```|查询当前状态|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean), STATUS(Integer), ERRORMSG(String)], ]}```|
|calculate|```METHOD.POST```|请求计算|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean),  STATUS(Integer), ERRORMSG(String)], ]}```|
|delete_file|```METHOD.POST```|删除|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean),  STATUS(Integer), ERRORMSG(String)], ]}```|
|list_abacus|```METHOD.GET```|获取所有ABACUS信息，按时间排序，最后添加的在最前面|```{'data' : [[INDEX(Integer), ID(Integer), SUCCESS(Boolean), STATUS(Integer), TAG(String), DESCRIABLE(String), CREATE_DATE(Date)], ERRORMSG(String)], ]}```|

* URL为下载链接，可以直接访问下载，不过也可以利用```download/ + id```下载
----

### download
下载链接，```method = GET```

* 参数：
  ```id - Integer```
  
 * 返回：
   - 成功:
   ```python
   # 当abacus.tag为空串时，filename将会为'download.zip'，其余情况不会对其进行文件名是否合法的检查
   file_name = abacus.tag + '.zip'
   HttpResopnse(file_stream, content_type='APPLICATION/OCTET-STREAM')
   ```
   - 失败:
   ```
   HttpResponse(ERROR_MSG)，如果文件未找到，返回Http404()
   ```