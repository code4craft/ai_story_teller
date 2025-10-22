# AI故事讲述器 - 项目详细分析

## 项目概览

**AI故事讲述器（AI Story Teller）** 是一个基于TypeScript的全栈智能语音故事创作平台，集成火山引擎（ByteDance）TTS API，为内容创作者提供从剧本创作到语音合成的一站式解决方案。

### 核心定位
- **目标用户**：内容创作者、童话故事作者、有声读物制作者
- **核心价值**：自动化多角色语音故事生成，降低有声内容制作门槛
- **技术特色**：智能剧本解析 + 多音色管理 + 批量语音合成

---

## 技术架构

### 1. 技术栈

#### 前端（Frontend）
```
技术栈：
- React 18.2.0 + TypeScript 4.9.5
- Ant Design 5.12.8 (UI组件库)
- React Router 6.20.1 (路由管理)
- React Query 3.39.3 (数据请求与缓存)
- Axios 1.6.2 (HTTP客户端)
- Monaco Editor (代码/Markdown编辑器)

运行端口：3000
```

#### 后端（Backend）
```
技术栈：
- Node.js + Express 4.18.2
- TypeScript 5.3.2
- MongoDB 8.0.3 + Mongoose (数据库)
- Joi 17.11.0 (数据验证)
- Axios (TTS API调用)
- Multer (文件上传)

运行端口：3001
```

#### Python脚本（Scripts）
```
用途：
- 批量故事转换
- 剧本解析
- TTS客户端调用
- 数据导入导出

依赖：
- loguru (日志)
- tqdm (进度条)
- PyYAML (配置解析)
```

### 2. 系统架构图

```
┌──────────────────────────────────────────────────────────────┐
│                        用户界面层                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  音色管理   │  │  角色管理   │  │  剧本创作   │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  任务监控   │  │  故事管理   │  │  音频播放   │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                    React Frontend (Port 3000)                │
└────────────────────────┬─────────────────────────────────────┘
                         │ HTTP/REST API
┌────────────────────────▼─────────────────────────────────────┐
│                     业务逻辑层                                │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │  TTSService      │  │  ScriptParser    │                 │
│  │  (语音合成服务)  │  │  (剧本解析)      │                 │
│  └──────────────────┘  └──────────────────┘                 │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │ ConversionService│  │  Controllers     │                 │
│  │  (转换任务管理)  │  │  (路由控制器)    │                 │
│  └──────────────────┘  └──────────────────┘                 │
│               Express Backend (Port 3001)                    │
└────────────┬─────────────────────────┬───────────────────────┘
             │                         │
             │                         │
┌────────────▼─────────────┐  ┌───────▼──────────────────────┐
│      数据持久层           │  │     外部服务层                │
│                          │  │                               │
│  MongoDB Database        │  │  火山引擎TTS API              │
│  ┌────────────────────┐  │  │  ┌─────────────────────────┐ │
│  │ Voice Collection   │  │  │  │ 280+ 音色库             │ │
│  │ Character          │  │  │  │ 文本转语音服务          │ │
│  │ StorySeries        │  │  │  │ 参数调节（速度/音量）   │ │
│  │ Chapter            │  │  │  └─────────────────────────┘ │
│  │ ConversionTask     │  │  │                               │
│  └────────────────────┘  │  │                               │
└──────────────────────────┘  └───────────────────────────────┘
```

### 3. 数据流转过程

```
1. 内容创作
   └─> 用户在前端创建故事系列和章节
   └─> 使用Markdown格式编写对话脚本
   └─> 格式：（角色名）：对话内容

2. 脚本解析
   └─> ScriptParserService 解析剧本内容
   └─> 正则匹配提取角色和对话文本
   └─> 生成对话序列数组

3. 角色匹配
   └─> 从数据库查询角色音色配置
   └─> 自动匹配角色名称
   └─> 未匹配角色使用默认音色

4. 语音合成
   └─> ConversionService 创建转换任务
   └─> 逐条对话调用 TTSService
   └─> TTSService 请求火山引擎API
   └─> 返回base64编码的MP3音频

5. 文件管理
   └─> Buffer合并所有对话音频
   └─> 保存到 uploads/audio/ 目录
   └─> 更新数据库记录（audio_file_path）
   └─> 前端通过 /audio/:filename 访问
```

---

## 核心功能模块

### 1. 音色管理系统

**位置**：`backend/src/models/Voice.ts`、`frontend/src/pages/VoiceManagement.tsx`

