# 健身动作AI识别系统 - API 接口文档（MVP）

Base URL: `/api/v1`

## 1. 认证

### 1.1 注册
`POST /auth/register`

请求：
```json
{"username":"tom","email":"tom@example.com","password":"Pass@123"}
```
响应：
```json
{"user_id":1001}
```

### 1.2 登录
`POST /auth/login`

请求：
```json
{"account":"tom","password":"Pass@123"}
```

响应：
```json
{"access_token":"jwt-token","token_type":"bearer","expires_in":86400}
```

## 2. 文件上传

### 2.1 获取上传签名
`POST /media/upload-policy`

请求：
```json
{"media_type":"video","ext":"mp4","size":10485760}
```
响应：
```json
{"upload_url":"https://...","object_key":"media/u1001/20260408_xxx.mp4","public_url":"https://..."}
```

## 3. 分析任务

### 3.1 创建任务
`POST /tasks`

请求：
```json
{"action_type":"squat","media_type":"video","media_url":"https://.../xxx.mp4"}
```
响应：
```json
{"task_id":9001,"status":"pending"}
```

### 3.2 查询任务状态
`GET /tasks/{task_id}`

响应：
```json
{"task_id":9001,"status":"running","progress":65}
```

### 3.3 获取分析报告
`GET /tasks/{task_id}/report`

响应：
```json
{
  "task_id":9001,
  "action_type":"squat",
  "total_score":82.5,
  "issues":[
    {"body_part":"knee","description":"膝盖内扣","tip":"膝盖对齐脚尖"}
  ],
  "suggestion":"先做徒手深蹲3组，每组12次",
  "compare_video_url":"https://.../compare_9001.mp4"
}
```

## 4. 枚举接口
- `GET /meta/action-types`
- `GET /meta/rules/{action_type}`

## 5. 错误码
| code | 含义 |
|---|---|
| 40001 | 参数错误 |
| 40002 | 文件格式不支持 |
| 40003 | 文件大小超限 |
| 40101 | 未登录或 token 失效 |
| 40401 | 任务不存在 |
| 50001 | 推理失败 |

## 6. OpenAPI 约束
- 所有接口返回统一结构：`{code, message, data, request_id}`。
- 需要鉴权接口使用 Bearer Token。
- 上传限制：视频 <= 30 秒且 <= 50MB，图片 <= 10MB。
- MVP 测试端为桌面浏览器 Web 客户端。
