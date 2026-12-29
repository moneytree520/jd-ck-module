# 京东 CK 上传模块 · 自用版

> 本仓库 fork 自 [zhurui360-dot/jd-ck-module](https://github.com/zhurui360-dot/jd-ck-module)，保留上游原版一套，另加一套自己修改的「精简版」，两套共存、互不干扰。
> **本页是自己这套的首页说明**；上游原版的完整文档见 [README-upstream.md](README-upstream.md)。

---

## 一、两套是什么

| | 原版套 | 自己修改套（精简版） |
|---|---|---|
| 模块 / 脚本 | 33 个模块 + 20 个 JS（原文件名） | 33 个 `*_lite` 模块 + 20 个 `*_lite.js` |
| script-path 指向 | `zhurui360-dot/jd-ck-module` | `moneytree520/jd-ck-module` |
| 抓取内容 | 每次上传 15 字段全参数串 | 默认只传 `pt_key;pt_pin`，可切 `full` 传全参数 |
| 开关参数 | 无 | `capture_mode=lite` / `full` |
| `[Script]` 名 | `jd_full_upload` | `jd_lite_upload` |
| 更新方式 | 上游更新自动生效 | 改本仓库立即生效，上游更新需手动同步 |

原版套的文件和订阅地址**一个字没改**，需要原版行为或上游更新时照常用。

---

## 二、精简版改了什么，为什么

上游原版每次打开京东 App 都把 15 个字段的全参数串写进面板 `JD_COOKIE`。但 [JDOOOK](https://github.com/addasx233/JDOOOK) 首次拿到全参数后，会把设备信息存到 `cache/accounts/<pt_pin>.json`，再把面板变量改写成 `pt_key=...;pt_pin=...;`，之后所有脚本按 `pt_pin` 读缓存。也就是说：

**全参数上传本质上只是一次「初始化设备缓存」的动作，不是日常同步动作。** 每次重传反而有副作用：UA 里的 `ep` 时间戳、经纬度每次都变，容易触发「参数缺 UA / 缺 lng/lat」的误报，也可能把有效 CK 覆盖掉。

所以精简版加了一个**手动可控**的开关 `capture_mode`：

| 值 | 面板写入 | 什么时候用 |
|---|---|---|
| `lite`（默认） | `pt_key=...;pt_pin=...;`（约 65–84 字节） | 日常，设备信息读 JDOOOK 缓存，不做全参数缺失检查 |
| `full` | 15 字段全参数串（约 500–600 字节） | 首次使用 / 换设备换手机 / 脚本跑不了要重灌设备缓存 |

`full` 跑一次后，等 JDOOOK 下次运行重写缓存并把面板变量瘦身回短 CK，再切回 `lite`。通知里带「🎛️ 模式：精简 / 全参数」，切换是否生效一眼可见。

### 判定状态机

| 情况 | 动作 |
|---|---|
| 首次 lite（无去重记录） | 上传短 CK |
| `pt_key` 变了 | 上传短 CK |
| 切到 `full` / 切回 `lite` | **强制放行**，上传对应模式的值 |
| 同模式、`pt_key` 未变且在 6 小时内 | 跳过，发「♻️ 京东 CK 未变化」 |

切换模式时会同时绕过 6 小时去重和 20 秒并发锁，否则 `pt_key` 没变时开关会失效。

### 保留与隔离

- **原样保留**：`panelCleanup()` 面板侧按备注去重、更新后自动启用、`jdapp;` UA 过滤、微信小程序 unionId → `KDXG_UNIONID`、TG / PushPlus / Webhook 通知、6 小时去重。
- **键隔离**：精简版用 `jd_lite_last_upload_v1_<pin>` / `jd_lite_upload_lock_<pin>`，与原版 `jd_full_*` 完全分开，两套不会互相挡住。

---

## 三、快速上手

1. **只启用精简版的一个模块**，把对应的原版模块停用。同一个 MITM 规则（`api.m.jd.com`、`qiwei-front.jdl.com`）上挂多个模块，会对同一次请求各跑一遍、抢着写 `JD_COOKIE`。
2. 填面板和通知参数，再加 `capture_mode=lite`。面板配置：呆呆 Open API 建应用勾 `envs` 拿 `app_key`/`app_secret`；青龙用 `client_id`/`client_secret`。
3. 装 CA 证书并开启 HTTPS 解密，MITM 主机名含 `api.m.jd.com` 和 `qiwei-front.jdl.com`，出口选 DIRECT。
4. 打开京东 App 进「种豆得豆」逛一下，收到「✅ 京东 CK 已更新」且带「🎛️ 模式：精简」即成功，去面板确认 `JD_COOKIE` 更新时间。
5. 首次使用或换设备：把 `capture_mode` 改成 `full`，触发一次上传（通知显示「全参数」「全参数齐全」），等 JDOOOK 跑过一次写缓存，**再切回 `lite`**。

客户端通用教程（证书安装、各平台详细步骤、通知配置项、排查）见 [README-upstream.md](README-upstream.md) 的「三、客户端使用说明」，精简版同样适用，只需把模块换成 `*_lite`。

### 各平台怎么改 `capture_mode`

| 平台 | 改法 |
|---|---|
| FlClash / Surge / Loon（带模块设置） | 模块设置里 `capture_mode` 填 `lite` 或 `full`，改完在模块详情点「更新」 |
| 小火箭 Shadowrocket | 导入后编辑模块，改 `argument=` 末尾的 `capture_mode=lite` |
| Quantumult X（订阅 + BoxJS） | BoxJS 加字符串键 `jd_capture_mode`，值 `lite` / `full` |
| Quantumult X（本地重写规则） | `#` 参数串后加 `&capture_mode=full` |

---

## 四、精简版订阅地址（raw）

命名规律：原版模块文件名加 `_lite` 后缀，用户名换成 `moneytree520`。

### 呆呆面板

**FlClash**
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/flclash/jd_daidai_tg_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/flclash/jd_daidai_pushplus_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/flclash/jd_daidai_webhook_lite.sgmodule
```

**Surge / Loon（iOS）**
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/ios/jd_daidai_ios_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/ios/jd_daidai_ios_tg_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/ios/jd_daidai_ios_pushplus_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/ios/jd_daidai_ios_webhook_lite.sgmodule
```

**小火箭 Shadowrocket**（含单脚本模式配置片段）
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/shadowrocket/jd_daidai_shadowrocket_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/shadowrocket/jd_daidai_shadowrocket_tg_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/shadowrocket/jd_daidai_shadowrocket_pushplus_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/shadowrocket/jd_daidai_shadowrocket_webhook_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/shadowrocket/jd_daidai_shadowrocket_config_lite.txt
```

**Quantumult X**（conf 复用 flclash/ios 的精简 JS）
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/quantumultx/jd_daidai_qx_lite.conf
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/quantumultx/jd_daidai_tg_qx_lite.conf
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/quantumultx/jd_daidai_pushplus_qx_lite.conf
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/daidai/quantumultx/jd_daidai_webhook_qx_lite.conf
```

### 青龙面板

**FlClash**
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/flclash/jd_qinglong_tg_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/flclash/jd_qinglong_pushplus_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/flclash/jd_qinglong_pushplus_local_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/flclash/jd_qinglong_webhook_lite.sgmodule
```

**Surge / Loon（iOS）**
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/ios/jd_qinglong_ios_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/ios/jd_qinglong_ios_tg_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/ios/jd_qinglong_ios_pushplus_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/ios/jd_qinglong_ios_webhook_lite.sgmodule
```

**小火箭 Shadowrocket**
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/shadowrocket/jd_qinglong_shadowrocket_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/shadowrocket/jd_qinglong_shadowrocket_tg_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/shadowrocket/jd_qinglong_shadowrocket_pushplus_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/shadowrocket/jd_qinglong_shadowrocket_webhook_lite.sgmodule
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/shadowrocket/jd_qinglong_shadowrocket_config_lite.txt
```

**Quantumult X**
```
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/quantumultx/jd_qinglong_qx_lite.conf
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/quantumultx/jd_qinglong_tg_qx_lite.conf
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/quantumultx/jd_qinglong_pushplus_qx_lite.conf
https://raw.githubusercontent.com/moneytree520/jd-ck-module/main/qinglong/quantumultx/jd_qinglong_webhook_qx_lite.conf
```

> `jd_qinglong_pushplus_local_lite.sgmodule` 是本地 JS 特例，`script-path` 指向同目录的 `jd_ck_to_qinglong_pushplus_lite.js`，需手动把 JS 一起导入，不走远程下载。

---

## 五、维护与注意

- **只启用一个模块**：原版与精简版、tg / pushplus / webhook 各版本之间，同一 MITM 规则上同时启用都会重复写面板。
- **上游更新不同步**：原版套会随上游自动更新，精简版不会。要同步上游改动时，重跑生成器 `generate_lite_set.py <仓库根目录>` 重新生成整套 `*_lite` 文件；生成器与全量仿真脚本留档在 `E:/WorkBuddy/甲骨文/jd-ck-lite/`（本仓库不含）。
- **验证方式**：`node --check` 语法检查 + `sim_all.js` 四场景仿真（首次 lite 短 CK → 切 full 全参数 → 切回 lite 短 CK → 同模式重复 0 上传），20 个精简 JS 全部通过。
- **设备缓存位置**：`/opt/daidai/Dumb-Panel/scripts/addasx233_JDOOOK/cache/accounts/<pt_pin>.json`；面板上 `JD_COOKIE` 被瘦身为短 CK 是正常现象，不是 CK 丢失。
- 网页 CK（`WEBJD_COOKIE`）、快递小哥 `KDXG_UNIONID`、BoxJS 键名等说明见 [README-upstream.md](README-upstream.md)。
