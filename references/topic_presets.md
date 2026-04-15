# 主题预设库

生成报告时，根据用户提供的主题匹配以下预设。未匹配则按「自定义主题」规则生成。

---

## 1. 全球军事情报

| 配置项 | 值 |
|--------|-----|
| 主题名 | 全球军事情报 |
| 英文标识 | `global_military_intel` |
| 收集周期 | 每日 |
| RRULE | `FREQ=DAILY;BYHOUR=8;BYMINUTE=0` |
| 风格 | 深色科技风（dark_template.html） |
| 标题图标 | 🌍 |
| 副标题 | Global Military Intelligence Report |
| 详细条目标题 | 详细情报条目 |
| 标签列名 | 地区 |
| 严重程度列名 | 严重程度 |
| 页脚备注 | 本报告基于公开来源情报（OSINT）整理生成 \| 仅供参考 |

### 分类标签系统

```
.tag-middle-east { background: rgba(233, 69, 96, 0.2); color: #ff6b6b; border: 1px solid rgba(233, 69, 96, 0.4); }
.tag-asia { background: rgba(76, 175, 80, 0.2); color: #81c784; border: 1px solid rgba(76, 175, 80, 0.4); }
.tag-europe { background: rgba(33, 150, 243, 0.2); color: #64b5f6; border: 1px solid rgba(33, 150, 243, 0.4); }
.tag-global { background: rgba(156, 39, 176, 0.2); color: #ba68c8; border: 1px solid rgba(156, 39, 176, 0.4); }
```

### 三级信源优先级

1. 各国国防部官方声明、重大演习/部署公告
2. 知名军事智库分析（如IISS、兰德）
3. Jane's Defence、环球网军事、参考消息军事频道

### 主要参考来源

- CNN - Cable News Network: https://www.cnn.com
- CBS News: https://www.cbsnews.com
- Associated Press (AP): https://apnews.com
- Reuters: https://www.reuters.com
- Institute for the Study of War (ISW): https://www.understandingwar.org
- RAND Corporation: https://www.rand.org
- U.S. Central Command: https://www.centcom.mil
- The White House: https://www.whitehouse.gov
- Just Security: https://www.justsecurity.org
- Army Recognition: https://www.armyrecognition.com

---

## 2. 全球财经

| 配置项 | 值 |
|--------|-----|
| 主题名 | 全球财经 |
| 英文标识 | `finance_intel` |
| 收集周期 | 每小时 |
| RRULE | `FREQ=HOURLY;INTERVAL=1` |
| 风格 | 浅色科技风（light_template.html） |
| 标题图标 | 💰 |
| 副标题 | Global Finance Intelligence Report |
| 详细条目标题 | 详细市场动态 |
| 标签列名 | 市场 |
| 严重程度列名 | 影响程度 |
| 页脚备注 | 本报告基于公开市场数据整理生成 \| 仅供参考 |

### 分类标签系统

```
.tag-stock { background: rgba(37, 99, 235, 0.1); color: #2563eb; border: 1px solid rgba(37, 99, 235, 0.3); }
.tag-forex { background: rgba(16, 185, 129, 0.1); color: #059669; border: 1px solid rgba(16, 185, 129, 0.3); }
.tag-commodity { background: rgba(245, 158, 11, 0.1); color: #d97706; border: 1px solid rgba(245, 158, 11, 0.3); }
.tag-policy { background: rgba(139, 92, 246, 0.1); color: #7c3aed; border: 1px solid rgba(139, 92, 246, 0.3); }
.tag-crypto { background: rgba(236, 72, 153, 0.1); color: #db2777; border: 1px solid rgba(236, 72, 153, 0.3); }
```

### 三级信源优先级

1. 各国央行/财政部官方声明、重要经济数据发布
2. 头部金融机构/分析师报告
3. 彭博、路透、财新、华尔街见闻等补充渠道

### 主要参考来源

- Bloomberg: https://www.bloomberg.com
- Reuters Finance: https://www.reuters.com/business
- 财新网: https://www.caixin.com
- 华尔街见闻: https://wallstreetcn.com
- CNBC: https://www.cnbc.com
- Financial Times: https://www.ft.com
- The Federal Reserve: https://www.federalreserve.gov

---

## 3. AI前沿

| 配置项 | 值 |
|--------|-----|
| 主题名 | AI前沿 |
| 英文标识 | `ai_frontier` |
| 收集周期 | 每日 |
| RRULE | `FREQ=DAILY;BYHOUR=9;BYMINUTE=0` |
| 风格 | 浅色科技风（light_template.html） |
| 标题图标 | 🤖 |
| 副标题 | AI Frontier Intelligence Report |
| 详细条目标题 | 详细AI动态 |
| 标签列名 | 领域 |
| 严重程度列名 | 影响力 |
| 页脚备注 | 本报告基于公开技术资讯整理生成 \| 仅供参考 |

### 分类标签系统

