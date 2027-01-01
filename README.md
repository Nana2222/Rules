# Rules — 自用规则与插件三层归口仓库

本仓库托管跨端共享的轻量分流规则集与手机 Loon 体验优化插件，采用**三层归口架构**，避免规则散落、冲突或难以回滚。

---

## 一、三层归口原则

| 层级 | 职责定位 | 托管位置 | 适用终端 | 变更与回滚方式 |
| :--- | :--- | :--- | :--- | :--- |
| **第 1 层：常规分流** | 上游规则集未覆盖或需显式指定的直连 / 代理域名 | 本仓库 `Direct.list`、`ProxyLite.list` | 全端共享（手机 Loon + 旁路由 Mihomo + 桌面/便携端裸核） | 修改仓库并推送，各端按订阅刷新或热刷生效 |
| **第 2 层：App 体验优化 / PCDN 拦截** | 屏蔽国内主流 App 垃圾 PCDN/MCDN 节点与体验降级源（纯规则 / 明文 HTTP 拦截，零 MITM、零脚本） | 本仓库 `MyAppOptimize.lpx` | 手机 Loon 独立插件 | 在 Loon 插件列表中一键开关或更新插件 |
| **第 3 层：纠偏白名单（压制第三方插件误杀）** | 压过第三方去广告 / HTTPDNS 拦截插件造成的误伤，以及本机基础直连/组网规则 | 手机 Loon 本地 `[Rule]` 顶部 + 本文档台账 | 手机 Loon 本地配置 | 因 Loon 引擎优先级为 `local > plugin > subscription > FINAL`，置顶本地规则即可精准压制插件误杀 |

> **安全边界**：本仓库为**公开仓库**。严禁在任何文件或提交记录中写入私密 Tailnet 域名、家庭/服务器私密 IP、内网私密服务子域清单、密钥、Token 或账号凭据。

---

## 二、仓库文件索引（公开部分）

| 文件 | 归口层级 | 用途 | Raw 订阅链接 |
| :--- | :--- | :--- | :--- |
| `Direct.list` | 第 1 层 | 自用直连规则集（全端共享） | `https://raw.githubusercontent.com/Nana2222/Rules/main/Direct.list` |
| `ProxyLite.list` | 第 1 层 | 自用轻量代理规则集（全端共享） | `https://raw.githubusercontent.com/Nana2222/Rules/main/ProxyLite.list` |
| `MyAppOptimize.lpx` | 第 2 层 | Loon 自用 App 体验优化插件（当前含 B 站 MCDN/PCDN 域名与明文分片拦截） | `https://raw.githubusercontent.com/Nana2222/Rules/main/MyAppOptimize.lpx` |

> 仓库内其余历史文件保持原样保留，不作删改以兼容旧引用。

---

## 三、手机 Loon 本地置顶纠偏白名单台账（第 3 层）

因 Loon 匹配优先级为 `local > plugin > subscription > FINAL`，凡用于压制第三方插件误杀的放行条目，统一写在手机 Loon 本地 `[Rule]` 顶部，并在本节登记原因与回滚方式。

### 3.1 2027-01-01 微信防误伤放行（4 条）

```ini
# 压过 HTTPDNS拦截器 误杀微信就近调度导致切前台卡顿
DOMAIN,dns.weixin.qq.com.cn,DIRECT
DOMAIN,aedns.weixin.qq.com,DIRECT

# 压过 微信公众号去广告 / 微信小程序去广告 误杀朋友圈视频封面与图片
DOMAIN,wxsnsdythumb.wxs.qq.com,DIRECT
DOMAIN,wximg.wxs.qq.com,DIRECT
```

- **原因**：
  1. `dns.weixin.qq.com.cn`、`aedns.weixin.qq.com`：防止第三方 `HTTPDNS拦截器` 拦截微信自有调度域名，导致微信切回前台长时间「收取中」或连接卡顿。
  2. `wxsnsdythumb.wxs.qq.com`、`wximg.wxs.qq.com`：防止第三方 `微信公众号去广告` / `微信小程序去广告` 插件误伤朋友圈视频缩略图与图片加载。
- **回滚方法**：在 Loon 本地 `[Rule]` 顶部删除或注释上述 4 条规则后保存生效，即可恢复由对应第三方插件接管。

### 3.2 2027-01-01 旁路由 Fake-IP 场景海外 QUIC 快速降级（1 条）

```ini
# 2027-01-01 家里 Wi-Fi 旁路由 Fake-IP 场景海外 QUIC 毫秒级降级 TCP 防黑洞卡顿，no-resolve 保外出 5G 零 DNS 泄露
AND,((PROTOCOL,QUIC),(IP-CIDR,198.18.0.0/16,no-resolve)),REJECT
```

- **原因**：在家里 Wi-Fi 旁路由 Fake-IP（`198.18.0.0/16`）环境下，海外站点 QUIC（UDP 443）易发生黑洞静默超时卡顿；通过本地置顶 `REJECT` 使其毫秒级快速降级为 TCP，同时携带 `no-resolve` 避免外出 5G/蜂窝网络触发多余本地 DNS 解析与泄露。
- **回滚方法**：在 Loon 本地 `[Rule]` 顶部删除或注释上述 1 条规则后保存生效。

### 3.3 本地固定基础规则分类（架构说明）

除上述第三方插件纠偏条目外，手机 Loon 本地 `[Rule]` 还保留以下通用基础分类（具体私密地址与主机配置仅留存本机，不写入公开仓库）：

- **局域网与私有地址直连**：RFC1918 私网网段、链路本地地址与局域网回环直连。
- **异地组网与私有回环**：私有组网（如 Tailscale 网段与回环策略）直连/专用策略分流。
- **基础防泄露与兜底**：国内兜底直连（如 `GEOIP,CN`）与最终兜底规则（`FINAL`）。

---

## 四、维护规范

1. **编码与换行**：全部 `.list` 与 `.lpx` 文件统一使用 **UTF-8（无 BOM）+ LF** 换行。
2. **注释规范**：每次新增规则或插件分组，必须附带 `# 日期 + 用途/原因` 中文注释，便于后续审计与清理。
3. **验证要求**：修改 `Direct.list` / `ProxyLite.list` 后需核对规则条目集合无意外增删，并在 Mihomo 旁路由热刷验证规则计数与日志零告警；修改 `.lpx` 后需通过 Loon 语法验证再发布。