**功能特性**：
- 集成火山引擎280+优质音色库
- 支持音色分类：性别（男/女/混合/中性）、年龄（儿童/成人/老人）
- 实时试听功能（试听文本可自定义）
- 音色样本自动保存
- 批量音色测试脚本（`scripts/batch-test-voices.js`）

**数据模型**：
```typescript
interface Voice {
  name: string;              // 音色名称
  voice_id: string;          // 火山引擎音色ID
  gender: 'male' | 'female' | 'mixed' | 'neutral';
  age_type: string;          // adult/child/elderly
  language: string;          // zh_CN/en_US等
  description: string;       // 音色描述
  sample_audio_url?: string; // 样本音频URL
}
```

**API端点**：
```
GET    /api/voices          - 获取音色列表
POST   /api/voices          - 创建音色
PUT    /api/voices/:id      - 更新音色
DELETE /api/voices/:id      - 删除音色
POST   /api/voices/:id/test - 测试音色
```

### 2. 角色管理系统

**位置**：`backend/src/models/Character.ts`、`frontend/src/pages/CharacterManagement.tsx`

**功能特性**：
- 详细的角色档案管理（姓名、性别、年龄、性格）
- 为每个角色绑定专属音色
- 支持多维度搜索（名称、性别、年龄、性格）
- 按故事系列分类组织
- 角色配音实时预览

**数据模型**：
```typescript
interface Character {
  name: string;              // 角色名称
  gender: 'male' | 'female' | 'mixed' | 'neutral';
  age_type: string;          // 年龄类型
  personality: string[];     // 性格特点数组
  voice_id: ObjectId;        // 关联的音色ID
  description: string;       // 角色描述
  story_series: string;      // 所属故事系列
  category: string;          // 角色分类
}
```

**配置文件**：`config/roles.yml`
```yaml
# 角色配置示例
pig_family:
  猪爸爸:
    name: "猪爸爸"
    gender: "male"
    age_type: "adult"
    personality: ["温和", "有责任感", "音乐家"]
    tts_voice: "zh_male_dongfanghaoran_moon_bigtts"
    description: "钢琴家，三只小猪的父亲"
```

### 3. 剧本创作系统

**位置**：`backend/src/services/ScriptParserService.ts`、`frontend/src/pages/ChapterDetail.tsx`

**功能特性**：
- Markdown格式可视化编辑（Monaco Editor）
- 智能对话格式解析
- 自动识别角色和对话
- 实时预览编辑效果
- 章节管理（标题、顺序、状态）

**对话格式规范**：
```markdown
（旁白）：在一个遥远的王国里，住着三只可爱的小猪。
（猪爸爸）：孩子们，今天我们来学习音乐。
（大宝）：好的，爸爸！我最喜欢弹钢琴了。
（二宝）：我也要学！
```

**解析逻辑**：
```typescript
// 正则匹配：（角色名）：对话内容
const dialogueMatch = line.match(/^（(.+?)）[：:]\s*(.+)$/);
if (dialogueMatch) {
  const character = dialogueMatch[1].trim();  // 角色名
  const text = dialogueMatch[2].trim();        // 对话文本
  dialogues.push({ character, text, line_number });
}
```

**数据模型**：
```typescript
interface Chapter {
  story_series_id: ObjectId;        // 所属故事系列
  title: string;                    // 章节标题
  content: string;                  // Markdown内容
  order: number;                    // 章节顺序
  status: 'draft' | 'published';    // 状态
  characters_used: ObjectId[];      // 使用的角色
  audio_file_path?: string;         // 生成的音频文件路径
}
```

### 4. 语音转换系统

**位置**：`backend/src/services/TTSService.ts`、`backend/src/services/ConversionService.ts`

**核心服务**：

#### TTSService（TTS服务）
```typescript
class TTSService {
  // 火山引擎TTS API配置
  private apiToken: string;      // TTS_TOKEN
  private appId: string;         // TTS_APP_ID
  private cluster: string;       // volcano_tts
  private baseUrl: string;       // API端点

  // 文本转语音
  async textToSpeech(
    text: string,           // 待转换文本
    voiceId: string,        // 音色ID
    options: {
      speed?: number;       // 语速 (0.5-2.0)
      volume?: number;      // 音量 (0.5-2.0)
      pitch?: number;       // 音调 (0.5-2.0)
    }
  ): Promise<Buffer>
}
```

