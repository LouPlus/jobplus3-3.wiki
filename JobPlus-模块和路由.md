## BluePint

* front 首页，企业注册，求职者注册，登录
* job 职位列表，职位详情
* company 企业列表，企业详情，企业 - 简历管理，企业 - 职位管理
* admin 管理员，管理员 - 用户管理，管理员 - 职位管理
* user 求职者，求职者 - 个人信息，求职者 - 简历管理，求职者 - 投递管理
* tests 测试脚本

## 功能模块

### 首页：

* 首页模块
* 登录注册模块
* 注册前端添加tab选项卡分为企业用户和个人用户
* 退出模块

### 职位：

* 职位列表页
* 职位详情页

### 企业：

* 企业列表模块
* 企业详情模块
* 企业简历管理CURD
* 企业职位管理CURD

### 管理员：

* 用户管理模块CURD
* 用户职位管理CURD

## Route

**CURD 操作部分还没有写 后期补加上**

| 功能 | BluePrint | URL | HTTP Methods |
| --- | --- | --- | --- |
| 首页 | front | / | GET |
| 注册 | front | /register| GET/POST |
| 登录 | front | /login | GET/POST |
| 退出 | front | /logout | GET |
| 职位列表 | job | /job/ | GET |
| 职位详情 | job | /job/<int: job_id> | GET |
| 公司列表 | company | /company/ | GET |
| 公司详情 | company | /company/<int: company_id> | GET |
| 企业信息 | company | /company/admin/profile | GET/POST |
| 企业职位管理 | company | /company/admin/job | GET |
| 企业简历管理 | company | /company/admin/cv | GET |
| 管理员职位管理 | admin | /admin/job | GET |
| 管理员用户管理 | admin | /admin/user | GET |
| 用户信息 | user | /user/profile | GET/POST |
| 用户简历管理 | user | /user/cv | GET |
| 用户投递管理 | user | /user/send | GET |