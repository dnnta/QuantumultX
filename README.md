# Quantumult X 配置库

Quantumult X 公开配置，主配置位于 [`profile/QX_Config.conf`](profile/QX_Config.conf)。

## 🚀 快速开始

### 1. 导入配置

在 Quantumult X 中：

1. 点击「配置」
2. 选择「下载」或「从文件导入」
3. 复制以下地址：
   ```
   https://raw.githubusercontent.com/dnnta/QuantumultX/refs/heads/main/profile/QX_Config.conf
   ```

### 2. 配置订阅

编辑 `[server_remote]` 部分添加你的机场订阅链接。

## ✨ 主要特性
### 🔧 完整配置

- **智能分流**：国内直连、国外代理与广告拦截
- **地区策略**：香港、台湾、日本、新加坡、美国、韩国、英国、德国、荷兰节点自动优选
- **策略优选**：支持手动选择、延迟测试、美国节点目标地址哈希
- **DNS**：使用阿里 DNS 与腾讯 DNS 的 DoH 服务，支持优先尝试 DoH3
- **IPv6 控制**：默认禁用 AAAA 解析，降低双栈环境下的分流偏差
- **网络兼容**：预设 DNS 排除域名、UDP 白名单及私有地址绕行规则

### 📋 规则集成

- **国内直连**：Apple、微信、国内媒体、ChinaMax 规则交由 `🇨🇳 Direct` 策略（默认直连）处理，常用金融服务与局域网直连
- **国际服务**：Global 国际规则与兜底分流统一交由 `Global` 策略处理
- **广告拦截**：AWAvenue 与 Advertising 规则统一交由 `Ads` 策略处理

## 🌐 策略说明

| 策略 | 用途 | 节点选择 |
|------|------|----------|
| `Global` | 国际流量总策略与兜底 | `proxy`、九个地区优选、`Other`、`direct` |
| `🇨🇳 Direct` | 国内与直连服务 | 默认 `direct`，可按需切换 `Global` |
| `🇭🇰 HK` / `🇹🇼 TW` / `🇯🇵 JP` / `🇸🇬 SG` / `🇺🇸 US` / `🇰🇷 KR` / `🇬🇧 UK` / `🇩🇪 DE` / `🇳🇱 NL` | 地区节点自动优选 | 按节点名称正则匹配并定期测速 |
| `US Dest-hash` | 美国节点会话保持 | 按目标地址稳定选择美国节点 |
| `Other` | 其他可用节点 | 排除地区、套餐、流量与客服类节点名称 |
| `Ads` | 广告规则 | 拒绝或直连 |

## 🔐 隐私与安全

本仓库中的 `QX_Config.conf` 为公开配置：
- ✅ 所有规则链接都是公开的
- ✅ 节点地址与订阅 URL 均使用注释占位符
- ✅ 个人订阅 Token、节点密码仅保存在本地
- ✅ 主配置不绑定设备 ID，不包含重写、MITM、脚本与手动检测任务

## 🤝 特别鸣谢


- [iOS 规则脚本库 - blackmatrix7](https://github.com/blackmatrix7/ios_rule_script)
- [资源解析 - KOP-XIAO](https://github.com/KOP-XIAO/QuantumultX)
- [广告规则 - AWAvenue](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目采用 MIT License 开源许可证。详见 [LICENSE](LICENSE) 文件。

## ⚠️ 免责声明

本仓库提供的配置仅供学习参考使用，用户需自行承担使用本配置的一切后果。

---

**最后更新**: 2026-11-08
