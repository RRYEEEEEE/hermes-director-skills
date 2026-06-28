# 数字分镜与AI工具 — 从纸笔到像素

## 核心哲学
工具不重要——**思考方式**重要。无论你用铅笔还是AI，分镜的本质没有变：在拍摄前"看到"你的电影。

## 一、分镜工具谱系

### 1. 传统工具
| 工具 | 适合谁 | 优势 |
|------|--------|------|
| 铅笔+纸 | 所有人 | 最快、零成本、无学习曲线 |
| 分镜模板打印 | 初学者 | 有格子有标注栏 |
| 马克笔+速写本 | 能画的人 | 快速大面积填色 |

### 2. 数字绘图
| 工具 | 适合谁 | 优势 |
|------|--------|------|
| Procreate (iPad) | 能画的人 | 图层、快速擦改 |
| Photoshop | 精细控制 | 照片拼贴+手绘混合 |
| Storyboarder (免费) | 所有人 | 专为分镜设计 |
| FrameForge | 需要景深/角度准确性 | 3D空间模拟 |

### 3. AI工具
| 工具 | 做什么 | 怎么做 |
|------|--------|--------|
| Midjourney/DALL-E | 生成分镜画面 | 提示词描述镜头 |
| ComfyUI | 可控角色一致性 | 工作流保持角色外观 |
| Runway/Pika | 生成分镜动态预览 | 图→短视频 |
| Storyboarder.ai | AI辅助分镜 | 文字→分镜格 |

## 二、照片分镜法 (Photo Storyboarding)

### 1. 照片拼贴
- 不需要画工的方法：拍照片，拼成分镜
- 用手机在真实场景中拍不同角度的照片
- 在PPT/Keynote中排列 = 分镜
- **优势**：光影是真实的，景别是准确的

### 2. 3D预览 (Previs)
- 用Blender/Unreal Engine搭建简单场景
- 放置虚拟摄影机 → 输出画面
- 可以测试摄影机运动路径
- **哪怕是最简单的方块人+方盒子 = 比画的分镜更准确的空间判断**

### 3. 真人站位照
- 让朋友/自己站在场景中
- 手机从不同角度拍
- 这是最快最便宜的分镜方式
- **短剧最推荐**：开拍前一天去场景里用手机拍一圈 = 最高效的"分镜"

## 三、AI分镜工作流

### 1. AI辅助分镜的4步
```
Step 1: 文字→画面描述
  写每个格子的详细描述（景别、角度、动作、光线）

Step 2: 生成关键帧
  用Midjourney/DALL-E/ComfyUI生成关键画面
  
Step 3: 排列与标注
  把生成的画面放进分镜模板，标注镜头信息

Step 4: 生成动态预览（可选）
  用Runway/Pika把关键帧变成2-3秒视频
```

### 2. AI分镜提示词模板
```
[景别], [角度], [角色描述], [动作], [光线], [氛围], [风格]

示例:
Medium close-up, eye level, a young woman in her 30s,
looking down at a letter, soft window light from left,
melancholic atmosphere, photorealistic style
```

### 3. AI分镜的坑
- **角色一致性**：AI每次生成的"同一个人"可能长得不同
  - 解决：用ComfyUI工作流锁定种子和参考图
- **空间不一致**：每次生成的背景可能不一样
  - 解决：先生成"空间参考图"（空房间），再生成角色
- **AI"过度设计"**：AI喜欢加很多不必要的细节
  - 解决：提示词加"simple composition, minimal background"
- **姿势不准确**：AI很难精确控制人物姿势
  - 解决：用真人照片作为参考图(img2img)

### 4. AI分镜 vs 传统分镜
| | 传统分镜 | AI分镜 |
|---|---------|--------|
| 速度 | 快（画得不好也快） | 中等（需要调整提示词） |
| 精确度 | 你画什么就是什么 | AI可能有意外（好或坏） |
| 氛围感 | 依赖你的画工 | AI擅长 | 
| 可修改性 | 重画 | 改提示词 |
| 沟通效果 | 清晰但粗糙 | 精美但可能误导 |
| **最佳用途** | **结构规划** | **氛围预览/投资方展示** |

## 四、分镜→拍摄的工作流

### 1. 从分镜到Shot List
- 分镜 = 画面 → Shot List = 拍摄指令
- Shot List 包含：
  - 镜头号 | 景别 | 焦距 | 运动 | 光位 | 时长 | 备注
- 一个分镜格 = Shot List中的一行

### 2. 从分镜到拍摄顺序
- 不要在拍摄日按故事顺序拍
- 按机位分组：
  - 同一方向的镜头一起拍（不用每次重新布光）
  - 同一场景的镜头一起拍（不用换场景）
- **原则**：分镜帮你按故事思考 → Shot List帮你按效率拍摄

### 3. 分镜作为现场参考
- 打印分镜带到片场
- 每拍完一个镜头就划掉
- 勾选 ≠ 删掉——拍完但可以标记"OK/备用/重拍"

## 五、短剧/AI短剧的分镜工具推荐

### 最低成本方案
1. A4纸 + 铅笔（画俯视图和火柴人）
2. 手机拍照（场景中实际站位）
3. PPT排列（照片拖进去 + 标注）

### AI增强方案
1. ComfyUI（生成风格统一的分镜画面）
2. 打印或iPad展示
3. 导出为PDF发给团队

### 完整方案
1. Storyboarder/FrameForge（3D空间布局）
2. AI生成氛围帧
3. 导出Shot List + 拍摄日程表

## 六、名句摘录
> "The best storyboard tool is the one you actually use."
> "AI doesn't replace thinking about your shots — it makes your thinking visible faster."
> "A bad drawing with good thinking beats a beautiful render with no thinking."

## 参考资源
- Storyboarder (免费): https://wonderunit.com/storyboarder/
- FrameForge: https://www.frameforge.com/
- Storyboarder.ai: AI辅助分镜工具

## 应用于短视频/AI短剧
1. **手机拍照分镜**：开拍前一天去场景手机拍一圈=最快最准
2. **AI氛围帧**：用ComfyUI生成每集3张关键氛围图
3. **PPT分镜**：不是玩笑——PPT是最好用的分镜排版工具
4. **Shot List = 分镜的拍摄版本**：分镜给眼睛看，Shot List给执行力看
5. **现场打印**：拍一个划一个——物理的掌控感
