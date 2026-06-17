# 本地沉浸式翻译 - 项目说明

## 基于 Immersive Translate v1.30.2

本项目是 Immersive Translate 浏览器扩展的本地化改造版本。

**官方仓库**: https://github.com/immersive-translate/immersive-translate
> 注意：沉浸式翻译并非开源软件，该仓库仅包含编译后的 dist 版本和 Issue 跟踪。

### 主要变更

1. **品牌重命名** — 改为"本地沉浸式翻译"，所有语言均同步更新
2. **独立运行** — 移除了官方 extension key 和 update_url，不与官方版冲突
3. **自定义 API** — 默认翻译服务改为 `openai-custom`，支持在设置页面配置任意 OpenAI 兼容 API
4. **云服务剥离** — 禁用了广告、遥测、升级提示、性能报告等所有云依赖功能
5. **无限额度** — 移除了默认翻译限制，不依赖任何第三方翻译服务

### 配置翻译 API

在扩展设置页面的"翻译服务"中选择 **OpenAI 1**，填写：
- **API URL**: 你的 API 端点地址（如 `http://localhost:11434/v1`）
- **API Key**: 你的 API Key
- **模型**: 选择你要使用的模型

### 本地适配器

`../adapter/` 目录中包含一个本地 API 适配器，可以：
- 接收扩展的 OpenAI 格式请求
- 转发到你配置的任意 API
- 处理 CORS 和流式响应

```bash
cd ../adapter
# 编辑 config.js 配置你的 API
node server.js
```
