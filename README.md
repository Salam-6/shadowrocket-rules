# Siri AI / Apple Intelligence 小火箭規則集

### 配置模式下讓 Apple Intelligence 流量走對節點

**28 條域名 · Shadowrocket RULE-SET · 一條連結導入**

**直接複製導入（類型 RULE-SET，策略選 PROXY 或美國節點，排在規則最上面）：**

```
https://raw.githubusercontent.com/Salam-6/shadowrocket-rules/main/AppleIntelligence.list
```

---

## 這是什麼

一份 Shadowrocket（小火箭）的 `RULE-SET` 規則集，只管 Siri AI / Apple Intelligence / Private Relay 的流量。規則提取自 Lunariae Remix 配置中專門標註的 Apple Intelligence 段落，去重合併共 28 條。

Apple Intelligence 不是一個域名，是一串：中繼、Siri 搜索、Private Cloud Compute 的 mask 接口、位置服務，任何一個走錯節點都可能報錯。這份規則集把這一串域名打包，策略統一走代理節點。

不用開 HTTPS 解密，也不用改 Host。

## 快速開始（1 分鐘）

**第 1 步：複製規則集連結**

```
https://raw.githubusercontent.com/Salam-6/shadowrocket-rules/main/AppleIntelligence.list
```

**第 2 步：在小火箭裡添加**

打開 Shadowrocket → 配置 → 點你正在用的配置 → 規則 → 右上角 `+`：

| 設定項 | 填什麼 |
| --- | --- |
| 類型 | `RULE-SET` |
| 策略 | `PROXY`，或你的美國節點 / AI 組 |
| 規則集 | 粘貼上面那條連結 |

**第 3 步：把這條規則拖到最上面**

規則從上往下匹配，先命中先算。這條必須排在蘋果服務直連規則之前，否則這些 `apple.com` 域名會先被直連截走。

**第 4 步：保存，喊一次 Siri**

配置模式下觸發 Siri AI，能正常回答就成了。

---

## 28 條域名，每條是幹嘛的

| 域名 | 作用 |
| --- | --- |
| `guzzoni.apple.com` | Siri 核心接口 |
| `smoot.apple.com`（後綴） | Siri 搜索 |
| `apple-relay.apple.com`（後綴） | Apple 中繼入口 |
| `apple-relay.cloudflare.com`（後綴） | 中繼走 Cloudflare 的路 |
| `apple-relay.fastly-edge.com`（後綴） | 中繼走 Fastly 的路 |
| `apple-relay.akamaized.net`（後綴） | 中繼走 Akamai 的路 |
| `apple-relay.tasty-edge.com`（後綴） | 中繼邊緣節點 |
| `apple-relay.mask.apple-dns.net`（後綴） | 中繼 mask 解析 |
| `cp4.cloudflare.com`（後綴） | 中繼 Cloudflare 節點 |
| `mask-api.fe.apple-dns.net` | Private Cloud Compute mask 接口 |
| `mask-api.icloud.com` | 同上，iCloud 側 |
| `mask-t.apple-dns.net` | mask 隧道 |
| `mask.apple-dns.net` | mask 解析 |
| `mask-h2.icloud.com`（後綴） | mask HTTP/2 通道 |
| `mask.icloud.com`（後綴） | iCloud Private Relay 相關 |
| `gateway.icloud.com`（後綴） | iCloud 網關 |
| `gspe1-ssl.ls.apple.com`（後綴） | 位置服務 |
| `ls.apple.com`（後綴） | 位置服務整組 |
| `apps.mastic.com`（後綴） | Apple Intelligence 相關服務 |
| `DOMAIN-KEYWORD,siri` | 兜底抓所有帶 siri 的域名 |
| `*mask*.apple-dns.net`、`*mask*.icloud.com`（通配） | mask 變體主機名 |
| `*siri*.apple.com`（通配） | Siri 變體主機名 |
| `guzzoni-apple-com.v.aaplimg.com` | Siri 接口 CDN 別名 |
| `weatherkit.apple.com` | 天氣 |
| `amp-api.apps.apple.com` | App Store 接口 |
| `sf-api-token-service.itunes.apple.com` | App Store 令牌 |
| `apps.mzstatic.com`（後綴） | App Store 靜態資源 |

取捨說明：`ls.apple.com` 後綴和 `DOMAIN-KEYWORD,siri` 範圍較寬，位置服務和名字帶 siri 的域名會一起走代理節點。介意的話可以下載文件改成本地規則，在不想用的行首加 `#` 關掉，建議一次只關一條、關完測一次 Siri。

---

## 順序放錯，加了也白加

1. **這條排最上面**，至少在蘋果服務直連規則之前。
2. **策略選代理節點**，選 `DIRECT` 等於沒加。
3. **不要加進 HTTPS 解密，不要加進 Host。** 這是規則集，不是模塊。

## 常見問題

**Q1：加了還是報錯？** 先查三件事：順序是不是最上面、策略是不是代理節點、節點還活著沒。都對還報錯，切全局代理試一次：全局能用、配置報錯，說明還有域名漏網，去小火箭「數據」頁看 Siri 連了哪些域名走了哪個策略；全局也報錯，那就不是規則問題，是帳號地區、系統語言或機型限制。

**Q2：能繞過地區/語言限制嗎？** 不能保證。規則只解決分流，能不能用還取決於系統語言、Siri 語言、App Store 帳號地區、機型地區。分流對了是必要條件，不是充分條件。

**Q3：會牽連其他蘋果服務嗎？** 少量會：位置服務、iCloud 網關等會跟著走代理，速度可能慢一點但不會壞。

**Q4：需要 HTTPS 解密或改 Host 嗎？** 都不需要。

---

## 來源

2026-12-20 從 Lunariae Remix 配置提取 Apple Intelligence 段落 20 條，與 jingcaifeng666-prog/siri-ai-shadowrocket-rules 的 26 條（6 處公開規則源合併、真機實測版）去重合併為 28 條。原配置中 Apple 服務直連和廣告攔截規則未收錄。

## 更新日誌

| 日期 | 改動 |
| --- | --- |
| 2026-12-20 | 首版發布：20 條 Apple Intelligence 規則集 |
| 2026-12-20 | 合併完整版：28 條，補通配、天氣、App Store 令牌 |

## 免責聲明

本倉庫只整理公開的域名分流規則，不提供節點、不提供訂閱、不保證任何地區可用性。使用後果自負，請遵守當地法律法規和相關服務條款。
