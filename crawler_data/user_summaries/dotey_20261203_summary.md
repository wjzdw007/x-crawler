**dotey 2026年12月3日推文分析**

**新工具/技术**
- **Claude 本地部署（AWS AI Factories）**：企业可在自有数据中心运行 Claude，由 AWS 建设并运维，提示词与输出不出机房；Opus、Sonnet、Haiku 均可用，Fable 视地区而定，已落地土耳其 Akbank、巴西 Forlex，瞄准金融、芯片、政府等数据主权场景。
- **Orca 设计/文档插件**：dotey 为 Orca 写了插件，让设计稿与文档在编辑器内完成；此前 Orca 团队用 Neon 扫代码库、提 UI 改进建议再出内部构建验证，形成“AI 提方案—人工评审—合并”闭环。
- **后量子加密迁移**：NSA、CISA、白宫与 Amazon、Anthropic、Apple、Cloudflare、Google、微软、OpenAI、Oracle 同日发声，建议 TLS 升到 1.3 并启用 X25519MLKEM768 混合方案，内部签名换 ML-DSA，过渡期用 3072 位 RSA 或 P-384。

**核心观点/方法论**
- **executable spec 是唯一可信来源**：CI 里没有足够的 regression test，agent 改代码就等于没有安全网——任何文档都不如可执行测试。省力做法是把需求文档直接丢给 agent，让它倒推测试用例，覆盖率能到七七八八。
- **订阅制的“补贴”要按 API 价折算才看得清**：SemiAnalysis 测算 200 美元档用满额度，Claude Ultra 值 11,726 美元（58.6 倍）、Google AI Ultra 值 10,436 美元（52.2 倍），但换旗舰模型后降到 12–18 倍；Anthropic 是唯一 20 美元档不缩水的（约 1,200 美元、58.9 倍）。前提是额度用满 + 典型 agent 编程 token 组合，实际人均只用约 20%，别把上限当承诺。
- **加密迁移的紧迫性来自 AI 而非量子机**：真正的风险是“今天收集、以后解密”，且攻击可能只需普通算力；最难的环节是写死在硬件里的签名与信任根，只能靠采购时锁定后量子支持。

**实践经验/案例**
- **模型供给是开发者工具的真实风险**：OpenAI 与 Build（原 Cursor）从断供到恢复合作，dotey 以“Cursor 改名 Grok Build”调侃，提醒工具链别把身家押在单一模型供应商上。
- **配额与可用性直接决定节奏**：Codex 当日完成额度重置、Google Antigravity 开放香港，这类小变化对日常开发流的影响，往往比模型跑分更实在。