**请求数据结构**：
```json
{
  "app": {
    "appid": "your_app_id",
    "token": "your_token",
    "cluster": "volcano_tts"
  },
  "user": {
    "uid": "default_user"
  },
  "audio": {
    "voice_type": "zh_female_shaoergushi_mars_bigtts",
    "encoding": "mp3",
    "speed_ratio": 1.0,
    "volume_ratio": 1.0,
    "pitch_ratio": 1.0
  },
  "request": {
    "reqid": "uuid-v4",
    "text": "要转换的文本",
    "operation": "query"
  }
}
```

#### ConversionService（转换任务管理）
```typescript
class ConversionService {
  // 启动转换任务
  async startConversion(taskId: string) {
    // 1. 获取章节内容
    // 2. 解析对话序列
    // 3. 逐条对话生成音频
    // 4. 合并音频文件
    // 5. 保存并更新状态
  }

  // 进度跟踪（0-100）
  private async updateTaskProgress(
    taskId: string,
    progress: number,
    status?: 'pending' | 'processing' | 'completed' | 'failed'
  )
}
```

**转换流程**：
```
1. 创建转换任务（status: pending, progress: 0）
2. 解析章节内容（progress: 10-30）
3. 遍历对话序列（progress: 30-90）
   ├─ 查找角色音色配置
   ├─ 调用TTSService生成音频
   ├─ 处理失败自动跳过
   └─ 更新进度
4. 合并所有音频Buffer（progress: 90）
5. 保存MP3文件到 uploads/audio/（progress: 100）
6. 更新任务和章节记录（status: completed）
```

**错误处理机制**：
- 未配音角色自动使用默认音色
- 旁白使用成人男声音色
- TTS API调用失败记录错误并继续
- 支持任务重试机制

### 5. 任务监控系统

**位置**：`frontend/src/pages/ConversionTasks.tsx`

**功能特性**：
- 实时进度可视化（进度条）
- 任务状态显示（待处理/处理中/已完成/失败）
- 任务管理（启动、暂停、取消）
- 完整的转换历史记录
- 音频文件在线播放和下载

**数据模型**：
```typescript
interface ConversionTask {
  chapter_id: ObjectId;           // 关联章节
  status: 'pending' | 'processing' | 'completed' | 'failed';
  progress: number;               // 进度 0-100
  settings: {
    voice_speed: number;          // 语速
    voice_volume: number;         // 音量
    voice_pitch: number;          // 音调
  };
  output_file_path?: string;      // 输出音频URL
  error_message?: string;         // 错误信息
  completed_at?: Date;            // 完成时间
}
```

---

## 项目结构详解

