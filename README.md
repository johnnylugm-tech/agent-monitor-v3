# Agent Monitor v3

> 完整版 AI Agent 監控系統

![Version](https://img.shields.io/badge/version-3.0.0-blue)
![Python](https://img.shields.io/badge/python-3.8+-green)

---

## ✨ 功能特色

| 功能 | 說明 |
|------|------|
| **健康評分** | 0-100 分即時評估 |
| **成本追蹤** | 每日/每週/月度成本 |
| **警報系統** | 即時警報通知 |
| **Failover 監控** | 自動備援狀態追蹤 |
| **journey 追蹤** | Agent 執行路徑記錄 |
| **根因分析** | 問題根因診斷 |
| **日誌搜尋** | 全文日誌檢索 |
| **執行追蹤** | 視覺化執行路徑 |
| **RBAC** | 角色權限控制 |
| **靜音時段** | 時段管理 |
| **SQLite 持久化** | 數據持久化存儲 |

---

## 📦 安裝

```bash
git clone https://github.com/johnnylugm-tech/agent-monitor-v3.git
cd agent-monitor-v3
pip install -r requirements.txt
```

---

## 🚀 使用

```bash
# 啟動監控
python -m monitor_v3.storage

# 日誌搜尋
python -m monitor_v3.log_search

# RBAC 管理
python -m monitor_v3.rbac

# 靜音時段
python -m monitor_v3.silence_scheduler
```

---

## 📁 模組

| 模組 | 功能 |
|------|------|
| `storage.py` | SQLite 持久化 |
| `log_search.py` | 日誌搜尋 |
| `trace_visualizer.py` | 執行追蹤視覺化 |
| `rbac.py` | RBAC 權限控制 |
| `silence_scheduler.py` | 靜音時段管理 |

---

## v2 vs v3

| 功能 | v2 輕量版 | v3 完整版 |
|------|----------|----------|
| 健康評分 | ✅ | ✅ |
| 成本追蹤 | ✅ | ✅ |
| 警報 | ✅ | ✅ |
| 日誌搜尋 | ❌ | ✅ |
| 執行追蹤 | ❌ | ✅ |
| RBAC | ❌ | ✅ |
| 靜音時段 | ❌ | ✅ |
| SQLite | ❌ | ✅ |

---

## License

MIT
