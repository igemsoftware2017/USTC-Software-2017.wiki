# Biobrick Restful API

register name: `api:biobrick`

__Note__: Biobrick只读，不可更改。如果需要加入更改功能以后再说。

## serializer

`serializer.data` 的 fields:

* `part_name`
* `sequence`: DNA 序列
* `short_desc`: 短描述
* `description`: 长描述，虽然有些 biobrick 的 `description` 比 `short_desc` 还短
* `uses`: 使用数
* `urlset`: 一个字典，包含三个 keys: `part`, `related_parts` 与 `gb_download`。其中 `urlset['part']`是 biobrick 在 parts.igem.org 官网的 url。

**API Modify:** 不再提供单独的 highlight 域，而是直接返回 highlight 结果。

## retrieve

功能: 通过pk（即 `part_id`）检索某个 biobrick，似乎更没有什么用的功能。

url: /api/biobricks/\<pk\>/

register name: `api:biobrick:biobrick-detail`

method: get

参数: 没参数

返回格式:

若成功: 状态码200, 格式同[serializer](#serializer)

若不成功: 状态码视情况而定……

```javascript
{
    detail: String // 出错信息
}
```

## type Biobrick

```javascript
{
    part_name: String,
    sequence: String,
    short_desc: String,
    description: String,
    uses: Number,
    urlset: {
        part: URL, // 官网 Part URL
        related_parts: URL,
        gb_download: URL // .gb 文件 URL
    },
    ac: { // RFC 标准
        10: Boolean,
        12: Boolean,
        21: Boolean,
        23: Boolean,
        25: Boolean,
        1000: Boolean
    },
    ruler: {
        seq_features: Array of {
            type: String,
            first: Number,
            last: Number,
            label: String,
            reverse: Number
        },
        sub_parts: Array of {
            id: Number,
            short_name: String,
            nick_name: String,
            icon_url: URL
        },
        part_id: Number
    }
}
```

## list

功能: 列出已有的 biobricks。不知道这个功能有什么用，不想要可以去除。

url: /api/biobricks/

register name: `api:biobrick:biobrick-list`

method: get

参数:

* `order`: 可选，表示 biobricks 排列顺序。可选值为`'part_name'`（按照 biobrick 名字排序），`'-uses'`（按照 uses 降序排序）。默认值为`'part_name'`
* `page`: 表示页数。如无此参数默认为第一页。
* `pagesize`: 自定义返回结果个数，要求为正整数，若提供值无效或未提供则采用默认值 20。最大值为 50，若提供值大于50则采用最大值 50。

返回格式:

若成功: 状态码 200,

```javascript
{
    count: Number, // biobricks个数
    next: URL | null, // 下一页
    previous: URL | null, //前一页
    results: Array // 一个列表，每一项均为serializer序列化后的data
}
```

若不成功: 状态码视情况而定……

```javascript
{
    detail: String // 出错信息
}
```

## search

### 依赖与安装

为了实现各种功能并减小数据库的负担， search 使用 elasticsearch 后端，将大量数据存储为 index 以提供搜索服务。

search 只有在正确安装 elasticsearch 的情况下才可以使用。elasticsearch 要求 <=2.x（3.x不被支持）。推荐按照 elasticsearch 官网方式安装。

安装 elasticsearch 之后，需要在 http://127.0.0.1:9200/ 运行 elasticsearch。这也是 elasticsearch 的默认端口。由于 elasticsearch 运行端口自由度很高，将来可以考虑将程序内 elasticsearch 端口设置作为可自定义的设置项。

**创建索引之前需要为数据库打补丁，命令为 `python biohub/biobrick/bin/fixtures.py`，用法参见 `--help`。**

为了搜索，需要建立索引。命令为 `python manage.py update_index`。在我的电脑上大概需要 5min。

我没有经过非常精确的测试，但是感觉上看搜索一次大概 1~3s。

### 功能

* 可以对 `part_name` 与 `short_desc` 进行模糊搜索，优先搜索 `part_name`
* 支持高亮
* 可以给定显示顺序
* 可以给出拼写建议

后端实现: 使用 haystack 框架与 elasticsearch 后端。原本使用 whoosh，但 whoosh 太慢。后期可能会尝试其他后端

url: /api/biobricks/search/

register name: `api:biobrick:biobrick-search`

method: get

API与list基本一致。

不一致的参数:
* `order`: 可选。默认为按照相关度排序。可选值为 `'part_name'` 与 `'-uses'`
* `q`: 在 `short_desc` 与 `description` 中查询，支持高级查询语法
* `highlight`: 可选。如果提供该变量，无论值为什么都会进行高亮

返回格式: 类似[list](#list)。

访问成功条件下，有以下区别：

* 如果提供了 `highlight` 参数，结果中的 `part_name` 与 `short_desc` 会被标签 `<div class="highlighted">` 及 `</div>` 标记高亮。
* 如果 `q` 拼写错误，`response.data` 中会有 `suggestion` 域，推荐正确的拼写。

**Backend Modification**

index 中仅保存搜索与排序相关的 `part_name`、`short_desc` 与 `uses` 三个字段，其他字段每次从数据库中提取；通过 `load_all()` 方法可提高访问数据库的效率；提取后将字段信息存储于 `cache` 中，`timeout` 现在设置为 **4min**。

由于 search 功能需要访问数据库，因此 tes t中不可以再将 test database 与 indexes 分离开来。