```
ai_story_teller/
├── backend/                          # 后端API服务
│   ├── src/
│   │   ├── app.ts                    # Express应用入口
│   │   ├── config/
│   │   │   └── database.ts           # MongoDB连接配置
│   │   ├── controllers/              # 控制器层
│   │   │   ├── VoiceController.ts    # 音色管理
│   │   │   ├── CharacterController.ts # 角色管理
│   │   │   ├── StoryController.ts    # 故事管理
│   │   │   ├── ChapterController.ts  # 章节管理
│   │   │   ├── ConversionController.ts # 转换任务
│   │   │   └── TTSController.ts      # TTS服务
│   │   ├── models/                   # 数据模型
│   │   │   ├── Voice.ts              # 音色模型
│   │   │   ├── Character.ts          # 角色模型
│   │   │   ├── StorySeries.ts        # 故事系列
│   │   │   ├── Chapter.ts            # 章节模型
│   │   │   └── ConversionTask.ts     # 转换任务
│   │   ├── routes/                   # 路由定义
│   │   │   ├── voices.ts
│   │   │   ├── characters.ts
│   │   │   ├── stories.ts
│   │   │   ├── chapters.ts
│   │   │   ├── conversions.ts
│   │   │   └── tts.ts
│   │   ├── services/                 # 业务服务
│   │   │   ├── TTSService.ts         # TTS API封装
│   │   │   ├── ConversionService.ts  # 转换任务管理
│   │   │   └── ScriptParserService.ts # 剧本解析
│   │   ├── middleware/               # 中间件
│   │   │   ├── errorHandler.ts       # 错误处理
│   │   │   └── notFound.ts           # 404处理
│   │   └── validators/               # 数据验证
│   │       ├── voiceValidator.ts
│   │       ├── characterValidator.ts
│   │       ├── storyValidator.ts
│   │       ├── chapterValidator.ts
│   │       └── conversionValidator.ts
│   ├── uploads/                      # 上传文件存储
│   │   ├── audio/                    # 生成的音频文件
│   │   └── voices/                   # 音色样本文件
│   ├── package.json
│   ├── tsconfig.json
│   └── .env                          # 环境变量配置
│
├── frontend/                         # 前端React应用
│   ├── src/
│   │   ├── App.tsx                   # 应用主组件
│   │   ├── pages/                    # 页面组件
│   │   │   ├── Dashboard.tsx         # 仪表盘
│   │   │   ├── VoiceManagement.tsx   # 音色管理页
│   │   │   ├── CharacterManagement.tsx # 角色管理页
│   │   │   ├── StoryManagement.tsx   # 故事管理页
│   │   │   ├── ChapterDetail.tsx     # 章节详情页
│   │   │   └── ConversionTasks.tsx   # 任务监控页
│   │   ├── components/               # 通用组件
│   │   ├── services/                 # API服务封装
│   │   ├── types/                    # TypeScript类型定义
│   │   └── utils/                    # 工具函数
│   ├── public/
│   ├── package.json
│   └── tsconfig.json
│
├── scripts/                          # 工具脚本
│   ├── import-data.js                # 数据导入脚本
│   ├── import-voices.js              # 批量导入音色
│   ├── batch-test-voices.js          # 批量测试音色
│   ├── package.json
│   └── README-batch-test.md
│
├── src/                              # Python脚本
│   ├── main.py                       # 主程序入口
│   ├── config.py                     # 配置管理
│   ├── llm_tts_client.py             # TTS客户端
│   ├── script_parser.py              # 剧本解析器
│   ├── script_to_audio.py            # 脚本转音频
│   └── story_tts.py                  # 故事TTS处理
│
├── config/                           # 配置文件
│   └── roles.yml                     # 角色配置模板
│
├── data/                             # 数据文件
│   ├── input/                        # 故事Markdown源文件
│   │   └── story-01-音乐之神的故事/
│   │       ├── 01-第一章.md
│   │       ├── 02-第二章.md
│   │       └── ...
│   └── output/                       # 生成的音频文件
│       └── story-01-音乐之神的故事/
│           ├── 01-第一章.mp3
│           └── ...
│
├── story/                            # 故事示例
│   └── 3pigs.md                      # 三只小猪故事
│
├── docs/                             # 文档
│   ├── SDK_Integration_zh.md         # SDK集成文档
│   └── 火山引擎音色列表.md           # 音色清单
│
├── database/                         # 数据库相关
│   └── schemas.js                    # 数据模型定义
│
├── batch_convert_stories.py          # 批量转换脚本
├── requirements.txt                  # Python依赖
├── .env.example                      # 环境变量模板
├── CLAUDE.md                         # Claude Code指引
├── README.md                         # 项目说明
└── LICENSE                           # MIT许可证
```

---

## 环境配置

### 1. 必需的环境变量

**后端配置**（`backend/.env`）：
```env
# MongoDB数据库
MONGODB_URI=mongodb://localhost:27017/ai_story_teller

# 服务器配置
PORT=3001
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
BACKEND_URL=http://localhost:3001

# 火山引擎TTS配置
TTS_TOKEN=your_tts_token_here          # 火山引擎API Token
TTS_APP_ID=your_app_id_here            # 火山引擎App ID
TTS_CLUSTER=volcano_tts                # 服务集群名称
```

**前端配置**（`frontend/.env`）：
```env
REACT_APP_API_URL=http://localhost:3001
```

### 2. 依赖要求

```
Node.js >= 18.0.0
MongoDB >= 6.0
Python >= 3.8 (仅Python脚本需要)
npm或yarn
```

---

## 开发命令

### 后端开发
```bash
cd backend
npm install              # 安装依赖
npm run dev              # 启动开发服务器 (nodemon + ts-node)
npm run build            # TypeScript编译
npm run start            # 启动生产服务器
npm run test             # 运行Jest测试
npm run lint             # ESLint代码检查
npm run lint:fix         # 自动修复ESLint问题
```

### 前端开发
```bash
cd frontend
npm install              # 安装依赖
npm start                # 启动React开发服务器 (port 3000)
npm run build            # 构建生产版本
npm run test             # 运行React测试
npm run lint             # ESLint代码检查
npm run lint:fix         # 自动修复ESLint问题
```

### 数据脚本
```bash
cd scripts
npm install              # 安装依赖
npm run import           # 导入数据到MongoDB
npm run import-voices    # 导入音色数据
npm run clean            # 清理数据库
```

