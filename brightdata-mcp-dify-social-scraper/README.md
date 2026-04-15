# brightdata-mcp-dify-social-scraper

用一个 Dify Workflow 同时采集 TikTok & LinkedIn 社媒数据，由 Bright Data 云端 MCP Server 驱动，无需本地部署任何爬虫服务。

---

## 文件说明

```
brightdata-mcp-dify-social-scraper/
├── README.md                          # 本文件
├── dify_templates/
│   └── workflow_social_scraper.yml    # Dify 工作流导入模板

```

---

## 快速开始

### 前置条件

1. **Bright Data 账号**（新用户免费 $10 额度）→ [立即注册](https://brightdata.com/?promo=YOUR_AFFILIATE_LINK)
2. **Dify 账号** → 云端版 [dify.ai](https://dify.ai) 或本地 Docker 部署均可
3. 一个已在 Dify 后台配置好的 LLM（OpenAI / Claude / 其他）

---

### Step 1：获取 Bright Data MCP Server 信息

登录 [Bright Data 控制台](https://brightdata.com/products/mcp?promo=YOUR_AFFILIATE_LINK)，进入 **MCP** 页面：

1. 在数据源列表中勾选 **Social Media（社交媒体）**
2. 点击**下一步**
3. 页面会直接显示你的专属 SSE 链接，复制即可

---

### Step 2：在 Dify 中添加 Bright Data MCP 工具

进入 Dify 顶部菜单 **工具 → 添加工具 → MCP（远程服务器）**，填写：

| 字段 | 填写内容 |
|------|---------|
| 服务端点 URL | 粘贴上一步复制的 MCP Server URL |
| 名称和图标 | 自定义，如 `Bright Data MCP` |
| 服务器标识符 | `brightdata-mcp`（须与模板一致） |

填写完成后点击**添加并授权**，校验通过后工具列表自动加载。

---

### Step 3：导入工作流模板

1. 下载本仓库中的 `dify_templates/workflow_social_scraper.yml`
2. 在 Dify 中点击**导入 DSL 文件**，上传该文件
3. 导入后如遇节点置灰，参考下方「常见问题」处理

---

### Step 4：运行工作流

在工作流输入框中填写：

| 输入项 | 示例 |
|--------|------|
| TikTok 账号主页 URL | `https://www.tiktok.com/@tiktok` |
| LinkedIn 公司主页 URL | `https://www.linkedin.com/company/microsoft/` |

点击**运行**，等待约 10-30 秒，即可获得结构化 JSON 输出。

---

## 常见问题

### 导入后节点置灰

模板中 MCP 服务的服务器标识符为 `brightdata-mcp`，若与你在 Dify 中配置的标识符不一致会导致节点无法识别。

**解决方式 A（推荐）**：在 Dify「工具」设置中，将已添加的 Bright Data MCP 工具的服务器标识符修改为 `brightdata-mcp`，保存后刷新页面重新导入。

**解决方式 B**：点击置灰节点右上角三个点 → 更改节点 → 工具，分别为 TikTok 节点选择 `web_data_tiktok_profiles`、LinkedIn 节点选择 `web_data_linkedin_company_profile`，然后重新绑定 `url` 参数。

### LLM 节点报错

模板默认模型为 GPT-4o，导入到你的账号后需要手动切换：

1. 进入 LLM 解析节点，将模型改为你已配置的模型
2. 检查 User Prompt 中的两个 Jinja2 输入变量（`tiktok_data`、`linkedin_data`）是否指向上游节点的 `json` 输出，若显示为空则重新选择一次

### LinkedIn 数据为空

`web_data_linkedin_company_profile` 的响应数据在 `json` 字段，而非 `text` 字段。请确认 LLM 节点的 `linkedin_data` 输入变量绑定的是上游节点的 `json` 输出。

---

## 架构

```
用户输入（TikTok URL / LinkedIn URL）
              ↓
       Dify Workflow 编排层
              ↓
  Bright Data 云端 MCP Server
         ↙           ↘
    TikTok         LinkedIn
    采集节点        采集节点
         ↘           ↙
       LLM 解析节点
              ↓
        结构化 JSON 输出
              ↓
  数据库存储 / Slack 推送 / 进一步分析
```

---

## 相关链接

- [Bright Data 官网](https://brightdata.com/?promo=YOUR_AFFILIATE_LINK)
- [Bright Data MCP 产品页](https://brightdata.com/products/mcp?promo=YOUR_AFFILIATE_LINK)
- [Bright Data MCP GitHub](https://github.com/brightdata/brightdata-mcp)
- [Dify 官网](https://dify.ai)
