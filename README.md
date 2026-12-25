# 技能獨立驗證閘 Skill Verification Gate

新增或修改 Skill、記憶規則同自動化流程前，先做共存檢查，再由非作者獨立驗證，逐項批准先落地。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 新增或修改 Skill、記憶規則同自動化流程前，先做共存檢查，再由非作者獨立驗證，逐項批准先落地。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/skill_verification_gate/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「呢個新 Skill 安裝前幫我做共存檢查同安全檢查，唔好自己批准自己。」
- 「Review this proposed skill change independently and grade the evidence.」

## 限制同安全邊界
- 唔跑第三方安裝腳本；唔自動安裝、更新、歸檔或刪除任何 Skill。
- 唔自我批准：提出者唔可以同時做驗證者；對外動作逐次經用戶批准。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Independent verification gate for new or changed agent skills and rules: coexistence check, non-author verification, per-item approval.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Review this proposed skill change independently and grade the evidence.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
