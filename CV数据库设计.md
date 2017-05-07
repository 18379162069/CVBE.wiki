# CVBE数据库设计

### 管理员用户
**tb_admin**   

|属性|数据类型|长度|约束|备注说明|
|:---|:----|:----|:----|:----|
|id|int|/|PK|admin用户唯一标识符|
|real_name|varchar|50||管理员真实姓名|
|department|varchar|50||所在部门|
|email|varchar|50||管理员邮箱|
|mobile|varchar|50||管理员手机|
|pwd|varchar|50||管理员登录密码|
|salt|varchar|50||盐|
|islock|bool|4||是否锁定|
|create_on|date|/||创建时间|
|update_on|date|/||更新时间|


###角色表
**tb_role**

|属性|数据类型|长度|约束|备注说明|
|:---|:----|:----|:----|:----|
|id|int|/|PK|主键|
|role_name|varchar|20||角色名|


###管理员-角色表
**tb_admin_role**

|属性|数据类型|长度|约束|备注说明|
|:---|:----|:----|:----|:----|
|user_id|int|/|FK|外键|
|role_id|int|/|FK|外键|


###权限表
**tb_permission**

|属性|数据类型|长度|约束|备注说明|
|:---|:----|:----|:----|:----|
|id|int|/|PK|主键|
|permission_name|varchar|/||权限名称|
|url|varchar|/||拥有的url权限|
|operation|varchar|/||操作类型|

###角色-权限表
**tb_role_permissin**

|属性|数据类型|长度|约束|备注说明|
|:---|:----|:----|:----|:----|
|role_id|int|/|FK|外键|
|permission_id|int|/|FK|外键|

###用户表
**tb_user表**   

 属性 | 数据类型 | 长度 | 必填 | 备注说明    
:--|:--|:--|:--|:--   
id|int|/|PK|用户个人信息唯一ID   
pwd|varchar|100|true|用户登录密码 MD5加密   
real_name|varchar|20|false|学生真实姓名  
email|varchar|40|true|用户邮箱   
mobile|varchar|20|true|用户手机号码  
islocked|bool|2|true|用户状态 禁用 t 正常 f   
source|varchar|20|true|用户来源 枚举方式   
created_on | timestamp | / | true | 创建时间。    
updated_on | timestamp | / | true | 更新时间。  

<h3 id="1">附表1</h3>
    source=PC_MNXWEB 来源于pcMNX网站
    source=PC_QQ 来源于PC端第三方QQ
    source=PC_WX 来源于PC端第三方微信
    source=PC_SINA 来源于PC端新浪
    source=PC_ ...

    source=MB_WEB 来源于MB MNX网站
    source=MB_QQ 来源于MB 第三方QQ
    source=MB_WX 来源于MB端第三方微信



### 日志表
**tb_log**

属性 | 数据类型 | 长度 | 必填 | 备注说明 
:--|:--|:--|:--|:--
id|uuid|/|pk|主键
platform|varchar|4|true|操作平台 PC、MB
opt_uid|uuid|/|fk|操作人唯一标示 外键
opt_uname | string | / | true | 操作人名称 
opt_type|varchar|10|true|操作类型 create（创建）、update（修改）、delete（删除）
opt_desc | string | 200 | false| 操作描述
created_on | timestamp | / | true | 创建时间。 yyyyMMddHHmmss


### 个人主页表
**tb_cv**

| 属性 | 数据类型 | 长度 | 约束 | 备注说明 |
|:----|:--------:|-----:|:----:|:--------------|
| _id | int | / | PK |主键 |
| admin_id | int | / | FK |主键 |
| basic_info | jsonb | / | NOT NULL |基本信息非必填、一部分跟个人基本信息相关的附加信息|
| cv_items | jsonb | / | NOT NULL | 社团、获奖、技能、附件简历（是否展示和非必填） |
| add_quiz | jsonb | / | NOT NULL |附加信息（是否展示和非必填）|
| created_on | timestamp | 20 | NOT NULL | 创建时间 |
| updated_on | timestamp | 20 | NOT NULL | 更新时间 |

