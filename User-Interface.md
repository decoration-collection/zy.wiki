### 统一返回结果

```
data:{
    code: 0 | 500,
    data: {},
    msg: ''
}
```


--- 

### 登录
URL: `/login`

METHOD: Ajax POST

| 参数名称  | 说明 |
| ------------- | :-----:      |
| username  | 用户名 |
| password | 密码 |
| keep | 可选 |

返回值

ajax通用类型。若登录成功，data字段将包含redirect_uri，js照着这个地址跳转即可