```
.tag-llm { background: rgba(37, 99, 235, 0.1); color: #2563eb; border: 1px solid rgba(37, 99, 235, 0.3); }
.tag-coding { background: rgba(16, 185, 129, 0.1); color: #059669; border: 1px solid rgba(16, 185, 129, 0.3); }
.tag-embodied { background: rgba(245, 158, 11, 0.1); color: #d97706; border: 1px solid rgba(245, 158, 11, 0.3); }
.tag-agent { background: rgba(139, 92, 246, 0.1); color: #7c3aed; border: 1px solid rgba(139, 92, 246, 0.3); }
.tag-funding { background: rgba(236, 72, 153, 0.1); color: #db2777; border: 1px solid rgba(236, 72, 153, 0.3); }
```

### 三级信源优先级

1. OpenAI/Google/Anthropic/Meta 等官方公告、重大模型发布
2. 头部研究机构论文、知名AI企业产品更新
3. TechCrunch、The Verge、36氪、机器之心等科技媒体

### 主要参考来源

- OpenAI Blog: https://openai.com/blog
- Google AI Blog: https://ai.googleblog.com
- Anthropic Blog: https://www.anthropic.com/blog
- Meta AI: https://ai.meta.com
- TechCrunch AI: https://techcrunch.com/category/artificial-intelligence
- The Verge AI: https://www.theverge.com/ai-artificial-intelligence
- 36氪: https://36kr.com
- 机器之心: https://www.jiqizhixin.com
- Hugging Face Blog: https://huggingface.co/blog

---

## 4. 地缘政治

| 配置项 | 值 |
|--------|-----|
| 主题名 | 地缘政治 |
| 英文标识 | `geo_politics` |
| 收集周期 | 每日 |
| RRULE | `FREQ=DAILY;BYHOUR=8;BYMINUTE=0` |
| 风格 | 浅色科技风（light_template.html） |
| 标题图标 | 🌐 |
| 副标题 | Global Geopolitics Intelligence Report |
| 详细条目标题 | 详细政治动态 |
| 标签列名 | 地区 |
| 严重程度列名 | 紧迫程度 |
| 页脚备注 | 本报告基于公开来源情报整理生成 \| 仅供参考 |

### 分类标签系统

```
.tag-asia-pacific { background: rgba(37, 99, 235, 0.1); color: #2563eb; border: 1px solid rgba(37, 99, 235, 0.3); }
.tag-europe-atlantic { background: rgba(139, 92, 246, 0.1); color: #7c3aed; border: 1px solid rgba(139, 92, 246, 0.3); }
.tag-middle-east-africa { background: rgba(245, 158, 11, 0.1); color: #d97706; border: 1px solid rgba(245, 158, 11, 0.3); }
.tag-americas { background: rgba(16, 185, 129, 0.1); color: #059669; border: 1px solid rgba(16, 185, 129, 0.3); }
.tag-multilateral { background: rgba(236, 72, 153, 0.1); color: #db2777; border: 1px solid rgba(236, 72, 153, 0.3); }
```

### 三级信源优先级

1. 各国外交部/国防部官方声明、联合国决议
2. 智库分析报告、前官员评论
3. 路透、AP、新华社、参考消息等国际媒体

### 主要参考来源

- Reuters World: https://www.reuters.com/world
- Associated Press: https://apnews.com
- 新华网: http://www.xinhuanet.com
- 参考消息: https://www.cankaoxiaoxi.com
- Council on Foreign Relations: https://www.cfr.org
- Carnegie Endowment: https://carnegieendowment.org
- The Diplomat: https://thediplomat.com

---

## 5. 科技头条

| 配置项 | 值 |
|--------|-----|
| 主题名 | 科技头条 |
| 英文标识 | `tech_headlines` |
| 收集周期 | 每日 |
| RRULE | `FREQ=DAILY;BYHOUR=9;BYMINUTE=0` |
| 风格 | 浅色科技风（light_template.html） |
| 标题图标 | 📱 |
| 副标题 | Tech Headlines Intelligence Report |
| 详细条目标题 | 详细科技动态 |
| 标签列名 | 领域 |
| 严重程度列名 | 影响力 |
| 页脚备注 | 本报告基于公开科技资讯整理生成 \| 仅供参考 |

### 分类标签系统

```
.tag-big-tech { background: rgba(37, 99, 235, 0.1); color: #2563eb; border: 1px solid rgba(37, 99, 235, 0.3); }
.tag-startup { background: rgba(16, 185, 129, 0.1); color: #059669; border: 1px solid rgba(16, 185, 129, 0.3); }
.tag-hardware { background: rgba(245, 158, 11, 0.1); color: #d97706; border: 1px solid rgba(245, 158, 11, 0.3); }
.tag-regulation { background: rgba(239, 68, 68, 0.1); color: #dc2626; border: 1px solid rgba(239, 68, 68, 0.3); }
.tag-ma { background: rgba(139, 92, 246, 0.1); color: #7c3aed; border: 1px solid rgba(139, 92, 246, 0.3); }
```