### Python脚本
```bash
# 批量转换故事
python batch_convert_stories.py data/input/story-01-音乐之神的故事

# 单个文件转换
python src/main.py story/3pigs.md -o output.mp3
```

---

## API端点文档

### 音色管理 `/api/voices`
| 方法 | 端点 | 描述 | 请求体 |
|------|------|------|--------|
| GET | `/api/voices` | 获取音色列表 | - |
| POST | `/api/voices` | 创建音色 | `{name, voice_id, gender, age_type, language, description}` |
| GET | `/api/voices/:id` | 获取单个音色 | - |
| PUT | `/api/voices/:id` | 更新音色 | `{name, description, ...}` |
| DELETE | `/api/voices/:id` | 删除音色 | - |
| POST | `/api/voices/:id/test` | 测试音色 | `{text}` |

### 角色管理 `/api/characters`
| 方法 | 端点 | 描述 | 请求体 |
|------|------|------|--------|
| GET | `/api/characters` | 获取角色列表 | - |
| POST | `/api/characters` | 创建角色 | `{name, gender, age_type, personality, voice_id, ...}` |
| GET | `/api/characters/:id` | 获取单个角色 | - |
| PUT | `/api/characters/:id` | 更新角色 | `{name, voice_id, ...}` |
| DELETE | `/api/characters/:id` | 删除角色 | - |

### 故事管理 `/api/stories`
| 方法 | 端点 | 描述 | 请求体 |
|------|------|------|--------|
| GET | `/api/stories` | 获取故事系列 | - |
| POST | `/api/stories` | 创建故事系列 | `{title, description, category}` |
| GET | `/api/stories/:id` | 获取单个故事 | - |
| PUT | `/api/stories/:id` | 更新故事 | `{title, description, ...}` |
| DELETE | `/api/stories/:id` | 删除故事 | - |
| GET | `/api/stories/:id/chapters` | 获取故事章节列表 | - |

### 章节管理 `/api/chapters`
| 方法 | 端点 | 描述 | 请求体 |
|------|------|------|--------|
| GET | `/api/chapters` | 获取章节列表 | - |
| POST | `/api/chapters` | 创建章节 | `{story_series_id, title, content, order}` |
| GET | `/api/chapters/:id` | 获取单个章节 | - |
| PUT | `/api/chapters/:id` | 更新章节 | `{title, content, status, ...}` |
| DELETE | `/api/chapters/:id` | 删除章节 | - |
| POST | `/api/chapters/:id/parse` | 解析章节对话 | - |

### 转换任务 `/api/conversions`
| 方法 | 端点 | 描述 | 请求体 |
|------|------|------|--------|
| GET | `/api/conversions` | 获取转换任务列表 | - |
| POST | `/api/conversions` | 创建转换任务 | `{chapter_id, settings: {voice_speed, voice_volume, voice_pitch}}` |
| GET | `/api/conversions/:id` | 获取单个任务 | - |
| POST | `/api/conversions/:id/start` | 启动转换任务 | - |
| DELETE | `/api/conversions/:id` | 取消任务 | - |

### TTS服务 `/api/tts`
| 方法 | 端点 | 描述 | 请求体 |
|------|------|------|--------|
| POST | `/api/tts/synthesize` | 单次语音合成 | `{text, voice_id, speed, volume, pitch}` |
| GET | `/api/tts/health` | TTS服务健康检查 | - |

---

## 核心业务流程

### 1. 完整工作流程

```
第一步：准备音色库
├─ 导入火山引擎音色配置
├─ 批量测试音色效果
└─ 筛选合适音色

第二步：创建角色
├─ 填写角色基本信息
├─ 为角色选择音色
├─ 试听确认效果
└─ 保存角色配置

第三步：编写剧本
├─ 创建故事系列
├─ 添加章节
├─ 使用Markdown编写对话
└─ 格式：（角色名）：对话内容

第四步：解析和匹配
├─ 解析章节内容
├─ 提取角色和对话
├─ 自动匹配角色音色
└─ 手动调整未匹配角色

第五步：语音转换
├─ 创建转换任务
├─ 设置语音参数
├─ 启动转换
├─ 监控进度
└─ 下载音频文件
```

### 2. 剧本解析流程

```typescript
// 输入：Markdown章节内容
const content = `
（旁白）：在一个遥远的王国里...
（猪爸爸）：孩子们，今天我们来学习音乐。
（大宝）：好的，爸爸！
`;

// ScriptParserService.parseChapterContent()
{
  dialogues: [
    { character: "旁白", text: "在一个遥远的王国里...", line_number: 1 },
    { character: "猪爸爸", text: "孩子们，今天我们来学习音乐。", line_number: 2 },
    { character: "大宝", text: "好的，爸爸！", line_number: 3 }
  ],
  characters_detected: ["旁白", "猪爸爸", "大宝"]
}
```

