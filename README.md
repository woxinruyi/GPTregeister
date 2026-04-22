# OpenAI 自动注册工具

自动批量注册 OpenAI 账号，支持多代理轮换、多线程并发。

---

## 环境要求

- Python 3.8+
- 依赖安装：

```bash
pip install curl_cffi
```

---

## 文件说明

| 文件 | 作用 |
|---|---|
| `gpt.py` | 主程序 |
| `.env` | 配置文件 (邮箱、代理、输出路径等) |
| `proxies.txt` | 代理列表文件 (每行一个代理) |

---

## 配置文件 (.env)

### 邮箱模式

支持两种邮箱来源，通过 `EMAIL_MODE` 切换：

| 模式 | 值 | 说明 |
|---|---|---|
| Cloudflare Worker | `cf` | 使用自有域名随机生成邮箱，需配置 `MAIL_DOMAIN` / `MAIL_WORKER_BASE` / `MAIL_ADMIN_PASSWORD` |
| Hotmail007 API | `hotmail007` | 通过 API 拉取微软邮箱，需配置 `HOTMAIL007_API_KEY` |

**Cloudflare 模式配置：**

```env
EMAIL_MODE=cf
MAIL_DOMAIN=your-domain.com
MAIL_WORKER_BASE=https://mail-worker.your-domain.com
MAIL_ADMIN_PASSWORD=your-password
```

**Hotmail007 模式配置：**

```env
EMAIL_MODE=hotmail007
HOTMAIL007_API_URL=https://gapi.hotmail007.com
HOTMAIL007_API_KEY=你的API密钥
HOTMAIL007_MAIL_TYPE=outlook-premium
HOTMAIL007_MAIL_MODE=imap
```

`HOTMAIL007_MAIL_MODE` 支持 `graph` (Microsoft Graph API) 和 `imap` (IMAP 协议) 两种收信方式。

### 代理配置

两种方式二选一：

```env
# 方式一：单代理
PROXY=http://127.0.0.1:7890

# 方式二：代理列表文件 (批量注册时自动轮换)
PROXY_FILE=proxies.txt
```

### 批量注册配置

```env
BATCH_COUNT=10
BATCH_THREADS=2
```
<div align="center">
注册一键对接
【aiyiwei.vip】开发者和AI爱好者调用中转：100ms响应，1元开票，30+工具零改造
<p>claude code使用特价 Claude Code分组。 gpt使用codex专属分组和纯az分组。gemini使用gemini-cli分组 新增claude code4.7</p>
<p>限时特价分组，1毛到2毛每百万token gpt-5-nano-2025-08-07 专属养虾</p>
<p>看过来 👉https://aiyiwei.vip/register?aff=9RDC（尾部带个人邀请码，介意可删除尾部字母）</p>
<p>-官网 1-2折，534个全球模型统一管控。</p>
<p>-0.5元到0.7元人民币每刀</p>
<p>-最低1元起充，按需使用无现金流压力</p>
<p>-💼 财务合规无忧</p>
<p>-每笔充值均可开电子发票，最低 1元 起开</p>
<p>-注册就送 $0.2，每天签到领 $0.2-$1</p>
<p>-告别代充灰色渠道，审计直接过	</p>
<p>-🛠️ 30+企业工具一键接入，现有系统零改造</p>
<p>-Claude Code/Cline/Cursor企业部署 → 文档已备</p>
<p>常用龙虾文档:https://migxy8em66.apifox.cn/doc-8196816</p>
<p>-Claude Code → https://migxy8em66.apifox.cn/doc-8196820</p>
<p>-Cursor → https://migxy8em66.apifox.cn/doc-8196829</p>
<p>-Cline → https://migxy8em66.apifox.cn/doc-8196827</p>
<p>-等30多个代码和开发工具适配文档已备齐</p>
<p>-一个接口自动适配，标准OpenAI格式，现有代码改个base_url直接跑，1小时完成接入</p>
<p>-5分钟配通工具，满意再规模化——让AI基础设施像水电一样即开即用</p>
<p>-推广有邀请奖励：推广奖励支持支付宝提现</p>

