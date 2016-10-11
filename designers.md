# DESIGNERS接口

---------------------
## 添加DESIGNER

URL: /admin/designers/a_add

Method: POST

TYPE: Ajax

| 参数名称  |  说明 |
| ------------ | ------------ |
| name | 设计师姓名  |
| designer_img | 设计师照片  |
| working_time | 从业时间 |
| design_concept | 设计理念  |
| works | 作品  |
| honor | 获得荣誉  |
| works_show | 作品展示  |

返回值 - JSON

标准ajax返回  


---------------------

## 编辑DESIGNER

URL: /admin/designer/a_edit

Method: POST

TYPE: Ajax

| 参数名称  |  说明 |
| ------------ | ------------ |
| designer_id | 设计师ID  |
| name | 设计师姓名  |
| designer_img | 设计师照片  |
| working_time | 从业时间 |
| design_concept | 设计理念  |
| works | 作品  |
| honor | 获得荣誉  |
| works_show | 作品展示  |

返回值 - JSON  

标准ajax返回  

---------------------

## 删除DESIGNER

URL: /admin/designer/a_del

Method: POST

TYPE: Ajax

| 参数名称  |  说明 |
| ------------ | ------------ |
| designer_id | 设计师ID  |

返回值 - JSON

标准ajax返回 