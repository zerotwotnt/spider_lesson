# 03 Requests 与解析实战

## 这一章要解决什么问题

上一章我们学会了“怎么把页面拿下来”。  
这一章解决另一个同样关键的问题：

怎么把有用的数据从页面里挑出来。

很多新手最开始会卡在这里：

- 页面看着有内容
- 代码也拿到了一大段 HTML
- 但不知道从哪里下手取字段

这一章就是帮你把这个过程拆明白。

## 常见解析方式有哪几种

常见解析方式有三种：

- 正则
- `BeautifulSoup`
- XPath

我的建议很明确：

- 初学先学 `BeautifulSoup`
- 后面再补 XPath
- 正则只在简单场景下用

原因很简单：

- `BeautifulSoup` 更好上手
- XPath 很强，但一开始符号会让人有点懵
- 正则不是不能用，而是不适合拿来当主力方案

## 1. 先理解什么叫“解析”

解析，你可以把它理解成：

从一整页杂乱内容里，找到你要的那几个字段。

比如一页书籍列表里有：

- 书名
- 价格
- 作者
- 链接

而你真正想要的，可能只有书名和价格。  
那你写代码把它们取出来，这就是解析。

## 2. 先准备一段 HTML

为了让你专心学解析，我们先不依赖真实网站，直接用固定 HTML 练手。

```python
html = """
<html>
  <body>
    <div class="book">
      <h2>Python 入门</h2>
      <p class="price">59.00</p>
    </div>
    <div class="book">
      <h2>Scrapy 实战</h2>
      <p class="price">79.00</p>
    </div>
  </body>
</html>
"""
```

### 为什么要先用固定 HTML 练

因为真实网站里会同时出现很多干扰：

- 请求问题
- 编码问题
- 动态加载
- 接口参数

如果你一上来就拿复杂页面练，常常会分不清自己到底是“请求没成功”还是“解析没写对”。

固定 HTML 的好处是：

你可以只专注一件事，就是怎么取字段。

## 3. BeautifulSoup 基础

先安装：

```bash
pip install beautifulsoup4 lxml
```

然后看代码：

```python
from bs4 import BeautifulSoup

html = """
<html>
  <body>
    <div class="book">
      <h2>Python 入门</h2>
      <p class="price">59.00</p>
    </div>
    <div class="book">
      <h2>Scrapy 实战</h2>
      <p class="price">79.00</p>
    </div>
  </body>
</html>
"""

soup = BeautifulSoup(html, "lxml")
books = soup.select("div.book")

for book in books:
    title = book.select_one("h2").get_text(strip=True)
    price = book.select_one(".price").get_text(strip=True)
    print(title, price)
```

### 通俗理解

- `BeautifulSoup(html, "lxml")`：把 HTML 交给解析器处理
- `select("div.book")`：按 CSS 选择器找多个元素
- `select_one("h2")`：找一个元素
- `get_text(strip=True)`：取文本并去掉首尾空白

### 你可以把它想成什么

你可以把 `BeautifulSoup` 想成一把“按标签和类名找内容”的小夹子。  
你告诉它去哪里找，它就帮你把那一块夹出来。

### 为什么它适合小白

因为它的写法和前端里的 CSS 选择器很像：

- `div.book`
- `.price`
- `h2`

看起来相对直观，不容易一上来就被符号劝退。

## 4. XPath 基础

XPath 也是非常常见的解析方式，尤其在 Scrapy 里很常见。

```python
from lxml import etree

html = """
<html>
  <body>
    <div class="book">
      <h2>Python 入门</h2>
      <p class="price">59.00</p>
    </div>
    <div class="book">
      <h2>Scrapy 实战</h2>
      <p class="price">79.00</p>
    </div>
  </body>
</html>
"""

tree = etree.HTML(html)
books = tree.xpath('//div[@class="book"]')

for book in books:
    title = book.xpath('./h2/text()')[0]
    price = book.xpath('./p[@class="price"]/text()')[0]
    print(title, price)
```

### XPath 你先记住几个常用写法

- `//div`：找所有 `div`
- `//div[@class="book"]`：找 class 是 `book` 的 `div`
- `./h2/text()`：找当前节点下面 `h2` 的文本
- `./@href`：取当前节点的 `href` 属性

### 你现在不用追求一口气全记住

XPath 刚开始看起来有点像“特殊语法”，这是正常的。  
你先把最常见的几种写法用熟，再慢慢扩展就行。

## 5. BeautifulSoup 和 XPath 该怎么选

入门阶段你可以这样选：

- 页面结构不复杂，先用 `BeautifulSoup`
- 后面接触 Scrapy 或想写得更紧凑，再用 XPath

没有哪一种是“绝对最强”。  
关键是你能不能稳定地拿到数据。

## 6. 真实流程：请求 + 解析

