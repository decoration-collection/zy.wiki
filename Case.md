# CASE接口 

---------------------

## 添加CASE

URL: /admin/case/add

Method: POST

TYPE: Ajax

| 参数名称  |  说明 |
| ------------ | ------------ |
| name | 名称  |
| style_id | 风格ID  |
| desc| 描述  |
| build  | 楼盘  |
| designer_id  | 设计师ID  |
| aimgs | 案例图片数组 |

返回值 - JSON

标准ajax返回  


---------------------

## 编辑CASE

URL: /admin/case/edit

Method: POST

TYPE: Ajax

| 参数名称  |  说明 |
| ------------ | ------------ |
| case_id | 案例ID  |
| name | 名称  |
| style_id | 风格ID  |
| desc| 描述  |
| build  | 楼盘  |
| designer_id  | 设计师ID  |
| aimgs | 案例图片数组 |


返回值 - JSON  

标准ajax返回  

---------------------

## 删除CASE

URL: /admin/case/del

Method: POST

TYPE: Ajax

| 参数名称  |  说明 |
| ------------ | ------------ |
| case_id | 案例ID  |

返回值 - JSON

标准ajax返回  