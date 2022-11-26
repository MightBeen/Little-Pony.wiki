## 基本说明:

## 接口列表：

- 系统日志（只读）
- 等待队列（只读）
- 待办事项
- Gpu节点信息
- Portainer 节点用户
- 刷新数据
- 系统设置


# 接口详情：

---

## 1.系统日志：
**路径**：_/sys/log_

### 获取日志
    "Get: ~/{pageNumber/{amount}?logType=0"
**说明：**
* pageNumber: 页码
* amount: 日志条数
* logType：类型编码。如不填则为获取全部。
  * 0: 系统自动处理
  * 1：自动处理异常
  * 2：人工操作

---

## 2.获取Gpu节点信息
**路径：** _/api/ptr/endpoint_
  由于节点数量不会太多，只有一个Get请求，用于获取全部节点。
---


## 3.获取用户信息
  
    "Get: ~?pageNum={}&amount={}"
**说明：** 
* pageNum：当前页
* amount：数据条数

如不填写，则为获取全部



    "Get: ~/{id}
**说明：** 通过id获取user信息


---


## 4.等待队列：
**路径**：_/sys/wait-list_
    "Get: ~?pageNum{}&amount={}"
**说明：** 同其他分页
---
## 5.待办事项(未完成)：
**路径**：_/sys/check-list_



---
## 6.：
**路径**：

---

## 7.查询Gpu资源分配情况
**路径：** _/api/ptr/user/use/info/{type}_
  
    type 为查询的资源类型，目前有：
    3030（共享型） 
    1010（独占型）两种

    此接口会返回所有该类型Gpu资源的使用状况，包括预定用户、使用中用户的id
    只有管理员用户拥有用id查找对应使用者详细信息的权限（对应前端的用户Id查询请求），以此实现权限限制

返回示例：
```json lines
{
  // 由于与前端进行传输的节点Vo对象直接继承了PtrEndpoint类，有部分字段可能不会使用
  // 对于data中未添加注释描述的字段，均可无视
    "code": 200,
    "msg": "操作成功",
    "data": [
        {
          // 节点id
            "id": 5,
          // 节点创建时间
            "created": "2022-07-31T21:33:24",
          // 节点更新时间
            "updated": "2022-11-17T12:28:47",
          // 节点名称
            "name": "system",
            "url": null,
          // 状态，1为开启，0为关闭
            "status": 1,
          // 资源类型
            "resourceType": 3030,
          // 容量（如果为1010，则该字段恒为1）
            "capacity": 5,
          // 描述
            "description": "共享型资源测试1",
            "users": [],
            "userIds": [],
          // 使用中用户列表
            "usingList": [
                {
                  // 用户id
                    "id": 136,
                  //  开始使用日期
                    "started": "2022-11-17",
                  // 更新日期，即续期日期
                    "updated": "2022-11-17",
                  // 过期日期
                    "expired": "2022-11-18"
                }
            ],
          // 
            "bookedList": [
              {
                "id": 137,
              // 开始使用时间
                "started": "2022-12-15",
                "updated": null,
              // 结束使用时间
                "expired": "2022-12-16"
              }
            ],
          // 剩余空间
            "space": 4
        },
        {
            "id": 7,
            "created": "2022-07-12T08:21:51",
            "updated": "2022-11-17T12:28:47",
            "name": "system031",
            "url": null,
            "status": 1,
            "resourceType": 3030,
            "capacity": 10,
            "description": "共享型资源测试2",
            "users": [],
            "userIds": [],
            "usingList": [],
            "bookedList": [],
            "space": 10
        }
    ]
}
```
---

## 8.刷新按钮：
**路径（暂时）：**_/api/ptr/user/fresh_

**说明：** 点击后系统会与Portainer进行数据同步

---
## 9.系统设置：
**路径：**_/sys/setting_

**获取系统设置：**

    "Get: ~"

返回示例：
```json lines
{
    "code": 200,
    "msg": "操作成功",
    "data": {
        // Portainer用户令牌（必须为管理员用户）
        "portainerAccessToken": "ptr_XxtFqKsKO+bJZdXRqHTCw6TrYCaBkG3nT/kcbaKAN7M=",
        // potainerUrl
      	"portainerUrl": "http://8.140.117.144:9000/api",
        // 工单系统令牌
      	"wosAccessToken": "123www",
        // 工单系统url
      	"wosUrl": "http://localhost:8080/backendApi",
        // 更新时间间隔（单位：秒）
      	"timerCheck": 60,
      	//(保留)
        "timerGroupGpuExpire": 6,
        //(保留）
      	"timerSingleGpuExpire": 6,
        // （未启用）独占型Gpu资源自动清理时间 （单位：月）
        "timerGroupGpuClear": 6,
        // （未启用）共享型Gpu资源自动清理时间 （单位：月）
        "timerSingleGpuClear": 6,
        // 自动更新开关
      	"autoCheck": true
    }
}
```

### 还原默认系统设置
    "Get: ~/default" 
**说明：** 将所有系统设置还原为配置文件中设定的默认值


### 修改系统设置:
    "Post :~"
请求示例：
```json lines
{
  // "[需要修改的设置名称]": [value]
  "timerGroupGpuExpire": 3,
  "timerSingleGpuExpire": 4
}
```
**说明：** 返回修改后的设置，内容与Get相同

