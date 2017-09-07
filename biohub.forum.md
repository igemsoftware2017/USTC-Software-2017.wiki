# Data Types and APIs

## Data Types

 + `*` 必填
 + `!` 只读
 + `?` 部分对象
 + `&`只写

（其余type参见RESTful API wiki）

**type Experience**

```javascript
{
    api_url!: URL,
    content: Article,
    author!: //如果为null则表示作者来自iGEM官网，非空则表示是本站作者
    {
        id: Number,
        username: String
    },
    post_set!:
    [
        URL
    ]
    brick!: Brick,
    brick_id*&: Number,
    title: String, //可为空
    author_name!: String, //当author为null时，这个可能有值（iGEM官网上的author信息）
	pub_time!: DateTime,
    up_vote_num!: Number,
	up_vote_users!:
    [
        {
        id: Number,
        username: String
        }
    ]
}
```

**type Brick**

```javascript
{
    api_url!: URL, //指向自身的URL
    document!: URL, //指向Article的detail-view的api url
    watch_users!: // ** DEPRECATING ** use standalone API instead
    [
        {
        id: Number,
        username: String
        }
    ]
    experience_set!:
    [
        URL //experience detail-view的api url
    ]
    seqFeatures!:
    [
        URL //seqFeature detail-view的api url
    ]
    name!: String,
    designer!: String,
    group_name!: String,
    part_type!: String,
    nickname!: String,
    part_status!: String,
    sample_status!: String,
    experience_status!: String,
    use_num!: Number,
    twin_num!: Number,
    assembly_compatibility!: String, //eg: "[true,true,true,true,true,false]" 分别对应官网上从左到右的六个方块
    parameters!: String,
    categories!: String,
    sequence_a!: String,
    sequence_b!: String,
    sub_parts!: String, //若为''则代表无sub_parts
    rate_score!: Float,
    rate_num!: Number,
    stars: Number,
    rate_users!: // ** DEPRECATING ** use standalone API instead
    {
        id: Number,
        username: String,
    }
}
```

**type Article**

可作为part页面的document，也可作为用户的一篇experience。

```javascript
{
    file_ids&: [Number], //当需要把上传过的文件关联到这个markdown文档时，需要提供已经上传过的文件的id
    text: String //markdown文本
}
```

**type Post**

experience下的评论。

```javascript
{
    id!: Number,
    author!:
    {
        id: Number,
        username: String
    }
    experience_id*&: Number, //只写，不会发送至前端
    experience!: Experience,
    content*: String, //注意这里没有提供markdown支持
    update_time!: DateTime,
    pub_time!: DateTime,
}
```

**type SeqFeature**

即官网Brick页面Sequence and Feature内，绘制每个“Ruler”所需的数据。

```javascript
{
    brick!: URL, //拥有该feature的brick detail-view 的 api url
    feature_type!: String,
    start_loc!: Number,
    end_loc!: Number,
    name!: String,
    reserve!: Boolean
}
```

**type Activity**

用户动态。

```javascript
{
    params!:{
        user!: String,
        expLink!?: URL,
        partName!: String,
        intro!?: String,
        score!?: String,
    },
    type!: Enum('Experience', 'Comment', 'Star', 'Rating', 'Watch'),
    acttime!: DateTime
}
```



# API

## API\<post\> /api/forum/posts/

posts（即为之前前端说的comments）

**Filters**

- `author` 值为用户名，将queryset限定为author指定的用户所发出的

**Operations**

- `list`
- `create` 需要登录
- `retrieve`
- `update` 只能对用户自己的post操作
- `patch` 只能对用户自己的post操作
- `delete` 只能对用户自己的post操作

以下为测试中的`list`方法返回的response内容供参考：

```json
{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 43,
            "experience": "http://testserver/api/forum/experiences/16/",
            "content": "15210",
            "update_time": "2017-08-09T05:13:30.126143Z",
            "pub_time": "2017-08-09T05:13:30.126633Z",
            "author": {
                "id": 31,
                "username": "abc"
            }
        },
        {
            "id": 44,
            "experience": "http://testserver/api/forum/experiences/16/",
            "content": "777777",
            "update_time": "2017-08-09T05:13:30.136942Z",
            "pub_time": "2017-08-09T05:13:30.137420Z",
            "author": {
                "id": 32,
                "username": "fff"
            }
        },
        {
            "id": 45,
            "experience": "http://testserver/api/forum/experiences/16/",
            "content": "test_test_test",
            "update_time": "2017-08-09T05:13:30.737706Z",
            "pub_time": "2017-08-09T05:13:30.737836Z",
            "author": {
                "id": 31,
                "username": "abc"
            }
        }
    ]
}
```


