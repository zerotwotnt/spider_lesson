# 04 Scrapy 工程化开发

## 为什么你必须学 Scrapy

如果你只是抓一个页面，用 `requests` 完全够用。  
但如果你要抓：

- 几十页、几百页甚至更多
- 多个栏目
- 多种字段
- 列表页和详情页联动
- 还要保存、清洗、去重

那单文件脚本很快就会乱掉。

Scrapy 的价值就在这里：

它不是单纯帮你“多写几行代码”，而是帮你把爬虫项目拆成更清晰的结构。

你可以把它想成：

不是一个函数库，而是一套专门给爬虫准备的“项目工作台”。

## 这一章你要搞懂什么

这一章你不需要一口气背完所有命令。  
你最重要的是理解：

- Scrapy 为什么适合做项目
- Scrapy 里几个常见角色分别负责什么
- 一个请求从发出到保存，经历了什么流程
- 为什么工程化和“脚本能跑”不是一回事

## 1. Scrapy 项目里常见的几个角色

Scrapy 里最常见的几个角色，你一定要先看懂。

### Spider

负责“去哪里抓、怎么抓、抓完后怎么继续走下去”。

你可以把 Spider 理解成项目里的“探路员”。

它主要做这些事：

- 定义起始地址
- 发请求
- 解析响应
- 继续跟进新链接

### Item

负责“我最后到底要哪些字段”。

你可以把 Item 理解成“数据清单”。

比如你抓一本书，可能只要：

- 书名
- 作者
- 价格
- 详情页链接

那这些字段就可以先在 Item 里定好。

### Pipeline

负责“抓到数据以后怎么处理”。

比如：

- 打印出来
- 保存到 CSV
- 保存到数据库
- 做简单清洗

你可以把 Pipeline 理解成“数据后处理流水线”。

### Middleware

负责“请求和响应在经过时，要不要做额外加工”。

比如：

- 统一加请求头
- 打印日志
- 处理代理
- 对请求做额外调整

初学阶段你先知道它的存在和作用就够了，不用急着深入。

## 2. 先理解流程图

你可以把 Scrapy 想成一个流水线系统：

1. Spider 产生请求
2. 调度器安排请求顺序
3. 下载器发请求
4. 服务器返回响应
5. Spider 解析响应，得到数据或新请求
6. Item 进入 Pipeline 保存

### 为什么这个流程很重要

因为初学者最容易犯的错误是：

- 只会抄代码
- 不知道数据到底什么时候流到哪里了

如果你脑子里有这条流程线，后面看到 Scrapy 项目就不会那么慌。

## 3. 一个最小 Scrapy 示例

下面是一个最小 spider 的样子：

```python
import scrapy


class DemoSpider(scrapy.Spider):
    name = "demo"
    start_urls = ["https://example.com"]

    def parse(self, response):
        yield {
            "title": response.css("title::text").get()
        }
```

### 这段代码怎么理解

- `name` 是爬虫名，相当于一个标识。
- `start_urls` 是起始地址，Scrapy 会先从这里开始抓。
- `parse` 是默认解析函数，收到响应后会先进入这里。
- `yield` 出来的是你抓到的数据。

### `yield` 这个词不用怕

你现在可以先把 `yield` 粗略理解成：

“把这个结果交给 Scrapy 系统继续处理。”

在 Scrapy 里，`yield` 很常见：

- `yield item` 表示交出数据
- `yield request` 表示继续交出一个新请求

## 4. 一个典型的项目结构长什么样

你创建 Scrapy 项目后，常见结构大概像这样：

```text
myspider/
├── scrapy.cfg
└── myspider/
    ├── items.py
    ├── middlewares.py
    ├── pipelines.py
    ├── settings.py
    └── spiders/
        └── book_spider.py
```

### 你现在先这样记就够了

- `spiders/` 放爬虫逻辑
- `items.py` 放字段定义
- `pipelines.py` 放保存逻辑
- `middlewares.py` 放请求或响应加工逻辑
- `settings.py` 放项目配置

项目结构一旦分清，你写代码时心里会更有位置感。

## 5. Item 的作用

虽然你也可以直接 `yield` 一个字典，但项目大一点以后，Item 会更清楚。

```python
import scrapy


class BookItem(scrapy.Item):
    title = scrapy.Field()
    price = scrapy.Field()
    author = scrapy.Field()
```

### 用 Item 的好处