### 3. 语音合成流程

```typescript
// ConversionService.startConversion()
async startConversion(taskId: string) {
  // 1. 获取章节内容（progress: 10）
  const chapter = await Chapter.findById(task.chapter_id);

  // 2. 解析对话（progress: 20-30）
  const parseResult = await scriptParser.parseChapterContent(chapter.content);

  // 3. 遍历对话生成音频（progress: 30-90）
  for (const dialogue of parseResult.dialogues) {
    // 查找角色音色
    const character = await Character.findOne({ name: dialogue.character })
      .populate('voice_id');

    // 使用音色或默认音色
    const voice = character?.voice_id || await getDefaultVoice();

    // 调用TTS API
    const audioBuffer = await ttsService.textToSpeech(
      dialogue.text,
      voice.voice_id,
      { speed: 1.0, volume: 1.0, pitch: 1.0 }
    );

    audioFiles.push(audioBuffer);
    updateProgress(taskId, currentProgress);
  }

  // 4. 合并音频（progress: 90）
  const mergedAudio = Buffer.concat(audioFiles);

  // 5. 保存文件（progress: 100）
  await fs.writeFile(outputPath, mergedAudio);

  // 6. 更新数据库
  await ConversionTask.findByIdAndUpdate(taskId, {
    status: 'completed',
    progress: 100,
    output_file_path: audioUrl
  });
}
```

---

## 关键技术实现

### 1. 火山引擎TTS API集成

**API端点**：`https://openspeech.bytedance.com/api/v1/tts`

**认证方式**：Bearer Token

**请求头**：
```
Content-Type: application/json
Authorization: Bearer;{TTS_TOKEN}
```

**响应格式**：
```json
{
  "code": 3000,              // 3000表示成功
  "message": "Success",
  "data": "base64_encoded_mp3_audio"
}
```

**错误码**：
- `3000`：成功
- `4000`：请求参数错误
- `4001`：认证失败
- `5000`：服务器内部错误

### 2. 音频文件管理

**存储路径**：`backend/uploads/audio/`

**文件命名**：`{故事标题}-{章节标题}-{时间戳}.mp3`

**访问方式**：
```javascript
// Express静态文件服务
app.use('/audio', express.static(path.join(__dirname, 'uploads/audio')));

// URL格式
const audioUrl = `http://localhost:3001/audio/${fileName}`;
```

**文件清理**：
```typescript
// 定期清理30天前的音频文件
async cleanupOldAudioFiles(daysOld: number = 30) {
  const cutoffDate = new Date();
  cutoffDate.setDate(cutoffDate.getDate() - daysOld);

  for (const file of files) {
    const stats = await fs.stat(filePath);
    if (stats.mtime < cutoffDate) {
      await fs.unlink(filePath);
    }
  }
}
```

### 3. 数据库索引优化

```javascript
// MongoDB索引设计
db.characters.createIndex({ "name": 1, "story_series": 1 });
db.chapters.createIndex({ "story_series_id": 1, "order": 1 }, { unique: true });
db.conversions.createIndex({ "status": 1, "created_at": -1 });
db.voices.createIndex({ "voice_id": 1 }, { unique: true });
```

### 4. 前端状态管理

```typescript
// React Query数据缓存
const { data: voices, isLoading } = useQuery('voices', fetchVoices, {
  staleTime: 5 * 60 * 1000,  // 5分钟缓存
  cacheTime: 10 * 60 * 1000  // 10分钟过期
});

// 实时进度轮询
useEffect(() => {
  const interval = setInterval(async () => {
    const task = await fetchTask(taskId);
    setProgress(task.progress);

    if (task.status === 'completed' || task.status === 'failed') {
      clearInterval(interval);
    }
  }, 2000);  // 每2秒查询一次

  return () => clearInterval(interval);
}, [taskId]);
```

---

## 特色功能

### 1. 智能角色匹配

**问题**：剧本中的角色名称可能与角色库中的名称不完全匹配

**解决方案**：
```typescript
// 精确匹配
const exactMatch = await Character.findOne({ name: dialogue.character });

// 模糊匹配（未来可增强）
const fuzzyMatch = await Character.find({
  name: { $regex: dialogue.character, $options: 'i' }
});

