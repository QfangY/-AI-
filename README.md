# AI答题

## 项目概述
学习通智能答题助手，支持脚本猫(ScriptCat)和油猴(Tampermonkey)运行。自动识别题目并调用AI生成答案。

## 项目信息
- 许可证：MIT
- 当前版本：v2.1.0

## 功能特性

### 核心功能
- **自动识别题目**：自动检测页面上的题目容器，识别题干、选项和题型
- **AI自动答题**：调用AI接口生成答案并自动回填到页面
- **多AI接口支持**：内置10种AI服务商预设，支持自定义接口
- **控制小窗口**：可拖拽浮球 + 可配置面板，4个功能页签
- **题目进度网格**：一排5个格子，绿色=已答，灰色=未答，点击从该题开始答题
- **已答跳过**：自动跳过已作答的题目

### 支持的AI服务商
| 服务商 | 地址 | 默认模型 | 备注 |
|--------|------|----------|------|
| DeepSeek | api.deepseek.com | deepseek-v4-flash | V4-Flash快速模型，国内首选 |
| DeepSeek(Pro) | api.deepseek.com | deepseek-v4-pro | V4-Pro旗舰模型 |
| MiMo | api.xiaomimimo.com | mimo-v2.5-pro | 小米MiMo，按量付费 |
| MiMo-Flash | api.xiaomimimo.com | mimo-v2-flash | 小米MiMo-Flash，极速推理 |
| 通义千问 | dashscope.aliyuncs.com | qwen-plus | 阿里云百炼，千问Plus |
| 千问Turbo | dashscope.aliyuncs.com | qwen-turbo | 千问Turbo，速度快价格低 |
| 智谱AI | open.bigmodel.cn | glm-4-flash | GLM-4-Flash，免费模型 |
| 智谱GLM-5 | open.bigmodel.cn | glm-5-turbo | GLM-5-Turbo，旗舰模型 |
| OpenAI | api.openai.com | gpt-4o-mini | GPT-4o-mini，需要海外Key |
| Ollama(本地) | localhost:11434 | deepseek-r1:8b | 本地部署无需Key |
| 自定义 | 用户填写 | 用户填写 | 任意OpenAI兼容接口 |

### 小米MiMo可用模型
| 模型 | 说明 | 适用场景 |
|------|------|----------|
| `mimo-v2.5-pro` | 旗舰版 | 复杂推理、代码生成 |
| `mimo-v2-flash` | 快速版 | 快速响应，免费使用 |

### 支持的题型
- 单选题、多选题
- 判断题
- 填空题（通过UEditor回填）
- 简答题/论述题

### 适用页面
- `https://mooc1.chaoxing.com/mooc-ans/mooc2/work/view*` （作业查看页）
- `https://mooc1.chaoxing.com/mooc-ans/mooc2/work/dowork*` （作业答题页）
- `https://mooc1.chaoxing.com/mooc-ans/mooc2/exam/*` （考试页）
- `https://mooc1.chaoxing.com/mooc-ans/mooc-ans-work/*` （其他答题页）

## 安装使用

### 环境要求
- 浏览器扩展：[脚本猫(ScriptCat)](https://docs.scriptcat.org/) 或 [Tampermonkey](https://www.tampermonkey.net/)
- 浏览器：Chrome / Edge / Firefox 等现代浏览器

### 安装步骤
1. 安装脚本猫或Tampermonkey扩展
2. 将 `学习通AI答题助手.user.js` 拖入脚本管理器安装
3. 打开学习通答题页面，左下角出现「AI 答题」浮球即安装成功

### 首次配置
1. 点击浮球打开面板
2. 切换到「AI配置」页面
3. 选择AI服务商（推荐DeepSeek）
4. 填入API Key
5. 点击「保存AI配置」

### 使用方式
- **自动答题**：点击「开始自动答题」，脚本循环检测题目并AI作答
- **单次答题**：点击「单次答题(手动)」，执行一次检测和答题
- **导出题目**：将题目信息复制到剪贴板（可粘贴给AI对话）
- **剪贴板回填**：将AI返回的JSON结果从剪贴板回填到页面
- **手动搜题**：在输入框中输入题目，点击「获取答案」，支持复制答案

## 面板说明

### 答题页
- 开始/停止自动答题
- **题目进度网格**：一排5个格子，绿色=已答，灰色=未答，点击格子从该题开始答题
- 导出题目到剪贴板
- 从剪贴板回填答案
- **手动搜题**：输入题目获取AI答案，支持一键复制

### AI配置页
- 8种AI服务商预设按钮（含小米MiMo按量/订阅）
- 自定义API地址、模型名称、API Key
- 温度参数配置

### 日志页
- 显示AI请求状态和响应时间
- 显示每道题的答案内容
- 显示解析内容
- 显示错误信息和限流检测

### 设置页
- 浮球大小/浮动速度
- 面板宽度/透明度
- 答题间隔/自动翻页
- 记住位置/减少动效
- 恢复默认参数

## 技术实现

### AI接口调用
使用 `GM_xmlhttpRequest` 实现跨域API请求，支持OpenAI兼容格式：
```
POST {apiUrl}
Authorization: Bearer {apiKey}
Content-Type: application/json

{
  "model": "{model}",
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "题目内容..."}
  ],
  "temperature": 0.1,
  "max_tokens": 2048
}
```

### 题目识别
- 选择器：`.questionLi` 容器
- 题干：`h3` 标签
- 选项：`.answerBg`、`.answer_item`、`.options li`
- 题型：`typename` 属性

### 答案回填
- 选择题：调用 `addChoice()` / `addMultipleChoice()` 或直接 `click()`
- 填空题：通过 `UE.getEditor().setContent()` 回填
- 判断题：根据选项文字匹配点击
- 简答题：自动检测编辑器类型并回填，失败时自动复制到剪贴板

### 粘贴限制解除
脚本会自动解除学习通平台的复制粘贴限制：
- **UEditor限制**：解除 `beforepaste` 事件拦截
- **全局事件限制**：拦截 `paste`、`copy`、`cut`、`keydown` 事件
- **强制输入**：使用原生setter绕过限制
- **备用方案**：如果自动回填失败，答案会复制到剪贴板，用户可手动粘贴

## 文件说明
- `AI答题.user.js` - 主脚本文件（安装此文件）
- `README.md` - 项目说明文档

## 免责声明
- 本脚本仅供学习交流使用
- 请遵守学校和平台的使用规范
- 使用本脚本产生的任何后果由使用者自行承担

## 更新记录