### 三级信源优先级

1. 科技巨头官方公告（苹果/谷歌/微软/腾讯/字节等）
2. 行业协会/监管机构政策发布
3. TechCrunch、The Verge、36氪、虎嗅、晚点等科技媒体

### 主要参考来源

- TechCrunch: https://techcrunch.com
- The Verge: https://www.theverge.com
- 36氪: https://36kr.com
- 虎嗅: https://www.huxiu.com
- 晚点LatePost: https://www.latepost.com
- Wired: https://www.wired.com
- Ars Technica: https://arstechnica.com

---

## 6. 网络安全

| 配置项 | 值 |
|--------|-----|
| 主题名 | 网络安全 |
| 英文标识 | `cybersecurity_intel` |
| 收集周期 | 每日 |
| RRULE | `FREQ=DAILY;BYHOUR=8;BYMINUTE=0` |
| 风格 | 深色科技风（dark_template.html） |
| 标题图标 | 🛡️ |
| 副标题 | Cybersecurity Intelligence Report |
| 详细条目标题 | 详细安全事件 |
| 标签列名 | 类别 |
| 严重程度列名 | 威胁等级 |
| 页脚备注 | 本报告基于公开安全资讯整理生成 \| 仅供参考 |

### 分类标签系统

```
.tag-vulnerability { background: rgba(239, 68, 68, 0.2); color: #f87171; border: 1px solid rgba(239, 68, 68, 0.4); }
.tag-breach { background: rgba(245, 158, 11, 0.2); color: #fbbf24; border: 1px solid rgba(245, 158, 11, 0.4); }
.tag-apt { background: rgba(139, 92, 246, 0.2); color: #a78bfa; border: 1px solid rgba(139, 92, 246, 0.4); }
.tag-malware { background: rgba(16, 185, 129, 0.2); color: #6ee7b7; border: 1px solid rgba(16, 185, 129, 0.4); }
.tag-policy { background: rgba(59, 130, 246, 0.2); color: #93c5fd; border: 1px solid rgba(59, 130, 246, 0.4); }
```

### 三级信源优先级

1. CISA/CERT 官方通报、重大零日漏洞公告
2. 安全厂商威胁情报报告（CrowdStrike/Mandiant/Palo Alto）
3. BleepingComputer、The Hacker News、安全客等安全媒体

### 主要参考来源

- CISA: https://www.cisa.gov
- NIST NVD: https://nvd.nist.gov
- CrowdStrike Blog: https://www.crowdstrike.com/blog
- Mandiant: https://www.mandiant.com/resources/blog
- BleepingComputer: https://www.bleepingcomputer.com
- The Hacker News: https://thehackernews.com
- 安全客: https://www.anquanke.com

---

## 7. 自定义主题

当用户提供的主题不在预设库中，按以下规则生成：

| 配置项 | 默认值 |
|--------|--------|
| 收集周期 | 每日 |
| RRULE | `FREQ=DAILY;BYHOUR=9;BYMINUTE=0` |
| 风格 | 浅色科技风（除非主题涉及安全/情报/军事，则用深色） |
| 英文标识 | 根据主题名称生成（无空格小写，下划线连接） |
| 三级优先级 | 按主题推断（官方 > 机构 > 媒体） |

### 自定义标签系统规则

- 根据主题内容推断 4-5 个主要分类维度
- 每个标签使用不同色系（蓝/绿/橙/紫/粉），确保视觉区分度
- 深色模板：使用 `rgba` 低透明度背景 + 高亮度文字
- 浅色模板：使用 `rgba` 低透明度背景 + 深色文字

### 标签配色参考（深色模板）

```
蓝色系: rgba(33, 150, 243, 0.2) / #64b5f6 / rgba(33, 150, 243, 0.4)
绿色系: rgba(76, 175, 80, 0.2) / #81c784 / rgba(76, 175, 80, 0.4)
橙黄系: rgba(255, 152, 0, 0.2) / #ffb74d / rgba(255, 152, 0, 0.4)
紫色系: rgba(156, 39, 176, 0.2) / #ba68c8 / rgba(156, 39, 176, 0.4)
粉色系: rgba(233, 69, 96, 0.2) / #ff6b6b / rgba(233, 69, 96, 0.4)
```

### 标签配色参考（浅色模板）

```
蓝色系: rgba(37, 99, 235, 0.1) / #2563eb / rgba(37, 99, 235, 0.3)
绿色系: rgba(16, 185, 129, 0.1) / #059669 / rgba(16, 185, 129, 0.3)
橙黄系: rgba(245, 158, 11, 0.1) / #d97706 / rgba(245, 158, 11, 0.3)
紫色系: rgba(139, 92, 246, 0.1) / #7c3aed / rgba(139, 92, 246, 0.3)
粉色系: rgba(236, 72, 153, 0.1) / #db2777 / rgba(236, 72, 153, 0.3)
```