### `GET`/api/forum/experiences/\<experience\_id\>/posts/

获取id为experience\_id的某篇experience下的所有posts。

**Filters**

- `author `值为用户名，可以只查询某author发布的posts。

**Output**

`Page<Post>`

## API\<experience\> /api/forum/experiences/

**Filters**

- `author` 值为用户名，可以只查询某author发布的posts。

**Operations**

- `list`

  **Filters**

  - `short`

    为`true`时，只返回每条experience的id, title, author_name, author,  api\_url, brick（为对应的URL）。

    为`false`时，返回experience的全部内容。

- `create` 需要登录

- `retrieve`

- `update` 只能对用户自己的experience操作

- `patch` 只能对用户自己的experience操作

- `delete` 只能对用户自己的experience操作

以下为测试中`retrieve`方法返回的response内容供参考：

```json
{
    "id": 410,
    "api_url": "http://testserver/api/forum/experiences/410/",
    "content": {
        "text": "hahaha"
    },
    "author": {
        "id": 307,
        "username": "abc"
    },
    "brick": "http://testserver/api/forum/bricks/429/",
    "post_set": [],
    "up_vote_users": [
        {
            "id": 33,
            "username": "fff"
        },
        {
            "id": 34,
            "username": "bbb"
        }
    ],
    "title": "f**k",
    "author_name": "abc",
    "pub_time": "2017-08-17",
    "up_vote_num": 0
}
```

### `POST` /api/forum/experiences/\<experience\_id\>/up_vote/

对id为experience\_id的experience点赞。需要登录。

**Output**

- 200.成功
- 400.失败(如给自己点赞、当前用户已投票)

### `POST` /api/forum/experiences/\<experience\_id\>/cancel\_up\_vote/

对id为experience\_id的experience取消点赞。需要登录。

**Output**

- 200.成功
- 400.失败(自己之前没有投过)


### `GET` /api/forum/bricks/\<brick\_id\>/experiences/

获取id为brick\_id的某篇brick下的experiences列表。

**Filters**

- `author` 值为用户名，将queryset限定为author指定的用户所发表的

- `short`

  为`true`时，只返回每条experience的id, title, author_name, author,  api\_url。

  为`false`时，返回experience的全部内容。

**Output**

`Page<experience>`

## API \<Bricks\> /api/forum/bricks/

**Operations**

- `list`

	**Filters**

	- `name` 对应按关键字搜索Brick的功能。将过滤出名称以name开头的所有Brick。

 	 	**注**：`name`不包含`BBa_`。

	- `short`

  		为`true`时，只返回每个Brick的id, name, api\_url。

  		为`false`时，返回Brick的全部内容。


- `retrieve`

`list`方法所返回的结果，相当于多个`retrieve`所返回的结果组成的列表，外加分页信息：

```javascript
{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {    Brick1    },
        {    Brick2    },
        {    Brick3    },
      ]
}
```



以下是测试中`retrieve`方法返回的response内容供参考：

```javascript
{
    "id": 397,
    "api_url": "http://testserver/api/forum/bricks/397/",
    "document": {
        "text": "  \nGFP generator\n\nB0032.E0040.B0015\n\n  \n\n### Usage and Biology\n\ngfp tri-part; medium rbs\n\n  \n\n" //之后后端会消除空行
    },
    "watch_users": [],
    "rate_users": [
        {
            "id": 33,
            "username": "fff"
        },
        {
            "id": 34,
            "username": "bbb"
        }
    ],
    "experience_set": [
        "http://testserver/api/forum/experiences/372/",
        "http://testserver/api/forum/experiences/373/"
    ],
    "seqFeatures": [
        {
            "id": 1368,
            "brick": "http://testserver/api/forum/bricks/397/",
            "feature_type": "brick",
            "start_loc": 20,
            "end_loc": 739,
            "name": "E0040",
            "reserve": false
        },
        {
            "id": 1369,
            "brick": "http://testserver/api/forum/bricks/397/",
            "feature_type": "brick",
            "start_loc": 748,
            "end_loc": 827,
            "name": "B0010",
            "reserve": false
        },
        {
            "id": 1370,
            "brick": "http://testserver/api/forum/bricks/397/",
            "feature_type": "brick",
            "start_loc": 836,
            "end_loc": 876,
            "name": "B0012",
            "reserve": false
        },
        ...
    ],
    "name": "E0240",
    "designer": "Jennifer Braff",
    "group_name": "Antiquity",
    "part_type": "Reporter",
    "nickname": "GFP report",
    "part_status": "Released HQ 2013",
    "sample_status": "Sample In stock",
    "experience_status": "1 Registry Star",
    "use_num": 256,
    "twin_num": 2,
    "assembly_compatibility": "[true, true, true, true, true, false]",
    "parameters": "[[\"emission\", \"Green\"], [\"excitation\", \"\"], [\"tag\", \"None\"]]",
    "categories": "//classic/reporter/ret\n//plasmid/measurement",
    "sequence_a": "tcacaca...",
    "sequence_b": "agtgtgt...",
    "sub_parts": "B0032,E0040,B0010,B0012",
    "rate_score": "2.7",
    "rate_num": 0
}
```



