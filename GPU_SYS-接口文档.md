## 基本说明:

## 接口列表：

- 系统日志（只读）
- 等待队列（只读）
- 待办事项
- Gpu节点信息
- Portainer 节点用户
- 刷新数据
- 系统设置


## 接口详情：

---

### 系统日志(未完成)：
**路径**：_/sys/log_
#### 接口：获取日志

### 等待队列(未完成)：
**路径**：_/sys/wait-list_
### 待办事项(未完成)：
**路径**：_/sys/todo-list_

### Gpu节点信息(未完成)：
**路径**：_/api/ptr/endpoint_

### 刷新按钮：
**路径（暂时）：**_/api/ptr/user/fresh_

**说明：** 点击后系统会与Portainer进行数据同步
### 系统设置：
**路径：**_/sys/setting_

**获取系统设置：**
**Get	:~**
返回示例：
```json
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

#### 修改系统设置:
**Post :~**
请求示例：
```json
{
  // "[需要修改的设置名称]": [value]
  "timerGroupGpuExpire": 3,
  "timerSingleGpuExpire": 4
}
```
	返回修改后的设置，内容与Get相同
