# 家庭故事采集本 — 数据流与风险分析

## 一、完整数据流

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              用户交互层                                      │
├─────────────┬──────────────────┬──────────────────┬────────────────────────┤
│  回忆题库     │   时间轴整理       │   照片配文         │   回忆册导出             │
│  /questions  │   /timeline      │   /photos         │   /album               │
├─────────────┼──────────────────┼──────────────────┼────────────────────────┤
│ ① 选择/随机   │ ③ 手动添加事件    │ ④ 上传照片+配文    │ ⑤ 勾选内容              │
│   抽取问题    │   (独立于回答)     │   (base64存储)    │   → 预览                │
│ ② 记录回答    │                  │                  │   → html2canvas导出PNG  │
│   → Answer   │   → TimelineEvent│   → Photo        │                        │
├─────────────┴──────────────────┴──────────────────┴────────────────────────┤
│                         Zustand Store (内存)                                 │
│   answers[]  ·  timelineEvents[]  ·  photos[]  ·  currentCategory          │
├─────────────────────────────────────────────────────────────────────────────┤
│                    localStorage (持久化)                                      │
│   family-story-book_answers       →  Answer[]                               │
│   family-story-book_timelineEvents→  TimelineEvent[]                        │
│   family-story-book_photos        →  Photo[]  (含 base64 dataUrl)           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 各环节数据操作详解

| 环节 | 操作 | 数据创建 | 数据更新 | 持久化时机 | 消费方 |
|------|------|----------|----------|------------|--------|
| ① 选题 | 从静态 questions.ts 读取 | 无 | 无 | 无 | Questions 页面 |
| ② 记录回答 | QuestionCard 翻转 → 填写 → 保存 | `addAnswer()` 创建 Answer | `updateAnswer()` 更新已有回答 | 每次 add/update 立即 `storage.set('answers', ...)` | Questions 展示、Album 导出 |
| ③ 收藏 | 点击心形按钮 | 无 | `toggleFavorite()` 切换 favorite | 立即 `storage.set('answers', ...)` | Questions 筛选收藏 |
| ④ 时间轴 | 手动填写事件表单 | `addTimelineEvent()` | `updateTimelineEvent()` / `deleteTimelineEvent()` | 每次操作立即 `storage.set('timelineEvents', ...)` | Timeline 展示、Album 导出 |
| ⑤ 照片配文 | FileReader → base64 → 保存 | `addPhoto()` | `updatePhoto()` / `deletePhoto()` | 每次操作立即 `storage.set('photos', ...)` | Photos 展示、Album 导出 |
| ⑥ 导出长图 | 勾选 → 预览 → html2canvas | 无持久化数据 | 无 | 无 (纯运行时导出) | 用户下载 PNG |

### 数据流向图（文字版）

```
questions.ts (静态)
    │
    ▼ questionId + questionContent 冗余拷贝
  Answer ──────────────────────────────────────┐
    │                                           │
    │ favorite 字段控制收藏筛选                    │
    │ year 字段 (可选)                            │
    │                                           ▼
    │                                     Album.tsx (按ID筛选)
    │                                           │
    │                                           │
  TimelineEvent (独立创建，与 Answer 无关联)  ────┤
    │                                           │
    │ photoIds 字段存在但从未被写入或读取           │
    │                                           │
    │                                           ▼
    │                                     AlbumContent.tsx (渲染)
    │                                           │
  Photo (base64 dataUrl) ─────────────────────┘
    │
    │ dataUrl = 完整 base64 编码图片
    │
    ▼
  localStorage (5-10MB 上限)
```

---

## 二、关键数据结构关系

### 2.1 四个核心类型

```
Question (静态，约40题)
├── id: string              ← 唯一标识，如 "c1", "w2"
├── category: QuestionCategory  ← 'childhood'|'work'|'marriage'|...
├── content: string         ← 问题文本
└── hint?: string           ← 提示语

Answer (动态，持久化)
├── id: string              ← 自动生成 (时间戳+随机)
├── questionId: string      ← 关联 Question.id
├── questionContent: string ← ⚠️ 冗余拷贝自 Question.content
├── content: string         ← 用户输入的回答文本
├── createdAt: number       ← 创建时间戳
├── favorite: boolean       ← 收藏标记
└── year?: string           ← 年份标注 (可选)

TimelineEvent (动态，持久化)
├── id: string
├── year: string
├── title: string
├── description: string
├── people?: string
├── location?: string
└── photoIds?: string[]     ← ⚠️ 已声明但从未使用

Photo (动态，持久化)
├── id: string
├── dataUrl: string         ← ⚠️ base64 编码图片，体积大
├── title: string
├── people: string
├── location: string
├── year: string
├── story: string
└── createdAt: number
```

