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

# Data Types and APIs

## Data Types

**type Experience**

```javascript
{
    api_url!: URL,
    content!: URL, // 指向Article的detail-view的api url
    author!: //如果为null则表示作者来自iGEM官网，非空则表示是本站作者
    {
        id: Number,
        username: String
    },
    content_data: Article,
    brick!: URL, //指向该Experience所属Brick的detail-view的api url
    brick_id: Number,
    title: String, //可为空
    author_name: String, 
    update_time!: DateTime,
    rate_score!: Float,
    rate_num!: Number,
    rate_users!:
    {
        id: Number,
        username: String,
    }

}
```

**type Brick**

```javascript
{
    api_url!: URL, //指向自身的URL
    document!: URL, //指向Article的detail-view的api url
    star_users!:
    [
        {
        id: Number,
        username: String
        }
    ]
    watch_users!:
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
    assembly_compatibility!: String, //eg: "[true,true,true,true,true,false]" 分别对应官网上从左到右的五个方块
    parameters!: String,
    categories!: String,
    sequence_a!: String,
    sequence_b!: String,
    sub_parts!: String, //若为''则代表无sub_parts
}
```

**type Article**

可作为part页面的document，也可作为用户的一篇experience。

```json
{
    file_ids: [Number], //根据文件是否要入库，选填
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
        id: String,
        username: String
    }
    experience_id: Number, //只写，不会发送至前端
    experience!: URL //该Post所在的experience的detail-view api url
    content: String,
    update_time!: DateTime,
    pub_time!: DateTime,
    up_vote_num!: String,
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

## API

### API\<post\> /api/forum/posts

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
            "up_vote_num": 0,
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
            "up_vote_num": 0,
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
            "up_vote_num": 0,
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



### /api/forum/posts/\<post\_id\>/up_vote

对id为post\_id的post点赞。需要登录。

**Output**

- 200.成功
- 400.失败(如给自己点赞、当前用户已投票)

### /api/forum/posts/\<post\_id\>/cancel\_up\_vote

对id为post\_id的post取消点赞。需要登录。

**Output**

- 200.成功
- 400.失败(自己之前没有投过)

### /api/forum/experiences/\<experience\_id\>/posts/

获取id为experience\_id的某篇experience下的所有posts。

**Filters**

- `author `值为用户名，将queryset限定为author指定的用户所发出的

**Output**

`Page<Post>` 

### API\<experience\> /api/forum/experiences

**Filters**

- `author` 值为用户名，将queryset限定为author指定的用户所发出的

**Operations**

- `list`

  **Filters**

  - `short` 

    为`true`时，只返回每条experience的id, title, author_name, api\_url。

    为`false`时，返回experience的全部内容。

- `create` 需要登录

- `retrieve`

- `update` 只能对用户自己的experience操作

- `patch` 只能对用户自己的experience操作

- `delete` 只能对用户自己的experience操作

以下为测试中`retrieve`方法返回的response内容供参考：

```json
{
    "id": 21,
    "api_url": "http://testserver/api/forum/experiences/21/",
    "content": "http://testserver/api/forum/articles/22/",
    "author": {
        "id": 32,
        "username": "abc"
    },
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
    "brick": "http://testserver/api/forum/bricks/18/",
    "title": "hhh",
    "author_name": "",
    "pub_time": "2017-08-10",
    "rate_score": "3.5",
    "rate_num": 2
}
```



### /api/forum/experiences/\<experience\_id\>/rate

为id为experience\_id的experience打分。

**Output**

400: Bad request

200: OK

### /api/forum/bricks/\<brick\_id\>/experiences/

获取id为brick\_id的某篇brick下的experiences列表。

**Filters**

- `author` 值为用户名，将queryset限定为author指定的用户所发出的

- `short` 

  为`true`时，只返回每条experience的id, title, author_name, api\_url。

  为`false`时，返回experience的全部内容。

**Output**

`Page<experience>`

### API \<Bricks\> /api/forum/bricks

**Filters**

- `name` 对应按关键字搜索Brick的功能。将过滤出名称以name开头的Brick组成的queryset。

  **注**：`name`不包含`BBa_`。

**Operations**

- `list`
- `retrieve`

以下是测试中`retrieve`方法返回的response内容供参考：

```json
{
            "id": 75,
            "api_url": "http://testserver/api/forum/bricks/75/",
            "document": "http://testserver/api/forum/articles/67/",
            "star_users": [
                {
                    "id": 63,
                    "username": "abc"
                }
            ],
            "watch_users": [],
            "experience_set": [
                "http://testserver/api/forum/experiences/48/",
                "http://testserver/api/forum/experiences/49/"
            ],
            "seqFeatures": [
                "http://testserver/api/forum/seq_features/108/",
                "http://testserver/api/forum/seq_features/109/",
                "http://testserver/api/forum/seq_features/110/",
                "http://testserver/api/forum/seq_features/111/",
                "http://testserver/api/forum/seq_features/112/",
                "http://testserver/api/forum/seq_features/113/",
                "http://testserver/api/forum/seq_features/114/",
                "http://testserver/api/forum/seq_features/115/",
                "http://testserver/api/forum/seq_features/116/",
                "http://testserver/api/forum/seq_features/117/"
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
            "sequence_a": "tcacacaggaaa...",
            "sequence_b": "agtgtgtccttt...",
            "sub_parts": "B0032,E0040,B0010,B0012"
        }
```



### /api/forum/bricks/\<brick\_name\>/

从iGEM官网上爬取名称为brick\_name的Brick数据，保存至数据库，并返回Brick内容。

若该Brick已在数据库存在，则直接返回Brick内容，此时行为和\<Bricks\>的`retrieve`一样。

> 此条API与Bricks的retrieve形式上相同。retrieve末尾是`id`，而此条末尾是`brick_name`，如`I6101`。
>
> 但retrieve在未找到时只会返回404，而此条API在数据库找不到时会爬取。

**Output**

200 -> `Brick`

400 -> 官网不存在该Brick

500 -> 爬取过程中出错



### API \<Article\> /api/articles/

**Filters**

无

**Operations**

`retrieve`

### API \<Sequence Features\> /api/seq\_features/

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




## APIs

### POST /api/forum/new_thread/

#### Input

```json
{
    title*: String,
    content*: String,
}
```

#### Output

- 403: 未登录
- 200 -> `String = 'OK'`

### \<API\> /api/forum/threads/\<thread\_id\>

#### Notes

若未登录，返回404

\<id\>可用`me`替换，以访问当前登录用户的信息。

#### Filters

> 典型用途：按标题或内容对thread进行搜索

- title
- content

#### Operations

- create


- list

  > list需要复写，加上过滤掉其他工作室的帖子
  >
  > 其他工作室的内容不应被看到

- update

  > 更新某个帖子，需要检查当前登入用户

- retrieve

  > 查看某个帖子

- patch? 未必需要

- delete

  > 需要检查当前登入用户是否拥有这个帖子

### \<API\> /api/forum/posts/\<post\_id>/

- create

  > 重写`create()`?

### \<API\> /api/forum/comments/\<comment\_id\>

### \<API\> /api/forum/invitations 

/api/forum/invitations/listmine

/api/forum/invitations/listothers

将query\_set过滤成只含有与自己有关的邀请。

#### operations:

- create
- update
- retrieve
- list

> 有两种list操作。显示自己的邀请和显示别人对自己发的邀请。

### \<API/> /api/forum/parts



### function-based APIs

- /api/forum/quit\_studio

  退出工作室，对应函数quit\_studio

- /api/forum/invite\_to\_studio

  ```
  POST data:
  user_id 邀请人id
  invited_user_id_list (如:"27,35,69") 被邀请的用户id列表
  ```

  由”邀请其他人进入工作室“功能触发，做两件事情：

  - 创建一个或多个invitation对象

    (新写一个model。该model包括：

    - 邀请人
    - 被邀请人
    - **邀请至的studio的外键**
    - 邀请目前状态：待回复、已同意，可以不用写拒绝状态)

  - 发送一个notice?(可选)

  用户界面有”邀请“这一通知栏。该栏目有“invitations from me”, "invitations to me"两块区域，从invitation model获取数据，同时也要获取studio\_id，之后同意时有用。

  点击同意按钮时触发调用：

- /api/forum/agreed\_to

  ```
  POST data:
  "user_id" 当前登陆的用户唯一id
  "<studio_id>"
  ```

  后端检查数据有效性，即检查是否确实存在一个invitation对象，邀请user\_id进入id为studio\_id的工作室，如果为真，则调用内部函数add\_to\_studio

## Internal functions

- add\_to\_studio(user, studio)

- exit\_studio(user, studio)

- update\_record(commit\_obj, part)

  同意更新时直接调用，将part对应的实验记录替换为commit\_obj

- update\_doc(commit\_obj, part)

  同意更新时直接调用，将part对应的描述文档替换为commit\_obj

- add\_file\_to\_article

参数未多想。

## 媒体的上传与存储

  - 可通过**上传**或**指明外链**两种方式添加媒体(目前媒体仅为文件、图片)。由用户上传的媒体，会返回媒体新的URL。之后仅讨论用户上传的媒体。

  - 文件、图片本身可集中存储于服务器的一个目录下。

  - 尽管在文档中会用URL的方式很方便地定位到媒体，但还需要“媒体库”来保留对这些媒体的引用。否则，一旦用户在改动文档过程中，从文章里删去了图片地址，此图片将无法被追踪。

  - 媒体逻辑上的存放位置可为：

    - 用户媒体库
    - 文档(Part的描述文档和实验记录两种)的媒体库
    - 文档的提交对象的媒体库

    > 后两个在操作过程中实为同一类。
    >
    > 一个媒体对象可属于多个媒体库。

    用户媒体库可用于发帖和撰写文档，若用于撰写文档，使用的媒体也会加入到文档的媒体库。

## 文档类型

  文档均由markdown组织，均可插入图片、文件。
  图片和文件在文档内都只是作为URL。文档有以下两种类型：

- Part描述文档/实验记录
  作为公共编辑的正式文档，既包括作者贡献的媒体，也包括其他用户被同意贡献的媒体，故应具有独立的媒体库。即当用户从自己的媒体库删除该图片时，该文档的媒体库仍保留图片索引，文档内的图片不会删除。
- 论坛/Issue内的Thread、Post、Comment
  作为非正式的发言，只有自己可更改。故其图片与文件仅来自用户自己的媒体库，用户删除媒体库中的图片/文件时，该发言中的图片/文件也会失效。

## 关于版本更新的数据类型

- **修改请求**

  包含用户，时间等轻量级信息，同时引用两种提交对象中的一种。
  Part作者的修改请求也算在内，该修改请求引用的提交对象就是文档本身。此种情况时，修改请求被无条件同意。

  被Part作者同意的修改请求将会关联到某篇实验记录(多对一)，每篇实验记录以列表形式显示针对它的修改请求，作为提交历史。

- **提交对象**

  分为对Part描述文档的提交对象，和对实验记录的提交对象
  包含：

  文档修改内容(在此设计中为改动后的整篇文档内容)。这包括引用的图片，文件。

## 文档更新机制 

这里文档指实验记录和Part描述文档。

媒体库存在于每个用户、每个文档和每个文档的提交对象，其实质为该用户、该文档、该提交对象对媒体(自己上传的文字，图片)的引用。
某用户对文档提出修改时，自动生成一个**修改请求**(即包含修改者，时间等轻量级信息)，并从原文档克隆出一个**提交对象**，它的媒体库与原文档的相同。该用户即可开始编辑这个提交对象。

> 用户在撰写修改内容时，媒体有三种添加方式：外链、从用户自己的媒体库添加、上传至提交对象的媒体库。后两个方式都会使提交对象的媒体库拥有这个媒体。

提交对象将保持存储，在作者同意此修改之前，可被提交用户多次修改或删除。

若作者同意此修改，Part对象所关联的文档(Part的描述文档或实验记录)更改为此提交对象。且在相应的**修改请求**中做标记，表明已生效，便于之后展现提交历史。同意过后的提交对象作为正式文档，不能再修改，只能再次克隆出新的提交对象。

## 媒体是否应该保持存储的判断逻辑

**Boolean** should\_exist = 存在于至少一个文档引用它**||**存在于至少一个修改请求对应的提交对象引用它

可以在用户删除实验记录、提交对象时检测该图片是否需要删除掉。