### `GET` /api/forum/bricks/\<brick\_name\>/

从iGEM官网上爬取名称为brick\_name的Brick数据，保存至数据库，并返回Brick内容。

若该Brick已在数据库存在，则直接返回Brick内容，此时行为和\<Bricks\>的`retrieve`一样。

> 此条API与Bricks的retrieve形式上相同。retrieve末尾是`id`，而此条末尾是`brick_name`，如`I6101`。
>
> 但retrieve在未找到时只会返回404，而此条API在数据库找不到时会爬取。

**Output**

200 -> `Brick`

400 -> 官网不存在该Brick

500 -> 爬取过程中出错

### `POST` /api/forum/bricks/\<brick\_id\>/star/

star 此 brick。

**Output**

 + 400 -> `Fail` （失败，已 star）
 + 200 -> `OK`

### `POST` /api/forum/bricks/\<brick\_id\>/unstar/

unstar 此 brick。

**Output**

 + 400 -> `Fail` （失败，未 star）
 + 200 -> `OK`


### `POST` /api/forum/bricks/\<brick\_id\>/rate/

为id为brick\_id的brick打分。

**POST Data**

```javascript
{
    'score': 4.5 //注意保留一位小数即可
}
```

### `GET` /api/forum/bricks/\<brick\_id\>/watched\_users/
### `GET` /api/forum/bricks/\<brick\_id\>/starred\_users/
### `GET` /api/forum/bricks/\<brick\_id\>/rated\_users/

获得相关用户的列表，支持分页。

**Output**

 + 200 -> `Page<User>`

### `GET` /api/users/(\<id\>|me|n:\<username\>)/watched\_bricks/
### `GET` /api/users/(\<id\>|me|n:\<username\>)/starred\_bricks/
### `GET` /api/users/(\<id\>|me|n:\<username\>)/rated\_bricks/

获得某用户相关的 bricks，支持分页。

**Output**

 + 200 -> `Page<Brick>`

### `POST` /api/forum/bricks/\<brick\_id\>/watch/

关注某个Brick。

**Output**

200 -> `OK`

400 -> `Fail` （可能之前已经watch）

### `POST` /api/forum/bricks/\<brick\_id\>/cancel_watch/

取消关注某个Brick

**Output**

200 -> `OK`

400 -> `Fail` (该用户之前未关注)

### `GET` /api/forum/bricks/watched\_bricks/

列出某用户所关注的Bricks。其**Output**与\<Brick\> API的`list`相同。

**Filters**

- `username` **必填**。 值为用户名，限定为返回author指定的用户所关注的Brick。

- `short`

  为`true`时，只返回每个Brick的id, name, api\_url。

  为`false`时，返回Brick的全部内容。


## API \<Article\> /api/articles/

**Filters**

无

**Operations**

`retrieve`

## API \<Sequence Features\> /api/seq\_features/

**Filters**

无

**Operations**

`retrieve`

以下是测试中`retrieve`方法返回的response内容供参考：

```json
{
    "id": 2,
    "brick": "http://testserver/api/forum/bricks/2/",
    "feature_type": "brick",
    "start_loc": 166,
    "end_loc": 963,
    "name": "F1610",
    "reserve": false
}
```

### `GET` /api/forum/bricks/\<brick\_id\>/seq_features/

获取id为brick\_id的某个brick下的所有seq_features。（不是URL，直接返回分页形式的数据）

## API \<Activity\> /api/activities/

**Operations**

- `list`

	**Filters**

	- `user` 筛选获取用户名为user的所有activity。
    - `type` 筛选 type 为指定类型的 activity，多个 type 用逗号分割，大小写敏感。

  示例 `GET /api/activities/?user=user1&type=Rating,Watch`

**Output**

`Page<Activity>`

以下为测试中`list`方法返回的包含五种动态类型的列表：

