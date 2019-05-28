#   系统REST接口协议


### 1. 文档说明

本文档适用于小程序端(用户/员工)和后台接入系统

本接口采用restful风格提供，支持的协议只能是**HTTPS**。调用方法包括POST、GET方法

接口数据交互格式为**JSON**

### 2. 参数说明

系统权限通过AccessToken进行控制. 当访问需要登录的接口时,需要将token参数已请求头或者请求参数的形式传给后端API接口. 在接口说明中通过Authorization来表示是否需要登录(N-无需登录、Y-需要登录)

### [3. 返回说明](_response)

接口返回实例包括成功和失败

### [4. 接口列表](api_list)

### [5. java-sdk](https://gitlab.com/estn_zuo/java-sdk )

Java版本接口调用示例