- 字段更统一
- 代码更像正式项目
- 后续清洗和保存更方便
- 团队协作时更容易看懂

你可以把 Item 理解成：

“先把我要什么数据列一个标准表头。”

## 6. Pipeline 的作用

假设我们想把抓到的数据打印出来或保存到文件里，就可以用 Pipeline。

```python
class PrintPipeline:
    def process_item(self, item, spider):
        print("收到数据:", dict(item))
        return item
```

### 这段代码在做什么

每当 Spider 交出一条数据，Pipeline 就会接到它。  
你可以在这里做后处理。

比如以后你想保存到：

- CSV
- MySQL
- SQLite
- MongoDB

很多时候都会在 Pipeline 里做。

### 为什么这比“直接在 Spider 里写保存代码”更好

因为职责更清楚：

- Spider 专心抓和解析
- Pipeline 专心处理和保存

这样后面改数据保存方式时，不会把整个爬虫逻辑改得一团乱。

## 7. 翻页写法

Scrapy 的翻页很自然，因为你只要继续交出新的请求就行。

```python
import scrapy


class PageSpider(scrapy.Spider):
    name = "page_demo"
    start_urls = ["https://example.com/list?page=1"]

    def parse(self, response):
        for item in response.css(".item"):
            yield {
                "name": item.css(".name::text").get()
            }

        next_url = response.css("a.next::attr(href)").get()
        if next_url:
            yield response.follow(next_url, callback=self.parse)
```

### `response.follow()` 为什么常用

因为很多翻页链接不是完整地址，而是相对路径。  
`response.follow()` 会帮你自动拼接好。

对初学者来说，它比自己手动拼 URL 更省心，也更不容易出错。

## 8. 列表页和详情页怎么串起来

真实项目里很常见的一种结构是：

- 列表页拿基础字段
- 再进入详情页补充更多字段

思路通常像这样：

1. 列表页解析出标题、价格、详情页链接
2. 对每个详情页链接继续发请求
3. 在详情页里补作者、简介、评分等字段
4. 最后再统一保存

这就是为什么我前面一直强调：

爬虫不是只会“抓一个页面”，而是会走一条完整链路。

## 9. 你要重点理解的工程化思维

### 思维 1：字段要提前想清楚

如果你今天叫 `title`，明天叫 `book_name`，后面整理数据会很痛苦。

字段命名要尽量统一。

### 思维 2：一个模块只做一类事

Spider 抓和解析。  
Pipeline 处理和保存。  
不要把所有逻辑都堆在一个文件里。

### 思维 3：代码要考虑“长期跑”

工程化不是为了写得更花，而是为了让项目：

- 更稳定
- 更容易排错
- 更容易扩展

### 思维 4：先跑最小版本，再慢慢加功能

不要一上来就：

- 列表页
- 详情页
- 翻页
- 去重
- 入库
- 日志

一起上。

正确做法是：

1. 先抓通 1 页
2. 再补详情页
3. 再补保存
4. 再补异常处理和日志

## 10. 初学者常见问题

### 问题 1：Scrapy 比 `requests` 难很多吗

刚接触时会觉得“文件变多了”，但不是难很多。  
本质上还是：

- 发请求
- 收响应
- 解析数据

只是 Scrapy 把这些动作组织得更工程化。

### 问题 2：是不是以后就不用学 `requests` 了

不是。  
`requests` 很适合做最小原型和快速验证。  
Scrapy 更适合做成项目。

两个都要学，只是使用场景不同。

### 问题 3：为什么我一开始看 Scrapy 会头大

因为它不只是一个函数调用，而是一套项目结构。  
所以你刚开始要把重点放在“理解角色分工”，不要急着背命令。

## 11. 本章练习

1. 用自己的话解释 Spider、Item、Pipeline 各自负责什么。
2. 画出一个 Scrapy 请求到保存的流程图。
3. 设计一个 `BookItem`，包含你认为合理的字段。
4. 写出一个最小 Spider，只抓页面标题。
5. 思考为什么“脚本能跑”不等于“项目能用”。

## 12. 本章小结

这一章你最应该带走的是：

- Scrapy 是为工程化爬虫准备的项目框架。
- Spider、Item、Pipeline 是最先要看懂的三个角色。
- Scrapy 本质上还是围绕请求、响应、解析、保存展开。
- 工程化的核心不是花哨，而是职责清楚、结构稳定、便于扩展。
- 学 Scrapy 时，先理解流程和角色，再谈更多高级配置。