```json
{
    "count": 5,
    "next": null,
    "previous": null,
    "results": [
        {
            "params": {
                "user": "abc",
                "expLink": "/api/forum/experiences/121/",
                "partName": "B0032",
                "intro": ""
            },
            "type": "Experience",
            "acttime": "2017-08-14T04:45:34.727102Z"
        },
        {
            "params": {
                "user": "abc",
                "expLink": "/api/forum/bricks/56/",
                "score": "2.9",
                "partName": "B0032"
            },
            "type": "Rating",
            "acttime": "2017-08-14T04:45:34.984775Z"
        },
        {
            "params": {
                "user": "abc",
                "expLink": "/api/forum/experiences/121/",
                "partName": "B0032",
                "intro": ""
            },
            "type": "Comment",
            "acttime": "2017-08-14T04:45:35.139352Z"
        },
        {
            "params": {
                "user": "another",
                "expLink": "/api/forum/experiences/121/",
                "partName": "B0032",
                "intro": ""
            },
            "type": "Star",
            "acttime": "2017-08-14T04:45:35.657219Z"
        },
        {
            "params": {
                "user": "another",
                "partName": "B0032"
            },
            "type": "Watch",
            "acttime": "2017-08-14T04:45:35.838033Z"
        }
    ]
}
```





# 更改

- 去掉工作室
## 对Part设计的更改
- 去掉创建者owner字段，因为Part不再由用户创建，而是本身存在于论坛。

- 扩充Part表的字段。包括名称，设计者，组名，描述文字，Ruler信息，Assemly Compability，Category，Parameters以及评分。

- 初始数据库中**不含有任何**igem官网的Part的描述条目。

- 前端设计“发起讨论”的按钮，在数据库没有该Part条目时显现。用户点击该按钮时，将该Part的描述以及实验经验(Experiences)从官网爬取至数据库。Experiences由后端从HTML转换为markdown格式。

- 每篇Part的各种描述信息均无法更改。但每个用户都可以针对每个Part上传自己的Experience，用户可以修改自己上传的Experience，无需版本控制。外来的和本站用户的Experiences一起存于数据库。

- 多个用户对一个Part的多篇Experience以标题形式附在Part之后。(类似豆瓣影评)

- 每篇Experience有5星评分。

- 每篇Experience附有Issue板块，设计类似论坛。

  只有一级评论(Comment对象)，评论可以被点赞。
# 细节更改

**Brick**

- 去除owner
- 若该Brick为Device：其所有subpart合为一字符串("J45993,B0032,J45014,B0010,B0012")。不用再区分内部subpart和外部subpart。因为所有的subpart是否存在于本站，均可以由“发起讨论”这套逻辑来管理。


# 旧设计
## 模块间联系

