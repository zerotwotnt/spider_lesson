# 02 Python 爬虫基础

## 这一章我们学什么

上一章我们把学习路线摆正了。  
这一章开始真正动手，解决一个最基础也最重要的问题：

怎么用 Python 把网页内容拿下来。

你会学到：

- `requests` 是什么
- GET 和 POST 的区别
- `params`、`headers`、`timeout` 在干什么
- 怎么看状态码和响应内容
- 怎么读取 JSON
- 为什么异常处理一定要学
- `Session` 能帮我们解决什么问题

如果这一章学扎实了，你后面写爬虫会轻松很多。

## 先准备环境

如果你还没装过 `requests`，先执行：

```bash
pip install requests
```

装好以后，先记住一句话：

`requests` 是一个帮你“用 Python 发网络请求”的工具。

## 1. 第一个像样一点的请求

```python
import requests

url = "https://httpbin.org/get"
params = {
    "keyword": "python",
    "page": 1
}
headers = {
    "User-Agent": "Mozilla/5.0"
}

response = requests.get(url, params=params, headers=headers, timeout=10)

print("最终请求地址:", response.url)
print("状态码:", response.status_code)
print("响应内容:", response.text)
```

### 通俗解释

- `url` 是你要访问的地址。
- `params` 是跟着地址一起发出去的查询参数。
- `headers` 是附加说明，常见作用是告诉服务器“我是怎么来的、我像什么客户端”。
- `timeout=10` 的意思是最多等 10 秒，不想一直傻等。
- `response` 是服务器回给你的结果。

你可以把这个过程想成：

你给服务器发了一张“要资料”的单子，服务器把资料回给你，`response` 就是那份回执。

### `params` 最后会变成什么

这段代码里，`params` 最后会拼成类似这样：

```text
https://httpbin.org/get?keyword=python&page=1
```

很多初学者刚开始不太习惯“参数是怎么跟 URL 连起来的”，你现在只要先接受这个现象，后面用多了就熟了。

## 2. 什么是 GET 和 POST

你可以先用最简单的方式理解：

- GET：通常用来“取数据”
- POST：通常用来“提交数据”

这不是绝对规则，但对入门来说够用了。

### GET 示例

```python
import requests

response = requests.get(
    "https://httpbin.org/get",
    params={"name": "tom"},
    timeout=10
)
print(response.json())
```

这个例子里，参数通常会出现在 URL 里。

### POST 示例

```python
import requests

data = {
    "username": "demo",
    "password": "123456"
}

response = requests.post(
    "https://httpbin.org/post",
    data=data,
    timeout=10
)
print(response.json())
```

这个例子里，数据通常放在请求体里提交。

### 你现在只要记住的判断方法

当你在浏览器开发者工具里看请求时：

- 如果看到 `Method: GET`，通常是拿数据。
- 如果看到 `Method: POST`，通常是提交数据或带条件查询。

不要把 GET 和 POST 想得太神秘，它们本质上只是两种常见请求方式。

## 3. 为什么很多网站要带请求头

如果把请求理解成“你去敲门拿资料”，那请求头就像你顺手递过去的一张说明卡片。

服务器会从里面看到一些信息，比如：

- 你像什么浏览器
- 你从哪个页面过来的
- 你带没带 Cookie
- 你提交的数据是什么格式

常见请求头有：

- `User-Agent`
- `Referer`
- `Cookie`
- `Content-Type`

最常用、也是最先要学会的，是 `User-Agent`。

```python
headers = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
        "AppleWebKit/537.36 (KHTML, like Gecko) "
        "Chrome/122.0.0.0 Safari/537.36"
    )
}
```

### 为什么新手常常会在这里卡住

因为有些网站对“像不像正常浏览器”比较敏感。  
你什么都不带就去请求，返回结果可能和浏览器里看到的不一样。

所以很多教程都会让你“先补一个常见浏览器的 `User-Agent`”。

你现在先不用死记所有请求头，只要先知道：

请求头的作用，是让请求更像真实环境中的正常访问。

## 4. 读取响应内容

请求发出去以后，最关键的问题就是：

服务器回了什么？

最常见的两种情况是：

- 返回 HTML
- 返回 JSON

### 什么时候用 `response.text`

当响应内容是网页源码、普通文本时，常用：

```python
response.text
```

比如：

```python
print(response.text[:200])
```

这通常适合你想看看页面源码、标签结构、文本内容的时候。

### 什么时候用 `response.json()`

当响应本身就是 JSON 数据时，常用：

```python
data = response.json()
```

示例：

```python
import requests

response = requests.get("https://httpbin.org/json", timeout=10)
data = response.json()

print(type(data))
print(data)
```

### 小白最容易混淆的地方

你要这样记：

- `response.text` 更像“原始文本”
- `response.json()` 更像“已经帮你转成 Python 数据”

也就是说，`response.json()` 常常会得到：

- 字典 `dict`
- 列表 `list`