// 默认回退
if (!matched) {
  if (dialogue.character === '旁白') {
    voice = await getDefaultNarratorVoice();  // 成人男声
  } else {
    voice = await getDefaultCharacterVoice(); // 默认角色音色
  }
}
```

### 2. 批量音色测试

**位置**：`scripts/batch-test-voices.js`

**功能**：
- 一键测试所有音色
- 使用标准测试文本
- 自动保存样本音频
- 生成测试报告

**使用示例**：
```bash
cd scripts
node batch-test-voices.js --text "你好，我是测试音色" --limit 10
```

### 3. 容错机制

**场景1：角色未配音**
```typescript
// 自动使用默认音色，不中断转换流程
if (!character || !character.voice_id) {
  console.log(`角色 ${dialogue.character} 未配音，使用默认音色`);
  voice = await getDefaultCharacterVoice();
}
```

**场景2：TTS API调用失败**
```typescript
try {
  const audioBuffer = await ttsService.textToSpeech(text, voiceId);
  audioFiles.push(audioBuffer);
} catch (error) {
  console.error(`生成音频失败: ${error.message}`);
  // 记录错误但继续处理下一个对话
  continue;
}
```

**场景3：音频生成为空**
```typescript
if (audioFiles.length === 0) {
  throw new Error('没有生成任何音频文件');
}
```

### 4. 参数优化建议

**语速（speed_ratio）**：
- `0.8`：慢速（适合儿童、学习场景）
- `1.0`：正常语速（默认）
- `1.2`：快速（适合成人、快节奏故事）

**音量（volume_ratio）**：
- `0.8`：轻声（适合旁白、内心独白）
- `1.0`：正常音量（默认）
- `1.2`：响亮（适合强调、激动情绪）

**音调（pitch_ratio）**：
- `0.9`：低沉（适合老人、反派角色）
- `1.0`：原始音调（默认）
- `1.1`：明亮（适合儿童、活泼角色）

---

## 开发最佳实践

### 1. 剧本编写规范

**格式要求**：
```markdown
# 严格使用中文全角括号和冒号
（角色名）：对话内容

# 错误示例
(角色名):对话内容      ❌ 半角括号
（角色名）:对话内容    ❌ 半角冒号
角色名：对话内容       ❌ 无括号
```

**角色命名**：
- 使用简洁、一致的角色名称
- 避免使用特殊字符
- 群体角色命名：`小猪们`、`观众`
- 特殊角色：`旁白`、`魔法塔`、`音乐之神`

**内容分段**：
```markdown
（旁白）：第一段内容。

（角色A）：对话内容。
（角色B）：回应内容。

（旁白）：第二段内容。
```

### 2. 音色选择建议

**按年龄选择**：
- 儿童角色：`age_type: child`
- 成人角色：`age_type: adult`
- 老人角色：`age_type: elderly`

**按性别选择**：
- 男性：`gender: male`
- 女性：`gender: female`
- 混合/群体：`gender: mixed`
- 中性/旁白：`gender: neutral`

**按性格选择**：
- 温和：使用柔和音色
- 活泼：使用明亮音色
- 威严：使用低沉音色
- 神秘：使用特殊效果音色

### 3. 性能优化

**数据库查询优化**：
```typescript
// 使用populate减少查询次数
const chapter = await Chapter.findById(id)
  .populate('story_series_id', 'title')
  .populate('characters_used');

// 批量查询角色音色
const characters = await Character.find({ name: { $in: characterNames } })
  .populate('voice_id');
```

**音频文件缓存**：
```typescript
// 检查是否已存在音频文件
if (chapter.audio_file_path && fs.existsSync(audioPath)) {
  return chapter.audio_file_path;  // 直接返回现有文件
}
```

**API调用限流**：
```typescript
// 控制并发请求数量
const maxConcurrent = 3;
const chunks = _.chunk(dialogues, maxConcurrent);

for (const chunk of chunks) {
  await Promise.all(chunk.map(d => generateAudio(d)));
}
```

### 4. 错误处理

**统一错误中间件**：
```typescript
// backend/src/middleware/errorHandler.ts
export const errorHandler = (err, req, res, next) => {
  console.error(err.stack);

  res.status(err.status || 500).json({
    success: false,
    message: err.message || '服务器错误',
    error: process.env.NODE_ENV === 'development' ? err : {}
  });
};
```

**业务异常处理**：
```typescript
// 自定义错误类
class TTSServiceError extends Error {
  constructor(message: string, public code: number) {
    super(message);
    this.name = 'TTSServiceError';
  }
}

