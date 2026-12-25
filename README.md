# scenario-e-epss

Scenario E：EPSS 阻擋（bootstrap@4.3.0）

碩士論文〈以 SBOM 為核心之 CI/CD 管線供應鏈安全管控設計與實證評估〉第四章 §4.2.5 情境測試（實作正確性驗證）用 repository。

- 管線：`.github/workflows/devsecops.yml`（單一 job：SBOM 生成 → 漏洞掃描 → Policy Gate → 證據簽章 → 上傳；另有模擬部署 job）
- 只接受手動觸發（Actions → Run workflow）
- 植入套件：`bootstrap@4.3.0`（CVE-2019-8331），預期判定：BLOCK

本 repository 刻意包含已知漏洞的舊版套件，僅供研究用途，請勿用於正式環境。