```

##basic_info


    [{ "label":"真实姓名",
       "proper":"realname",
       "required":true,
       "isMetaData":false
    },{ "label":"性别",
       "proper":"gender",
       "required":true,
       "isMetaData":false
    },{ "label":"手机",
       "proper":"mobile",
       "required":true,
       "isMetaData":false
    },{ "label":"邮箱",
       "proper":"email",
       "required":true,
       "isMetaData":false
    },{ "label":"生日",
       "proper":"birthday",
       "required":true,
       "isMetaData":false
    },{ "label":"家庭所在地",
       "proper":"province",
       "required":true,
       "isMetaData":false
    },{ "label":"身高",
       "proper":"height",
       "required":true,
       "isMetaData":true
    },{ "label":"体重",
       "proper":"weight",
       "required":true,
       "isMetaData":true
    },{ "label":"血型",
       "proper":"bloodType",
       "required":true,
       "isMetaData":true
    },{ "label":"宗教",
       "proper":"religion",
       "required":true,
       "isMetaData":true
    },{ "label":"有无子女",
       "proper":"children",
       "required":true,
       "isMetaData":true
    },{ "label":"档案所在地",
       "proper":"archives",
       "required":true,
       "isMetaData":true
    },{ "label":"身份证号",
       "proper":"idNumber",
       "required":true,
       "isMetaData":true
    },{ "label":"视力",
       "proper":"vision",
       "required":true,
       "isMetaData":true
    },{ "label":"户口所在地",
       "proper":"householdRegistration",
       "required":true,
       "isMetaData":true
    },{ "label":"是否有驾照",
       "proper":"driverLicense",
       "required":true,
       "isMetaData":true
    },{ "label":"婚姻状况",
       "proper":"maritalStatus",
       "required":true,
       "isMetaData":true
    }]


##cv_items 

    [{ "label":"社团",
       "itemName":"club",
       "required":true
    },{ "label":"获奖",
       "itemName":"reward",
       "required":true
    },{ "label":"技能证书",
       "itemName":"skill",
       "required":true
    },{ "label":"附件简历",
       "itemName":"appendixResume",
       "required":true
    }]



##add_quiz    

    [{"label":"是否有亲友在本公司",
       "quizName":"relatives"
       "type":"radio",
       "size":null,
       "regex":null,
       options:[{"label":"无"},{"label":"有"}]
    },{"label":"自我评价",
       "quizName":"evaluation"
       "type":"textarea",
       "size":500,
       "regex":null,
       options:[null]
    },{"label":"专长/爱好",
       "quizName":"hobby"
       "type":"textarea",
       "size":200,
       "regex":null,
       options:[null]
    },{"label":"期望工作城市",
       "quizName":"expectedCity"
       "type":"text",
       "size":null,
       "regex":null,
       options:[null]
    },{"label":"从何处获取此信息",
       "quizName":"relatives"
       "type":"checkbox",
       "size":null,
       "regex":null,
       options:[{"label":"迷你校订阅号"},{"label":"迷你校官网"},{"label":"其他"}]
    },{"label":"是否残障",
       "quizName":"handicapped"
       "type":"radio",
       "size":null,
       "regex":null,
       options:[{"label":"是"},{"label":"否"}]
    }]
    


```

### 广告位表
**tb_ad**

| 属性 | 数据类型 | 长度 | 约束 | 备注说明 |
|:----|:--------:|-----:|:----:|:--------------|
|id|int|/|PK|主键|
|title|varchar|50|/||标题|
|pic_url|varchar|/|/|图片url|
|act_url|varchar|/|/|点击后跳链|
|start_date|Date|/|/|上线开始时间yyyy-MM-dd|
|end_date|Date|/|/|上线开始时间yyyy-MM-dd|
| created_on | timestamp | 20 | NOT NULL | 创建时间 |
| updated_on | timestamp | 20 | NOT NULL | 更新时间 |