这样你后面就能像操作普通 Python 数据一样取字段。

## 5. 状态码是什么

状态码就是服务器对这次请求的一个简短反馈。

最常见的几个：

- `200`：成功
- `404`：地址不存在
- `403`：拒绝访问
- `500`：服务器内部出错

比如：

```python
print(response.status_code)
```

### 你现在该形成的习惯

不要一上来就只盯着数据。  
先看状态码，再看响应内容。

因为很多时候你拿不到数据，不是解析错了，而是请求压根没成功。

## 6. 异常处理一定要学

很多初学者写的代码，只能在网络很好、一切顺利的时候跑。  
一旦超时、断网、地址错了，程序就直接报错退出。

这就是为什么异常处理特别重要。

```python
import requests

try:
    response = requests.get("https://httpbin.org/get", timeout=10)
    response.raise_for_status()
    print(response.text)
except requests.RequestException as e:
    print("请求失败:", e)
```

### `raise_for_status()` 是什么

你可以把它理解成：

如果状态码不正常，就主动报错提醒你。

比如：

- `404`
- `500`
- `403`

这时候你就不会误以为“代码跑通了，只是没解析到数据”。

### 为什么它对新手特别有用

因为新手最容易犯的一个错误就是：

- 页面没请求成功
- 但还在怀疑解析代码有问题

`raise_for_status()` 可以帮你更快定位问题是在“请求阶段”还是“解析阶段”。

## 7. 超时 `timeout` 为什么最好一直写

如果你不写超时，有些请求在网络不稳定时可能会一直等。

这会带来两个坏处：

- 你不知道程序是不是卡住了
- 批量采集时，一个请求卡住可能拖慢整个程序

所以建议你养成习惯：

```python
response = requests.get(url, timeout=10)
```

10 秒不是固定标准。  
你可以根据场景改成 5、15、20，但最好别完全不写。

## 8. Session 是什么

`Session` 你可以先把它理解成：

一个会“帮你记住上下文”的请求对象。

最常见的作用是：

- 自动帮你保留 Cookie
- 多次请求时保持同一个会话环境

```python
import requests

session = requests.Session()

session.get("https://httpbin.org/cookies/set/user/tom", timeout=10)
response = session.get("https://httpbin.org/cookies", timeout=10)

print(response.text)
```

### 为什么它很重要

因为很多网站不是你发一次请求就结束了。  
可能会有：

- 登录前一个请求
- 登录后一个请求
- 再去访问用户页面

如果每次都是独立请求，前面的 Cookie、会话信息可能就接不上。

而 `Session` 能帮你把这些请求串起来。

## 9. 一个完整一点的小例子

```python
import requests

url = "https://httpbin.org/get"
params = {
    "keyword": "python crawler",
    "page": 1
}
headers = {
    "User-Agent": "Mozilla/5.0"
}

try:
    response = requests.get(
        url,
        params=params,
        headers=headers,
        timeout=10
    )
    response.raise_for_status()

    print("请求成功")
    print("请求地址:", response.url)
    print("状态码:", response.status_code)
    print("前 200 个字符:", response.text[:200])
except requests.RequestException as e:
    print("请求失败:", e)
```

这个例子虽然简单，但已经把几个很关键的好习惯带上了：

- 带参数
- 带请求头
- 带超时
- 检查异常
- 输出关键信息

## 10. 初学者常见问题

### 问题 1：为什么浏览器能打开，代码却拿不到

常见原因有：

- 地址不是实际数据地址
- 请求头不完整
- 页面数据其实来自后续接口
- 服务器对程序请求和浏览器请求返回不一样

### 问题 2：为什么 `response.text` 看起来是一大坨

因为它本来就是网页源码或原始文本。  
后面你会学解析，就是从这一大坨里把关键信息挑出来。

### 问题 3：为什么 `response.json()` 会报错

因为不是所有响应都是 JSON。  
如果服务器回的是 HTML 或别的内容，直接调 `response.json()` 就可能报错。

### 问题 4：是不是所有请求都要带很多请求头

不是。  
入门阶段最常见的是先补一个 `User-Agent`，之后按实际页面需求再加，不要一开始就乱抄一堆。

## 11. 本章练习

1. 用 `requests.get()` 请求一个公开测试接口。
2. 分别打印 `response.url`、`response.status_code`、`response.text`。
3. 找一个返回 JSON 的接口，练习 `response.json()`。
4. 故意把地址改错一次，观察状态码和异常。
5. 用自己的话解释 GET、POST、headers、timeout、Session。

## 12. 本章小结

这一章你最应该带走的，不是背 API，而是形成基础动作：

- 知道怎么用 `requests` 发请求。
- 知道 GET 和 POST 是两种常见请求方式。
- 知道 `params`、`headers`、`timeout` 各自的作用。
- 知道先看状态码，再看响应内容。
- 知道 JSON 和普通文本的读取方式不一样。
- 知道异常处理和 Session 为什么很重要。