![relation_graph](http://home.ustc.edu.cn/~wscwdy/Selection_052.png)

> Lab Record, Documents, Commit Object实际上均为class Article，见forum/bio_models.py。
>

## 论坛设计

- 积块(Biobricks)



  - Part/Device

    - 描述

      _Public_:

      - **Bool** ispart 标记是Part还是Device
      - **text[title]** name
      - **Foreign Key** owner
      - **ManytoMany Field** followers
      - **text** short description
      - **text/image/file** Documents(可被请求更改) (related_name='brick_from_doc')
      - **text/image/file**: 实验记录(可被请求更改) (related_name='brick_from_record')

      _Private to Part_:

      - **text** Part type
      - **text** Part's sequence A
      - **text** Part's sequence B
      - **Foreign Key(to itself)** internal_part_to (related\_name='internal\_parts')

      _Private to Device_:

      - **text** external_Parts(按约定好的格式，如："BBa_K808013,BBa_K648028")

      > external_Parts: 未在本Web系统中登记的Part，可考虑在前端将其parse并计算出其在igem官网的URL。
      >
      > internal\_part\_to: 该part所属于的device，如果有的话。
      >
      > internal_part: 已在本Web系统中登记的Part，将直接由后端给出其信息页面的URL。
      >

    - 附属的讨论区

- 工作室

  - Studio

    - **text[title]** name  工作室名称，必须不与已有的studio name重复

    - **ManytoMany Field** users    指向User的ManytoMany Field， related_name='studios_from_user'

    - **Foreign Key** administrator   管理员，指向User的外键，比普通user多了将接受成员、清理成员的权限（工作室创建者将成为管理员），related_name='studios_from_admin'

         **注意：administrator与users应该是不兼容的，加了一个用户到administrator里面就不要再加到users里面了**

         **注意：创建studio的同时必须指定administrator，否则studio会被认为是没有user的studio而被清理。**

    - **text[content]** description  工作室描述

    - Thread

      - **text[title]** title  Thread的标题
      - **text[content]** content   内容
      - **Foreign Key** author   作者，指向User的外键
      - **DateTime** update_time   更新时间，指作者更新这个主题帖子的时间
      - **DateTime** pub_time   发布时间
      - **Bool** is_visible   是否能够被除了作者之外的人看到
      - **Bool** is_sticky   是否置顶
      - **Foreign Key** brick   指向Brick的外键
      - **Foreign Key** studio    所属的工作室，指向Studio的外键

       **注意：brick、studio二者必须有一个而且只能有一个有值。因为一个thread可以是隶属工作室在工作室内的，也可以是在brick下的类似issues的讨论。**

    - Post
      - **Foreign Key** thread  指向thread的外键
      - **Text** content   Post内容
      - **ForeignKey** author   作者，指向User的外键
      - **DateTime** update_time   更新时间
      - **DateTime** pub_time   发布时间
      - **Bool** is_visible   是否能够被除了作者之外的人看到
      - **Integer** up_vote_num  点赞数
      - **Integer** down_vote_num  点踩数
      - **Bool** is_comment   是否是一个评论 （这个field不用管，会由__init__自动处理）

    - Comment
      - **Foreign Key** thread  指向thread的外键
      - **Text** content   Post内容
      - **ForeignKey** author   作者，指向User的外键
      - **DateTime** update_time   更新时间
      - **DateTime** pub_time   发布时间
      - **Bool** is_visible   是否能够被除了作者之外的人看到
      - **Integer** up_vote_num  点赞数
      - **Integer** down_vote_num  点踩数
      - **Bool** is_comment   是否是一个评论  （这个field不用管，会由__init__自动处理）
      - **Foreign Key** reply_to
          回复对象，指向Post（comment在Model层次其实也是一个Post）的外键。设置了related_name="comments"





## Methods

- Studio

    - Thread

        + .hide()

            隐藏这个thread以及这个thread下的所有post、comment，使得他们不再对公众开放

        + .show()

            显示这个thread以及这个thread下的所有post、comment，对公众开放

        **注意：以下get_post_set_...三个方法是t.post_set.all/filter/get对应的替代方法。因为Comment继承了Post，在Models层面Comment也是Post，如果直接用t.post_set.all/filter/get，会同时获得comment而不只是thread下的post。**

        + .get\_post\_set\_all()

            获取这个thread的所有post (不会包含comment)

        + .get\_post\_set\_filter(*args, **kwargs)

            获取这个thread的所有post (不会包含comment)，并且能提供参数进行筛选

        + .get\_post\_set\_by(*args, **kwargs)

            获取这个thread的某一个post，提供参数进行选择

    - Post
        + .hide()

            隐藏这个post以及这个post下的所有comment，使得他们不再对公众开放

        + .show()

            显示这个post以及这个post下的所有comment，对公众开放

    - Comment
        + .hide()

            隐藏这个comment，使得他们不再对公众开放

        + .show()

            显示这个comment，对公众开放


## Signals

- hide\_attached\_posts() signal: pre_delete, sender=Thread

    当thread被删除时触发，隐藏这个thread下对应的所有post和comment。

- hide\_attached\_comments() signal: pre_delete, sender=Post

    当post被删除时触发，隐藏这个post下对应的所有comment。

- hide\_attached\_threads() signal: pre_delete, sender=Studio; pre_delete, sender=Part

    当part或者studio被删除时触发，隐藏这个part或者studio下对应的所有thread、post和comment。

- delete\_studio\_with\_no\_user\_\_m2m() signal: m2m_changed, sender=Studio.users.through

    当studio与user之间的manytomany关系发生改变时触发，如果是有remove动作，则判断studio的users、administrator是否为空，如果为空，删除掉studio。

    **注意：因为signal中无法获取采用clear()方法时移除的studio与user关系，故为了能正常清理没有user和administrator的studio，请不要使用clear()方法。**

- delete\_studio\_with\_no\_user\_\_del() signal: pre\_delete, sender=User

    当user被删除时触发，判断studio的users、administrator是否为空，如果为空，删除掉studio。

- delete\_studio\_with\_no\_user\_\_save() signal: post\_save, sender=Studio

    当studio有save的时候触发，判断studio的users、administrator是否为空，如果为空，删除掉studio。

    **注意：admin采用remove方式退出studio的时候，如admin.studios\_from\_admin.remove(studio)，须加上bulk=False参数，确保post\_save信号被触发。即改为：admin.studios\_from\_admin.remove(studio, bulk=False)。如果不是admin，而是普通的user，不用加这个参数。**
