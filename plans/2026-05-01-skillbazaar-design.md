# SkillBazaar - AI Agent/Skill/Cron 市场 设计文档

## 一、项目概述

构建一个 AI Agent、Skill（技能包）、Cron（定时任务）的在线交易市场。用户可浏览、购买、发布这些数字资产。参考 Agensi、Gate Skills Hub、BitMart Skills、AgentSkillsHub 等平台，使用真实平台数据作为种子数据。

### 核心要求
- 能买能卖，支持完整买卖行为
- 可交互操作，非纯展示
- 合法合规（虚拟币结算，无真实资金）
- 无需注册，Cookie 匿名身份
- 2 分钟体验完主流程

---

## 二、技术架构

```
FastAPI 后端 (端口 8000)
├── /api/products       - 商品 CRUD（列表/详情/搜索/发布）
├── /api/users          - 匿名用户管理（Cookie 身份）
├── /api/transactions   - 交易记录（购买/出售）
├── /api/chat           - AI 导购助手（规则引擎匹配）
└── SQLite 数据库 + 种子数据

React 前端 (端口 3000)
├── 商品列表页（卡片网格 + 分类筛选）
├── 商品详情页（描述/预览/购买）
├── 发布商品页
├── 我的库（已购买商品）
├── 悬浮 AI 导购助手（右下角）
└── 侧边聊天面板
```

---

## 三、数据模型

### 3.1 商品（Product）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER | 主键 |
| name | TEXT | 商品名称 |
| description | TEXT | 详细描述 |
| category | TEXT | 分类：Agent / Skill / Cron / Workflow |
| sub_category | TEXT | 子分类：交易/分析/自动化/安全/开发等 |
| price | REAL | 价格（虚拟币） |
| original_price | REAL | 原价 |
| seller_name | TEXT | 卖家名称 |
| seller_avatar | TEXT | 卖家头像 |
| rating | REAL | 评分 (1.0-5.0) |
| downloads | INTEGER | 下载量 |
| sales | INTEGER | 销售量 |
| tags | TEXT | 标签（JSON 数组） |
| source_platform | TEXT | 来源平台（Gate/BitMart/AgentSkillsHub/社区等） |
| github_url | TEXT | GitHub 仓库地址 |
| icon | TEXT | 商品图标 |
| content_preview | TEXT | SKILL.md / 配置预览内容 |
| status | TEXT | 状态：active/inactive |
| created_at | DATETIME | 创建时间 |

### 3.2 用户（User）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT | Cookie 生成的 UUID |
| nickname | TEXT | 昵称（随机分配） |
| avatar | TEXT | 头像 |
| coins | REAL | 虚拟币余额（新用户赠送 10000） |
| created_at | DATETIME | 创建时间 |

### 3.3 交易（Transaction）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER | 主键 |
| buyer_id | TEXT | 买家 ID |
| seller_id | TEXT | 卖家 ID（系统或用户） |
| product_id | INTEGER | 商品 ID |
| amount | REAL | 交易金额 |
| type | TEXT | buy/sell |
| status | TEXT | completed/refunded |
| created_at | DATETIME | 交易时间 |

---

## 四、页面设计

### 4.1 首页 / 商品列表

```
┌──────────────────────────────────────────────────┐
│  🏪 SkillBazaar    [🔍 搜索...]  💰10000  [发布] │
├──────────┬───────────────────────────────────────┤
│ 分类     │  [全部] [Agent] [Skill] [Cron] [工作流]│
│          │  排序: 热门 | 最新 | 价格↑ | 评分↓     │
│ ● Agent  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐     │
│ ● Skill  │  │ 🤖  │ │ 📊  │ │ ⚡  │ │ 🔗  │     │
│ ● Cron   │  │交易  │ │分析  │ │自动  │ │开发  │     │
│ ● Workflow│  │¥99  │ │¥49  │ │¥29  │ │¥79  │     │
│          │  └─────┘ └─────┘ └─────┘ └─────┘     │
│ 子分类   │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐     │
│ ○ 交易   │  │ ... │ │ ... │ │ ... │ │ ... │     │
│ ○ 分析   │  └─────┘ └─────┘ └─────┘ └─────┘     │
│ ○ 自动化 │                                       │
│ ○ 安全   │                                       │
│          │                                       │
│ 价格范围 │                            [🤖 悬浮AI] │
│ [10]-[500]│                                       │
└──────────┴───────────────────────────────────────┘
```

### 4.2 悬浮 AI 导购助手

**默认状态**：右下角圆形图标，带呼吸灯动画
**悬停状态**：放大 + "需要帮助？" tooltip
**点击展开**：从右侧滑出 380px 宽聊天面板

