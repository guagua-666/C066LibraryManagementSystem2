<p><h1 align="center">66.图书管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于jsp+servlet的图书管理系统：前端jsp、jquery，后端 servlet、jdbc，集成图书管理、图书分类管理、图书借阅、图书归还、公告、读者等功能于一体的系统。

### 访问与账号

- 登录地址：http://localhost:8080/manage_books
- 管理员：admin 1

### 技术实现

- 前端：JSP / jQuery
- 后端：Servlet + JDBC
- 数据访问：JDBC
- 项目类型：JSP / Servlet Web 应用

### 核心代码模块

- 核心类：AddBookServlet、AddBookTypeServlet、AddNoticeServlet、AddUserServlet、AdminServlet、ExitServlet、LoginServlet、RegisterServlet、borrowServlet、deleteNoticeServlet、deleteServlet、deleteTypeServlet
- 页面文件：index.jsp、login.jsp、register.jsp、admin_books.jsp、admin_booksType.jsp、admin_borrows.jsp、admin_history.jsp、admin_notice.jsp、admin_users.jsp、borrow.jsp

### 主要功能

#### 管理员

- 图书管理：图书信息的增删改查，图书名称关键词搜索
- 图书分类管理：图书分类信息的增删改查
- 图书借阅信息：读者借阅记录列表，还书操作
- 图书归还信息：归还信息列表，读者归还记录
- 公告管理：公告信息的增删改查
- 读者管理：读者信息的增删改查，密码设置用于读者登录系统时使用
- 我的：个人信息查看和修改，密码修改

#### 读者

- 基本功能：登录、注册、退出、个人信息查看和修改，密码修改
- 图书查询：图书列表，关键词搜索，图书借阅操作
- 借阅信息：借阅操作后会在借阅信息记录里，读者可以自己还书操作
- 借阅历史：已经归还的图书借阅时间和归还时间，在借阅历史里可以查询

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)