下面给你一个典型结构：

```python
import requests
from bs4 import BeautifulSoup

url = "https://example.com"
headers = {"User-Agent": "Mozilla/5.0"}

response = requests.get(url, headers=headers, timeout=10)
response.raise_for_status()

soup = BeautifulSoup(response.text, "lxml")
title = soup.title.get_text(strip=True)

print("网页标题:", title)
```

这个流程非常重要，因为真实项目里你经常就是这样做：

1. 发请求
2. 拿到 HTML
3. 交给解析器
4. 取出目标字段

### 你以后要养成的习惯

当解析没拿到数据时，先检查：

1. 请求真的成功了吗？
2. `response.text` 里真的有你想找的内容吗？
3. 选择器写对了吗？

不要一上来就怀疑“库是不是有问题”，大多数时候问题都出在这三步里。

## 7. 翻页怎么处理

翻页是爬虫里最常见的问题之一。

最简单的翻页，通常就是页码变化：

```python
import requests

headers = {"User-Agent": "Mozilla/5.0"}

for page in range(1, 4):
    url = f"https://example.com/list?page={page}"
    response = requests.get(url, headers=headers, timeout=10)
    print("当前抓取:", url)
```

### 你要养成的习惯

翻页时不要急着先抓很多页。  
先做这三步：

1. 只抓第一页，确认请求能通。
2. 再抓第二页，确认参数变化规律。
3. 最后才上循环。

这样更容易排错。

## 8. 保存数据到 CSV

把数据抓下来以后，很多时候你会先保存成 CSV。

```python
import csv

rows = [
    ["Python 入门", "59.00"],
    ["Scrapy 实战", "79.00"]
]

with open("books.csv", "w", newline="", encoding="utf-8-sig") as f:
    writer = csv.writer(f)
    writer.writerow(["书名", "价格"])
    writer.writerows(rows)
```

### 为什么入门阶段推荐 CSV

因为它简单、直观、容易验证结果。  
你打开文件就能看到自己到底抓到了什么。

先别急着一上来就接数据库。  
能稳定产出结构化文件，本身已经是很好的开始。

## 9. 一个完整小案例

```python
import csv
import requests
from bs4 import BeautifulSoup

html = """
<html>
  <body>
    <div class="book">
      <h2>Python 入门</h2>
      <p class="price">59.00</p>
    </div>
    <div class="book">
      <h2>Scrapy 实战</h2>
      <p class="price">79.00</p>
    </div>
  </body>
</html>
"""

soup = BeautifulSoup(html, "lxml")
rows = []

for book in soup.select("div.book"):
    title = book.select_one("h2").get_text(strip=True)
    price = book.select_one(".price").get_text(strip=True)
    rows.append([title, price])

with open("books.csv", "w", newline="", encoding="utf-8-sig") as f:
    writer = csv.writer(f)
    writer.writerow(["书名", "价格"])
    writer.writerows(rows)

print("保存完成，共", len(rows), "条")
```

这个例子虽然还没有接真实网站，但它已经把一个最小闭环走完了：

- 解析数据
- 组织字段
- 保存结果

## 10. 初学者常见问题

### 问题 1：为什么选不到元素

常见原因有：

- 选择器写错了
- HTML 结构和你以为的不一样
- 你请求回来的内容里根本没有那个元素

最稳的排查方式是：

先打印一小段 `response.text`，确认目标内容真的存在。

### 问题 2：为什么同样代码有时能拿到，有时拿不到

常见原因有：

- 页面数据是动态加载的
- 请求偶尔失败
- 页面结构在不同页不完全一样

所以别把“偶尔能跑通”当成真的稳定。

### 问题 3：为什么 `xpath()[0]` 会报错

因为可能没有匹配到结果。  
一旦列表为空，取第一个元素就会报错。

初学阶段你要慢慢建立这种意识：

不是所有字段都一定存在，代码要考虑“可能为空”。

### 问题 4：解析 HTML 和解析 JSON 哪个更好

如果接口直接返回 JSON，通常优先抓 JSON。  
因为它结构清楚，处理起来比 HTML 轻松很多。

## 11. 本章练习

1. 用 `BeautifulSoup` 提取一段固定 HTML 里的标题和价格。
2. 用 XPath 重写同样的提取逻辑。
3. 自己写一个 3 页循环，观察翻页 URL 的变化。
4. 把提取结果保存到 CSV。
5. 用自己的话解释“解析”到底是什么意思。

## 12. 本章小结

这一章你最应该带走的是：

- 解析就是从原始内容里挑出目标字段。
- `BeautifulSoup` 适合先入门，XPath 很常用也值得补。
- 真正的项目流程往往是“请求 + 解析 + 保存”。
- 翻页要先观察规律，再写循环。
- 保存到 CSV 是最适合入门阶段的结果验证方式。
