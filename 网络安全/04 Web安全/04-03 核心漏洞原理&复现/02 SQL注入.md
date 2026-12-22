# 什么是 SQL 注入（SQL Injection）

>**注入，就是把外部可控的输入，当成「代码 / 指令」去执行，而不是单纯当成「数据」处理。**

SQL注入一句话定义：应用程序把用户可控的输入，直接拼接到 SQL 语句中执行，攻击者通过构造特殊输入，改变原有 SQL 的语义，执行非预期数据库操作，这就是 SQL 注入。

本质原因：**把用户输入当成了代码，而不是单纯的数据**。

# SQL注入原理展示

假设后端是一个登录校验，伪代码：

```python
# 危险写法！拼接字符串
username = request.args.get("username")
password = request.args.get("password")
sql = f"SELECT * FROM user WHERE username = '{username}' AND password = '{password}';"
result = db.query(sql)
if result:
    登录成功
```

正常输入：
- username：`admin`
- password：`123456`
拼接后 SQL：
```sql
SELECT * FROM user WHERE username = 'admin' AND password = '123456';
```

攻击者注入输入：
- username：`admin' --`
- password：随便填
拼接后得到：
```
SELECT * FROM user WHERE username = 'admin' --' AND password = 'xxx';
```

`--` 在 SQL 里是注释，后面的密码校验直接被注释掉，直接绕过登录。
> 关键点：单引号 `'` 用来**闭合前面的字符串引号**，注释符用来干掉后面原有条件。

## SQL 