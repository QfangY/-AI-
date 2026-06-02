# AI答题助手

## 项目概述
通用AI答题助手，支持超星学习通、智慧树、雨课堂、中国大学MOOC、学堂在线等主流在线教育平台。自动识别题目并调用AI生成答案。

## 项目信息
- 许可证：MIT
- 当前版本：v2.2.0

## 功能特性

### 核心功能
- **通用答题检测**：自动检测任何网页上的答题区域，不限平台
- **智能平台识别**：内置主流平台适配规则，自动匹配最佳识别策略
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

### 支持的平台
| 平台 | 域名 | 支持功能 |
|------|------|----------|
| 超星学习通 | chaoxing.com | 作业、考试、章节测验 |
| 智慧树 | zhihuishu.com | 作业、考试 |
| 雨课堂 | yuketang.com, ykt.io | 作业、考试 |
| 中国大学MOOC | icourse163.org | 测验、考试 |
| 学堂在线 | xuetangx.com | 测验、考试 |
| 通用网页 | *://*/* | 自动检测答题区域 |

**智能检测**：脚本会自动检测页面上的答题区域，只要页面包含题目容器（如带有 question、problem、quiz、exam 等class的元素），浮球就会自动显示。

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

## 故障排除

### 脚本在脚本猫中不显示或不运行
1. **检查页面URL**：确保当前页面URL与脚本的 `@match` 规则匹配
2. **刷新页面**：安装脚本后需要刷新页面才能生效
3. **使用新版学习通**：建议使用新版学习通网站，旧版可能存在兼容性问题
4. **检查脚本猫版本**：建议使用 ScriptCat v1.1.0 或更高版本
5. **启用开发者模式**：Chrome 120+ 需要在扩展管理中启用"开发者模式"

### AI请求失败
1. **检查API Key**：确保已正确配置API Key
2. **检查网络连接**：确保能够访问AI服务商的API地址
3. **查看日志**：在脚本面板的"日志"页签查看详细错误信息

### 答案回填失败
1. **手动粘贴**：如果自动回填失败，答案会复制到剪贴板，使用 Ctrl+V 手动粘贴
2. **检查页面加载**：确保题目页面完全加载后再使用脚本

## 更新记录

### v2.2.0 (2026-06-02)
- **通用答题检测**：支持所有网页，自动检测答题区域
- **智能平台识别**：内置超星学习通、智慧树、雨课堂、中国大学MOOC、学堂在线等主流平台适配规则
- **通用题目识别**：支持多种HTML结构的题目容器，自动识别单选、多选、判断、填空、简答题型
- **智能浮球显示**：只在检测到答题区域时才显示浮球，不影响普通网页浏览
- **增强选项检测**：支持radio、checkbox、contenteditable等多种输入方式

### v2.1.2 (2026-06-02)
- **脚本猫兼容性修复**：将 `@connect *` 通配符替换为具体域名列表，解决脚本猫(ScriptCat)无法使用的问题
- 新增 `@connect api.xiaomimimo.com` 支持小米MiMo接口
- 新增 `@connect localhost` 和 `@connect 127.0.0.1` 支持Ollama本地部署
- 已声明的域名：api.deepseek.com、api.openai.com、api.xiaomimimo.com、dashscope.aliyuncs.com、open.bigmodel.cn、api-inference.modelscope.cn、localhost、127.0.0.1

### v2.1.1
- 初始版本