聊天面板结构：
```
┌──────────────────────────┐
│ 🤖 小Bazaar助手   [购买咨询] [×] │
├──────────────────────────┤
│ 已加载全部历史记录           │
│                            │
│ 🤖 您好！我是您的AI导购助手  │
│    想找哪类商品？            │
│    • Agent（智能体）         │
│    • Skill（技能包）         │
│    • Cron（定时任务）        │
│                            │
│ 👤 我想买个交易类的Skill     │
│                            │
│ 🤖 ✅ 已为您锁定筛选条件：    │
│    🏷️ 目标：Skill-交易      │
│    💰 预算：10-500 币        │
│    正在为您搜寻好物...        │
│                            │
│ 🎉 为您找到 6 件好物：       │
│    | 名称 | 价格 | 来源 |    │
│    | Gate现货 | ¥99 | Gate | │
│    | ...  | ...  | ...  |    │
├──────────────────────────┤
│ [请描述您的需求...]  [发送]   │
└──────────────────────────┘
```

### 4.3 商品详情页

- 商品名称 + 图标 + 来源平台徽章
- 价格（虚拟币）+ 原价（划线）
- 评分 + 下载量 + 销量
- 标签
- 详细描述
- SKILL.md / 配置预览（代码块）
- 购买按钮 → 确认弹窗 → 扣币 → 加入"我的库"
- GitHub 链接（如有）

### 4.4 发布商品页

- 商品名称、描述
- 分类选择
- 定价
- 标签
- 内容（SKILL.md 或配置内容）
- 发布 → 审核通过 → 上架

---

## 五、AI 导购助手设计

### 5.1 槽位模型

| 槽位 | 说明 | 提取规则 |
|------|------|---------|
| category | 品类 | 在预设列表中 → category，否则 → keyword |
| keyword | 关键词 | 不在品类列表中的具体名词 |
| minPrice | 最低价 | 数字提取，默认 0 |
| maxPrice | 最高价 | 数字提取，默认 999999 |

预设品类列表：`["Agent", "Skill", "Cron", "Workflow", "交易", "分析", "自动化", "安全", "开发", "DeFi", "新闻", "钱包"]`

### 5.2 触发规则

满足以下任一条件即触发搜索：
- 有 category 或 keyword
- 有价格范围
- 用户说"推荐"类词语

### 5.3 实现方式

使用规则引擎（非真实 LLM），前端匹配关键词 → 调用后端搜索 API → 返回匹配商品 → 渲染为 Markdown 表格。

---

## 六、种子数据来源

| 来源平台 | 商品数量 | 类型 |
|---------|---------|------|
| Gate Skills | 44+ | Skill（交易、分析、DeFi、新闻等） |
| BitMart Skills | 2 | Skill（现货、期货交易） |
| AgentSkillsHub | 20 | Skill（开发工具、安全扫描等） |
| 模拟 Agent | 10 | Agent（交易机器人、分析助手等） |
| 模拟 Cron | 8 | Cron（行情监控、定时报告等） |
| 模拟 Workflow | 5 | Workflow（交易策略、数据分析流等） |

总计约 **90+** 商品。

---

## 七、项目结构

```
skillbazaar/
├── backend/
│   ├── main.py              # FastAPI 入口
│   ├── database.py          # SQLite 初始化 + 种子数据
│   ├── models.py            # 数据模型
│   ├── routers/
│   │   ├── products.py      # 商品路由
│   │   ├── users.py         # 用户路由
│   │   ├── transactions.py  # 交易路由
│   │   └── chat.py          # 导购助手路由
│   ├── services/
│   │   ├── product_service.py
│   │   ├── user_service.py
│   │   ├── transaction_service.py
│   │   └── chat_service.py  # 规则引擎匹配
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── ProductCard.jsx
│   │   │   ├── CategorySidebar.jsx
│   │   │   ├── SearchBar.jsx
│   │   │   ├── WalletBalance.jsx
│   │   │   ├── FloatingAssistant.jsx
│   │   │   ├── ChatPanel.jsx
│   │   │   └── PurchaseModal.jsx
│   │   ├── pages/
│   │   │   ├── HomePage.jsx
│   │   │   ├── ProductDetailPage.jsx
│   │   │   ├── PublishPage.jsx
│   │   │   └── MyLibraryPage.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   └── styles/
│   │       └── index.css
│   └── package.json
└── README.md
```

---

## 八、2 分钟体验流程

1. **进入首页** → 自动获得匿名身份 + 10000 虚拟币（0 秒）
2. **浏览商品** → 分类筛选 / 搜索（15 秒）
3. **点击商品** → 查看详情 / SKILL.md 预览（30 秒）
4. **购买商品** → 确认 → 扣币 → 加入"我的库"（45 秒）
5. **使用 AI 导购** → 点击悬浮助手 → 对话推荐（60 秒）
6. **发布商品** → 填写信息 → 上架（90 秒）
7. **查看我的库** → 已购买的商品（120 秒）