### 2.2 实体关系

```
Question ──1:1──▶ Answer        通过 questionId 关联 (非外键约束，仅逻辑关联)
Answer    ──无──▶ TimelineEvent  无任何关联字段，完全独立
Photo     ──无──▶ TimelineEvent  photoIds 字段未被使用，关联缺失
Photo     ──无──▶ Answer         无任何关联

Album.tsx 消费方式：按 ID 独立筛选三类数据，合并渲染，无跨实体关联查询
```

### 2.3 localStorage 键值映射

| Key | 类型 | 大小估算 (文本数据) | 大小估算 (含照片) |
|-----|------|---------------------|-------------------|
| `family-story-book_answers` | `Answer[]` | ~2KB/条 | 同左 |
| `family-story-book_timelineEvents` | `TimelineEvent[]` | ~1KB/条 | 同左 |
| `family-story-book_photos` | `Photo[]` | ~0.5KB/条 (无图) | **1-8MB/条** (含 base64) |

---

## 三、潜在风险点

### 风险 1：`Answer.questionContent` 冗余存储，存在不一致可能

**位置**：[useStore.ts](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/store/useStore.ts#L38-L49) `addAnswer()` / [Questions.tsx](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/pages/Questions.tsx#L59-L66) `handleSaveAnswer()`

**现状**：创建 Answer 时，`questionContent` 从 `Question.content` 复制到 Answer 中。

```typescript
// Questions.tsx L64
addAnswer({ questionId, questionContent, content, favorite, year });
//                    ^^^^^^^^^^^^^^^^ 从 Question.content 拷贝
```

**风险**：
- 如果未来修改 `questions.ts` 中的问题文本，已保存的 Answer 中的 `questionContent` 仍为旧文本，导致不一致
- 当前不存在 `updateAnswer` 对 `questionContent` 字段的更新逻辑，修改后无法同步
- Album 导出时显示的是 Answer 中冗余的 `questionContent`，而非最新的问题文本

**严重程度**：中。当前 questions.ts 为静态数据，不会变更，但架构上存在隐患。

---

### 风险 2：`TimelineEvent.photoIds` 字段已声明但从未使用

**位置**：[types/index.ts](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/types/index.ts#L20-L28) `TimelineEvent` 接口

**现状**：`photoIds?: string[]` 字段在类型定义中存在，但：

- [Timeline.tsx](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/pages/Timeline.tsx) 的表单不包含照片关联输入
- `addTimelineEvent()` / `updateTimelineEvent()` 从未写入 `photoIds`
- [TimelineNode.tsx](file:///Users/qj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/components/TimelineNode.tsx) 不读取 `photoIds`
- [AlbumContent.tsx](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/components/AlbumContent.tsx) 中时间轴部分不渲染关联照片

**风险**：时间轴事件与照片之间的关联功能缺失，PRD 中"照片关联到时间轴"的设计意图未实现。

**严重程度**：中高。这是一个功能缺失，导致数据模型中预设的关联能力无法使用。

---

### 风险 3：Answer 与 TimelineEvent 完全断裂

**位置**：全局架构问题

**现状**：PRD 描述的核心流程为"记录回答 → 将重要回答添加到时间轴"，但实际实现中：

- Answer 和 TimelineEvent 没有任何 ID 交叉引用
- 没有"从回答创建时间轴事件"的 UI 入口或业务逻辑
- 用户必须在时间轴页面手动重新输入已在回答中记录的内容
- 两个模块的数据完全独立，无法互相查询

**风险**：用户需要重复录入相同内容，体验割裂；同一故事内容在 Answer.content 和 TimelineEvent.description 中可能出现不同版本。

**严重程度**：高。违背了 PRD 设计意图，用户体验有严重缺陷。

---

### 风险 4：Photo.dataUrl 以 base64 存入 localStorage，容量风险极高

**位置**：[Photos.tsx](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/pages/Photos.tsx#L33-L43) 文件读取逻辑 / [useStore.ts](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/store/useStore.ts#L111-L122) `addPhoto()`

**现状**：
```typescript
// Photos.tsx L37-42: 直接读取为 base64，无任何压缩
reader.readAsDataURL(file);  // 原始尺寸，无压缩

// useStore.ts L117-120: 完整 base64 存入 localStorage
storage.set('photos', photos);  // 含完整 dataUrl
```

**容量分析**：

| 照片来源 | 原始大小 | base64 后大小 | 5MB 限制可存张数 |
|----------|----------|--------------|------------------|
| 手机照片 (12MP, JPEG) | 3-5 MB | 4-6.7 MB | **0-1 张** |
| 平板/相机照片 | 5-15 MB | 6.7-20 MB | **0 张** |
| 压缩后 (800px宽, JPEG 80%) | 100-300 KB | 130-400 KB | 12-38 张 |
| 缩略图 (400px宽, JPEG 70%) | 30-80 KB | 40-107 KB | 47-125 张 |

> 注：localStorage 的实际限制为 **5 MB**（Chrome/Firefox/Safari 统一限制），key + value 合计计算。UTF-16 编码下，每个字符占 2 字节，因此 base64 字符串的实际存储占用约为 base64 字符串长度的 2 倍。

**更精确的计算**：
- 一张 3MB 的 JPEG → base64 约 4MB 字符 → UTF-16 存储 ≈ **8MB** → 已超过 5MB 限制
- 即使是 1MB 的 JPEG → base64 约 1.33MB 字符 → UTF-16 存储 ≈ **2.67MB** → 扣除其他数据后约能存 **1 张**

**结论**：当前架构下，用户上传 1-2 张原始尺寸照片后，localStorage 即会达到容量上限。**照片数量增长到几十张在当前方案下完全不可行**，即使是 5-10 张也需要先做大幅压缩。

---

### 风险 5：localStorage 写入失败静默吞错，导致内存/存储状态不一致

**位置**：[storage.ts](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/utils/storage.ts#L14-L19)

**现状**：
```typescript
set<T>(key: string, value: T): void {
  try {
    localStorage.setItem(STORAGE_PREFIX + key, JSON.stringify(value));
  } catch (e) {
    console.warn('Storage save failed:', e);  // 仅 console.warn
  }
}
```

**风险**：
1. 当 localStorage 满时，`setItem()` 抛出 `QuotaExceededError`
2. `storage.set()` 捕获异常后仅输出 `console.warn`，不抛出、不返回错误
3. Zustand 的 `set()` 已经成功执行（内存状态已更新），但 localStorage 未更新
4. 用户看到的数据看似保存成功，但刷新页面后数据回退到上一次成功写入的状态
5. 对于 photos 操作，这意味着上传照片后刷新页面照片消失

**严重程度**：高。用户可能丢失数据而毫不知情。

---

### 风险 6：QuestionCard 组件内部状态与外部 Store 可能不同步

**位置**：[QuestionCard.tsx](file:///Users/zqj/Desktop/zqj-52/zqj-52-代码理解-17/zqj-52-17/src/components/QuestionCard.tsx#L22-L24)

**现状**：
```typescript
const [answerContent, setAnswerContent] = useState(existingAnswer?.content || '');
const [year, setYear] = useState(existingAnswer?.year || '');
const [isFavorite, setIsFavorite] = useState(existingAnswer?.favorite || false);
```

**风险**：`useState` 的初始值仅在组件首次挂载时生效。如果 `existingAnswer` 在组件已挂载后发生变更（如从其他地方更新了同一个回答），组件内部的 `answerContent`、`year`、`isFavorite` 不会自动更新，导致显示与实际数据不一致。

**严重程度**：低。当前使用场景中同一问题不会同时在多个地方编辑，但架构上存在隐患。

---

## 四、风险总结矩阵

| 编号 | 风险 | 严重程度 | 影响范围 | 是否影响核心功能 |
|------|------|----------|----------|------------------|
| 1 | questionContent 冗余存储 | 中 | 数据一致性 | 否（当前静态题库不变） |
| 2 | photoIds 字段未使用 | 中高 | 时间轴-照片关联 | 是（功能缺失） |
| 3 | Answer 与 TimelineEvent 断裂 | 高 | 跨模块协作 | 是（违背 PRD 设计） |
| 4 | base64 照片容量溢出 | 高 | 数据持久化 | 是（1-2张即满） |
| 5 | localStorage 写入静默失败 | 高 | 数据可靠性 | 是（数据丢失） |
| 6 | QuestionCard 内部状态不同步 | 低 | UI 显示 | 否（边缘场景） |

---

## 五、改进建议

### 建议 1：图片存储方案重构（优先级：最高）

**方案 A：IndexedDB 替代 localStorage 存储图片**
- 使用 `idb-keyval` 或原生 IndexedDB API 存储 Photo 对象
- IndexedDB 无 5MB 限制，可存储数百 MB 数据
- 保留 Zustand 用于内存状态管理，photos 数据从 IndexedDB 加载

**方案 B：上传时压缩 + 降分辨率**
- 使用 Canvas API 或 `browser-image-compression` 库压缩图片
- 建议参数：最大宽度 1200px，JPEG quality 0.7，预计单张 100-200KB
- 压缩后 base64 存入 localStorage，5MB 约可存 15-25 张
- 仍需配合容量检测和用户提示

**方案 C（推荐）：A + B 组合**
- 图片存 IndexedDB，上传时仍做压缩（降低内存占用和导出时的渲染压力）
- localStorage 仅存文本数据（answers、timelineEvents、photos 元数据）
- Photo 类型中 `dataUrl` 改为 `blobKey`，指向 IndexedDB 中的 Blob

### 建议 2：localStorage 写入失败处理（优先级：高）

```typescript
set<T>(key: string, value: T): boolean {
  try {
    localStorage.setItem(STORAGE_PREFIX + key, JSON.stringify(value));
    return true;
  } catch (e) {
    console.error('Storage save failed:', e);
    return false;  // 让调用方感知失败
  }
}
```

在 Zustand action 中检查返回值：
```typescript
addPhoto: (photo) => {
  const newPhoto = { ...photo, id: generateId(), createdAt: Date.now() };
  set((state) => {
    const photos = [newPhoto, ...state.photos];
    const success = storage.set('photos', photos);
    if (!success) {
      alert('存储空间不足，照片未能保存。建议清理旧照片或压缩后重新上传。');
      return { photos: state.photos };  // 回滚内存状态
    }
    return { photos };
  });
};
```

### 建议 3：Answer 与 TimelineEvent 建立关联（优先级：高）

- 在 Answer 中添加 `timelineEventId?: string` 字段
- 在 Questions 页面增加"添加到时间轴"按钮
- 点击后自动将回答内容（questionContent + content + year）预填到时间轴事件创建表单
- 创建成功后回写 `timelineEventId` 到 Answer，建立双向关联

### 建议 4：实现 TimelineEvent.photoIds 功能（优先级：中高）

- 在 Timeline 事件编辑表单中添加照片选择器
- 从已有 photos 列表中勾选关联照片
- 在 TimelineNode 和 AlbumContent 中渲染关联照片
- 删除照片时清理相关 TimelineEvent.photoIds

### 建议 5：消除 questionContent 冗余（优先级：低）

- 方案 A：Answer 中移除 `questionContent`，渲染时通过 `questionId` 从 questions.ts 实时查询
- 方案 B：保留冗余但视为快照（历史记录不应随问题文本变更而改变），在代码注释中明确意图

### 建议 6：QuestionCard 状态同步（优先级：低）

- 将 `useState` 替换为受控模式或使用 `useEffect` 监听 `existingAnswer` 变化同步内部状态
```typescript
useEffect(() => {
  setAnswerContent(existingAnswer?.content || '');
  setYear(existingAnswer?.year || '');
  setIsFavorite(existingAnswer?.favorite || false);
}, [existingAnswer]);
```

---

## 六、技术栈参考

| 依赖 | 版本 | 用途 |
|------|------|------|
| React | 18 | UI 框架 |
| TypeScript | 5.x | 类型系统 |
| Zustand | ^4 | 状态管理 |
| React Router DOM | ^6 | 路由 |
| TailwindCSS | ^3 | 样式 |
| html2canvas | ^1 | DOM→图片导出 |
| Lucide React | - | 图标库 |
| Vite | ^5 | 构建工具 |

---

*本文档基于项目源码静态分析生成，梳理了"选题提问→记录回答→收藏/时间轴关联→回忆册导出长图"的完整数据流，识别了 6 个潜在风险点并给出改进建议。*