</div>

### 输出路径

```env
TOKEN_OUTPUT_DIR=./tokens
CLI_PROXY_AUTHS_DIR=/path/to/auths
```

- `TOKEN_OUTPUT_DIR` -- Token JSON 文件保存目录
- `CLI_PROXY_AUTHS_DIR` -- 若配置，注册成功后自动拷贝 token 到该目录并删除本地副本

---

## 代理列表文件 (proxies.txt)

每行一个代理地址，空行和 `#` 开头的注释行会被忽略。

```
# HTTP 代理
http://127.0.0.1:7890
http://user:pass@proxy1.com:8080

# SOCKS5 代理
socks5://127.0.0.1:1080
socks5://user:pass@proxy2.com:1080
```

批量注册时会按 **round-robin** 顺序自动轮换使用这些代理。

---

## 命令行参数

```
python gpt.py [参数]
```

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--proxy` | 无 | 单个代理地址 |
| `--proxy-file` | 读 .env `PROXY_FILE` | 代理列表文件路径 |
| `--count` | 无 (无限循环) | 批量注册数量，注册够了自动停止 |
| `--threads` | 1 | 并发线程数 |
| `--once` | - | 只运行一次 (等同 `--count 1`) |
| `--check` | - | 先检测已有 token 状态，不足阈值时自动补注册 |
| `--sleep-min` | 5 | 每次注册间隔最短秒数 |
| `--sleep-max` | 30 | 每次注册间隔最长秒数 |
| `--email-mode` | 读 .env | 邮箱模式: `cf` / `hotmail007` |
| `--hotmail007-key` | 读 .env | 覆盖 .env 中的 API Key |
| `--hotmail007-type` | 读 .env | 覆盖 .env 中的邮箱类型 |
| `--hotmail007-mail-mode` | 读 .env | 收信模式: `graph` / `imap` |

---

## 使用示例

### 1. 单次注册 (直连)

```bash
python gpt.py --once
```

### 2. 单代理注册一个

```bash
python gpt.py --proxy http://127.0.0.1:7890 --once
```

### 3. 单代理批量注册 10 个

```bash
python gpt.py --proxy http://127.0.0.1:7890 --count 10
```

### 4. 多代理轮换 + 批量注册

```bash
python gpt.py --proxy-file proxies.txt --count 20
```

### 5. 多代理 + 3 线程并发批量注册

```bash
python gpt.py --proxy-file proxies.txt --count 20 --threads 3
```

### 6. 全部配置写在 .env，直接运行

```env
PROXY_FILE=proxies.txt
BATCH_COUNT=10
BATCH_THREADS=2
```

```bash
python gpt.py
```

### 7. 检测已有 token + 自动补注册

```bash
python gpt.py --check --proxy-file proxies.txt
```

先扫描 `CLI_PROXY_AUTHS_DIR` 下的 token 文件，刷新过期的、删除无效的，可用数低于阈值 (默认 10) 时自动补注册。

### 8. 无限循环模式 (持续注册)

```bash
python gpt.py --proxy-file proxies.txt --threads 2
```

不指定 `--count` 时为无限循环模式，按 `Ctrl+C` 停止。

---

## 输出文件

| 文件 | 说明 |
|---|---|
| `token_xxx@xxx_时间戳.json` | 注册成功的 Token JSON (含 access_token / refresh_token / email 等) |
| `accounts.txt` | 所有成功注册的账号密码，格式: `邮箱----密码` |

---

## 注意事项

1. 代理必须为非 CN/HK 地区的 IP，否则网络检查会拦截
2. 多线程数建议不超过代理数量，避免同一代理并发过多被风控
3. `Ctrl+C` 可随时优雅中断所有线程
4. `--sleep-min` / `--sleep-max` 控制注册间隔，防止频率过高
