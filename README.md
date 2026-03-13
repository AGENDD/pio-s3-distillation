# PIO S3 轨迹预测数据蒸馏与清洗报告

## 1. 项目概述

本报告记录了 PIO Benchmark S3 阶段（2D 轨迹预测）的数据蒸馏过程。目标是利用多个 VLM（Vision-Language Model）的集体智慧，为 100 条机器人操作任务生成高质量的轨迹 Ground Truth (GT)。

**核心思路**：多模型推理 → 交叉评分 → 质检筛查 → 迭代修正

---

## 2. 参与模型

| 模型 | 供应商 | 推理覆盖率 | 角色 |
|------|--------|-----------|------|
| gemini-3-pro-preview | Google | 100/100 | 推理 + 评估 |
| gpt-5 | OpenAI | 100/100 | 推理 + 评估 |
| gpt-5-mini | OpenAI | 100/100 | 推理 + 评估 |
| qwen3-max | 阿里 | 100/100 | 推理 + 评估 |
| o3 | OpenAI | 91/100 | 推理 + 评估 |
| claude-opus-4-1 | Anthropic | 73/100 | 推理 + 评估 |
| claude-sonnet-4 | Anthropic | 73/100 | 推理 + 评估 |
| gemini-3-pro-image-preview | Google | 15/100 | 推理 + 评估（平台不稳定） |

所有 API 调用通过公司 Luban 平台（ai-hub.xiaopeng.com）代理。

---

## 3. 数据蒸馏流水线

### 3.1 阶段一：多模型并行推理

**输入**：100 条 S3 数据（图片 + 任务描述 + 末端执行器坐标）

**过程**：
- 将每条数据的图片和任务 prompt 发送给 8 个 VLM
- 模型返回归一化 2D 轨迹点序列 `[{x, y}, ...]`
- 对 51 条缺少末端执行器坐标的数据，使用专门的 prompt 让模型自行识别起点
- 异步并发调用（总并发 40，每模型并发 5），全量推理耗时约 20 分钟

**输出**：每条数据最多 8 个候选轨迹，共 652 个有效结果

**可视化规范**：
- 每个轨迹点标注序号（1, 2, 3, ...）
- 相邻点之间用箭头表示方向
- 红色圆圈 = 起点，蓝色圆圈 = 终点，绿色圆圈 = 中间路径点
- 图片顶部黑色横幅显示任务描述

### 3.2 阶段二：交叉对比评分（第 1 轮）

**方法**：对每条数据，将所有模型的可视化图片同时作为多图输入发送给 judge 模型，让 judge 一次性对比排序打分。

**评分体系**：
| 分数 | 含义 |
|------|------|
| 5 | 优秀 — 覆盖所有关键点，可完成任务 |
| 4 | 基本正确，有小瑕疵 |
| 3 | 大方向正确，但存在重要缺陷 |
| 2 | 方向勉强正确，整体不满足要求 |
| 1 | 路径无意义，无法完成任务 |

**评估维度**：
1. 方向准确性：路径是否朝向正确目标
2. 关键点覆盖：是否触及关键接触点
3. 任务可行性：机器人能否沿此路径完成任务
4. 轨迹质量：路径是否平滑、高效、空间合理

**规模**：8 个 judge × 100 条数据 = 800 次对比评估调用（每次传入 7 张图片，judge 不评价自己的轨迹）

**图片压缩**：为提高 API 响应速度，vis.png（~380KB）在发送前压缩为 JPEG（512px 宽，质量 70%），体积降至 ~23KB，缩小 17 倍。

**结果**：
- 成功调用：681/800（85.1%）
- gemini-3-pro-image-preview 作为 judge 时大量失败（仅 15 条有效评分）

**各模型被选为最佳 GT 的次数**：

| 模型 | 最佳 GT 次数 | 平均得分 |
|------|-------------|---------|
| gemini-3-pro-preview | 36 | 3.475 |
| gpt-5 | 28 | 3.322 |
| o3 | 15 | 3.301 |
| gpt-5-mini | 6 | 2.898 |
| claude-sonnet-4 | 6 | 2.911 |
| claude-opus-4-1 | 5 | 3.176 |
| qwen3-max | 4 | 2.433 |

### 3.3 阶段三：多模型投票质检（第 1 轮）

**方法**：对每条数据的最佳 GT，将其可视化图片发送给所有 8 个 VLM，每个模型独立判断轨迹是否合理（pass/fail），超过半数投 fail 的标记为有问题。

