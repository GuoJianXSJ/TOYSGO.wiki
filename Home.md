Welcome to the TOYSGO wiki!

# 一、需求

### 功能模块
![](https://github.com/GuoJianXSJ/TOYSGO/blob/master/functions.jpg)
### 流程
![](https://github.com/GuoJianXSJ/TOYSGO/blob/master/flow1.png)

# 二、领域模型

### 用户
* id
* 名
* 手机
* 位置
* 状态
* 余额

### 玩具
* id
* 名称
* 类别
* 状态
* 图片
* 描述
* 主人
* 租用历史
* 当前租客
* 当前位置
* 评论

# 三、前后端接口

使用basic校验

### 创建用户

curl "120.76.204.162:6060/signup?phone=138123123&password=123456&name=kkwo"

### 用户登录

curl -v --user 138123123:123456 120.76.204.162:6060/login

### 获取用户信息

curl -v --user 138123123:123456 "120.76.204.162:6060/getuserbyphone?phone=138123123"

### 发布玩具

### 搜索玩具

curl --header "Authorization: Basic MTM4MTIzMTIzOjEyMzQ1Ng==" http://120.76.204.162:6060/getalltoys

### 预约玩具

curl --header "Authorization: Basic MTM4MTIzMTIzOjEyMzQ1Ng==" "120.76.204.162:6060/renttoy?phone=138123123&toyid=1"

### 发放玩具
### 归还玩具
### 下架玩具

# 四、框架
## 前端
## 后端
