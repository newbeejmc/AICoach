# 健身动作AI识别系统 - MediaPipe 集成方案

## 1. 处理流程
1. 输入媒体（图片/视频）。
2. 使用 MediaPipe Pose 抽取 33 关键点。
3. 映射为 17 点（与规则库一致）。
4. 计算关节角度、躯干倾斜、稳定性指标。
5. 对照动作规则输出评分和问题项。

## 2. 关键点定义（17 点）
`nose, left/right shoulder, left/right elbow, left/right wrist, left/right hip, left/right knee, left/right ankle, left/right heel, left/right foot_index`

## 3. 角度计算
设三点 A-B-C，关节点为 B：
```text
angle = arccos( dot(BA, BC) / (|BA|*|BC|) ) * 180/pi
```

## 4. 动作规则示例

### 深蹲 squat
- 下蹲最低点膝角：75°~110°
- 躯干前倾角：10°~45°
- 膝盖与脚尖方向偏差：< 15°

### 俯卧撑 push_up
- 最低点肘角：70°~100°
- 身体直线度（肩-髋-踝夹角）：> 160°

## 5. 评分算法（规则法）
总分 100，分项权重：
- 关节角度准确度 50%
- 稳定性与节奏 20%
- 动作幅度 20%
- 完整性（可见关键点）10%

示例：
```text
score = 100 - Σ(各规则偏差罚分)
最终分数 clamp 到 [0,100]
```

## 6. 输出结构
```json
{
  "keypoints": [{"frame":1,"points":[...]}],
  "angles": [{"name":"left_knee","value":92.1}],
  "issues": [{"code":"knee_valgus","severity":3}],
  "score": 82.5
}
```

## 7. 性能策略
- 视频按固定帧率（如 8 FPS）抽帧。
- 优先处理关键阶段帧（起始/最低点/结束）。
- Worker 使用批量任务与缓存，降低重复计算。