**规模**：8 judge × 100 条 = 800 次调用

**结果**：
- **53 条通过质检**（半数以上投 pass）
- **47 条未通过**（半数以上投 fail）

**第 1 轮质检 fail 数据中，原始最佳模型分布**：

| 模型 | fail 数据条数 |
|------|-------------|
| gpt-5 | 13 |
| gemini-3-pro-preview | 12 |
| o3 | 9 |
| gpt-5-mini | 5 |
| claude-opus-4-1 | 3 |
| qwen3-max | 3 |
| claude-sonnet-4 | 2 |

### 3.4 阶段四：反馈驱动重选（第 2 轮）

**方法**：对 47 条质检失败的数据，将上轮质检的具体失败原因（如"轨迹没到达目标物体"、"方向反了"等）作为上下文，附加到对比评估 prompt 中，让 judge 重新审视所有候选轨迹，重新排序选最佳。

**Prompt 增强**：
```
### Previous quality check feedback
The previously selected trajectory was flagged as problematic:
- claude-sonnet-4: The trajectory does not reach the target object...
- o3: Path only slides across the surface, never lifts upward...
Pay special attention to the criticisms above.
```

**结果**：
- 47 条中 **37 条更换了最佳模型**
- 二次质检：**20 条通过**，27 条仍有问题

### 3.5 阶段五：增强推理重试（第 3 轮）

**方法**：对仍然 fail 的 27 条最难数据，使用增强 prompt 重新让所有 8 个模型推理一次。增强 prompt 包含：
1. 之前的失败原因作为反面教材
2. 更详细的推理指引（要求模型先分析源物体位置、目标位置、操作顺序）
3. 明确要求规避之前的错误

**推理结果**：55/216 成功（25.5%），说明这些确实是最难的 case

**重新评估后**：27 条中 **14 条更换了模型**

---

## 4. 可视化示例

### 4.1 高质量 GT 示例（质检通过，高分）

**#046** — 任务：Clean the table using existing object on the table（得分 5.0，模型：gpt-5）

![046_gpt-5](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/046_gpt-5.png)

**#031** — 任务：Pick up the green chip bag on the table（得分 4.71，模型：gemini-3-pro-preview）

![031_gemini-3-pro-preview](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/031_gemini-3-pro-preview.png)

**#036** — 任务：Pick up the apple and put it to the left of the water bottle（得分 4.71，模型：gemini-3-pro-preview）

![036_gemini-3-pro-preview](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/036_gemini-3-pro-preview.png)

### 4.2 重选成功示例（第 1 轮质检失败 → 重选后通过）

**#092** — 任务：pick up the Pringles can and place it on top of the RTX box（重选后得分 4.14，模型：gemini-3-pro-preview）

![092_gemini-3-pro-preview](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/092_gemini-3-pro-preview.png)

**#025** — 任务：Pick up the right rubber glove and place it on the table（重选后得分 3.71，模型：o3）

![025_o3](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/025_o3.png)

### 4.3 仍有问题的困难 case

**#009** — 任务：lift the toilet lid to open it（fail=5/8，模型：gpt-5）
> 质检反馈：轨迹沿马桶盖表面滑动，没有向上抬起的动作，无法完成开盖

![009_gpt-5](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/009_gpt-5.png)

**#042** — 任务：Open the top drawer by pulling the handle（fail=7/8，模型：gemini-3-pro-preview）
> 质检反馈：轨迹向下滑动而非向外拉，无法拉开抽屉

![042_gemini-3-pro-preview](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/042_gemini-3-pro-preview.png)

**#066** — 任务：pick up the olive oil bottle and move it to the counter（fail=7/8，模型：gpt-5）
> 质检反馈：轨迹指向灶台而非橄榄油瓶，目标物体识别错误