// 使用
if (result.code !== 3000) {
  throw new TTSServiceError(`TTS API错误: ${result.message}`, result.code);
}
```

---

## 常见问题与解决方案

### 1. MongoDB连接失败

**症状**：
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```

**解决方案**：
```bash
# 检查MongoDB服务状态
# macOS
brew services list | grep mongodb
brew services start mongodb-community

# Linux (Ubuntu/Debian)
sudo systemctl status mongod
sudo systemctl start mongod

# Windows
# 启动MongoDB服务
net start MongoDB
```

### 2. TTS API调用失败

**症状**：
```
TTS API错误: 4001 - Authentication failed
```

**解决方案**：
```bash
# 检查环境变量配置
echo $TTS_TOKEN
echo $TTS_APP_ID

# 验证Token有效性
# 登录火山引擎控制台检查Token是否过期
# 检查API权限和配额

# 更新.env文件
TTS_TOKEN=your_new_token_here
TTS_APP_ID=your_app_id_here
```

### 3. 音频文件无法播放

**症状**：
- 浏览器显示"无法播放此音频"
- 音频文件下载后无法打开

**解决方案**：
```typescript
// 检查音频编码格式
audio: {
  encoding: 'mp3',  // 确保使用mp3格式
  ...
}

// 检查CORS配置
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true
}));

// 检查文件路径权限
chmod 644 backend/uploads/audio/*.mp3
```

### 4. 角色匹配失败

**症状**：
- 剧本解析后部分角色未匹配到音色

**解决方案**：
```typescript
// 1. 检查角色名称格式
（猪爸爸）：对话内容  ✅
(猪爸爸):对话内容     ❌

// 2. 确保角色库中存在该角色
db.characters.find({ name: "猪爸爸" });

// 3. 使用默认音色兜底
if (!character) {
  voice = await Voice.findOne({
    voice_id: 'zh_female_shaoergushi_mars_bigtts'
  });
}
```

### 5. 前端代理404错误

**症状**：
```
GET http://localhost:3000/api/voices 404 (Not Found)
```

**解决方案**：
```json
// frontend/package.json
{
  "proxy": "http://localhost:3001"
}

// 重启前端开发服务器
npm start
```

---

## 未来规划

### v1.1（计划中）
- [ ] 自定义音效和背景音乐
- [ ] 音频编辑功能（剪辑、拼接）
- [ ] 批量导出功能
- [ ] 角色语音风格调节

### v1.2（计划中）
- [ ] 多语言界面支持（英文、日文）
- [ ] 角色情绪标注（开心、悲伤、愤怒）
- [ ] 智能语音参数推荐
- [ ] WebSocket实时进度推送

### v2.0（规划中）
- [ ] 移动端适配（React Native）
- [ ] 云端存储集成（阿里云OSS、AWS S3）
- [ ] 第三方平台发布（喜马拉雅、荔枝FM）
- [ ] 多人协作编辑
- [ ] AI辅助剧本创作

---

## 项目贡献

### 代码规范

**TypeScript风格**：
- 使用严格模式（`strict: true`）
- 优先使用接口（interface）而非类型别名（type）
- 异步函数统一使用async/await
- 避免使用`any`类型

**命名规范**：
```typescript
// 文件名：PascalCase (组件、类) 或 camelCase (工具函数)
VoiceController.ts
scriptParser.ts

// 接口：I前缀
interface IVoice { ... }

// 类：PascalCase
class TTSService { ... }

// 变量/函数：camelCase
const voiceId = 'xxx';
async function generateAudio() { ... }

// 常量：UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3;
```

**提交规范**：
```
feat: 新功能
fix: 修复bug
docs: 文档更新
style: 代码格式调整
refactor: 重构
test: 测试相关
chore: 其他杂项

示例：
feat: 添加批量音色测试功能
fix: 修复角色匹配失败的问题
docs: 更新API文档
```

---

## 许可证

本项目采用 [MIT 许可证](LICENSE)。

---

## 联系方式

- GitHub Issues: [项目Issues](https://github.com/your-username/ai_story_teller/issues)
- GitHub Discussions: [项目讨论](https://github.com/your-username/ai_story_teller/discussions)
- 邮箱：your-email@example.com

---

**最后更新日期**：2025-10-22
**文档版本**：v1.0
**作者**：Claude Code Analysis

---

*本文档由Claude Code自动分析生成，详细记录了AI故事讲述器项目的架构设计、功能模块、开发指南等核心信息，供开发者参考和使用。*