![066_gpt-5](https://raw.githubusercontent.com/AGENDD/pio-s3-distillation/main/s3_best_gt_vis/066_gpt-5.png)

---

## 5. 最终结果

### 5.1 总体数据质量

| 指标 | 值 |
|------|-----|
| 总数据量 | 100 条 |
| 有效轨迹 | 100 条（100%） |
| 最终质检通过 | 73 条（73%） |
| 仍有问题（经三轮优化） | 27 条（27%） |
| 通过数据平均得分 | 3.969 |
| 未通过数据平均得分 | 3.447 |
| 全部数据平均得分 | 3.828 |

### 5.2 最终最佳模型分布

| 模型 | 被选为最佳 GT | 占比 |
|------|-------------|------|
| gemini-3-pro-preview | 31 | 31% |
| gpt-5 | 24 | 24% |
| o3 | 14 | 14% |
| gpt-5-mini | 14 | 14% |
| claude-sonnet-4 | 7 | 7% |
| claude-opus-4-1 | 6 | 6% |
| qwen3-max | 3 | 3% |
| gemini-3-pro-image-preview | 1 | 1% |

### 5.3 仍有问题的 27 条数据分析

**任务类型分布**：
| 类型 | 数量 | 占比 |
|------|------|------|
| 开关操作（open/close drawer, door, lid） | 11 | 40.7% |
| 移动/推动（move, push） | 7 | 25.9% |
| 拾取放置（pick and place） | 6 | 22.2% |
| 其他（倒水、擦拭、挤压等） | 3 | 11.1% |

**典型困难 case**：

| 数据 | 任务 | 难点 |
|------|------|------|
| #042 | 拉开顶部抽屉 | 需要向外拉的 3D 动作，2D 轨迹难以表达 |
| #066 | 拿起橄榄油瓶放到台面 | 物体识别困难，多个瓶子容易混淆 |
| #073 | 打开牙膏盖放回台面 | 多步精细操作，旋转+放置 |
| #094 | 盖上品客薯片盖子并放回原位 | 需要先盖盖子再移动，顺序复杂 |

---

## 6. 技术实现细节

### 6.1 并发架构

```
全局信号量 (concurrency=60)
  └─ 每模型信号量 (per_model=10)
       └─ aiohttp 异步请求
            └─ 单请求超时 (45-90s)
                 └─ 重试逻辑 (max_retry=2-3)
```

### 6.2 API 适配

针对不同模型族的 API 格式差异做了适配：
- **Gemini**：使用 `inlineData` 格式传图片，通过 `generateContent` 端点
- **Claude**：使用 `base64` source 格式，通过 `rawPredict` 端点
- **GPT/O3**：使用 `image_url` 格式（data URI），通过 `chat/completions` 端点
- **Qwen**：使用与 GPT 兼容的格式

### 6.3 关键优化

1. **图片压缩**：评估阶段发送前将 PNG（~380KB）压缩为 JPEG（~23KB），减少传输量 17 倍
2. **按需加载**：图片 base64 在请求时实时生成，避免一次性加载 650 张图片占满内存
3. **增量缓存**：每 50 次请求自动保存缓存，防止中断丢失进度
4. **asyncio.timeout**：防止单个请求挂死拖慢整体进度

---

## 7. 产出文件

| 文件 | 说明 |
|------|------|
| `s3_best_gt.json` | 最终 100 条最佳 GT（含轨迹坐标、得分、模型来源） |
| `s3_best_gt_vis/` | 100 张最佳 GT 可视化图片（命名：`{序号}_{模型}.png`） |
| `s3_qa_flagged.json` | 第 1 轮质检标记的 47 条问题数据（含投票详情和原因） |
| `s3_qa_round2_flagged.json` | 最终仍有问题的 27 条数据（含投票详情和原因） |
| `s3_reselect_details.json` | 第 2 轮重选详情（新旧模型对比、得分变化） |
| `pio_s3_results/` | 所有模型的原始推理结果（info.npy + vis.png） |

---

## 8. 结论与建议

### 8.1 关键发现

1. **单模型不可靠**：没有任何模型能在所有任务上表现最优，多模型集成是必要的
2. **交叉评分有效**：多模型对比评分比单独打分更公正，能有效发现轨迹缺陷
3. **迭代修正提升显著**：三轮迭代将质检通过率从 53% 提升到 73%
4. **任务难度差异大**：简单拾取任务通过率高，多步精细操作（抽屉、盖盖子）是主要瓶颈
5. **2D 轨迹的固有局限**：部分任务（拉抽屉、抬盖子）需要深度方向运动，2D 轨迹表达能力不足

### 8.2 对 27 条未通过数据的建议

1. **人工审核**：这些数据建议人工检查，可能需要手动标注
2. **降低标准**：部分数据（得分 3.0-3.5）的轨迹"大方向正确"，对于粗粒度 benchmark 可能仍可接受
3. **任务简化**：部分多步任务可拆分为子任务分别标注

### 8.3 流水线可复用性

本流水线可推广到其他轨迹标注任务：
- 多模型推理保证候选多样性
- 交叉对比评分避免单一评判偏差
- 质检+反馈重选实现自动化迭代优化
- 增强 prompt 利用失败经验引导改进
