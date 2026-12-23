# AnsibleRunner

用 Python 程式直接呼叫 Ansible：對一批主機下指令（Ad-hoc），或執行 Playbook，並把每台主機的結果收成 dict。

- **動態 Inventory**：主機清單直接傳 Python list（IP、port、帳號、密碼或私鑰、群組、變數），不用寫 inventory 檔。
- **Ad-hoc 指令**：`CommandRunner.execute('ls')` 對所有主機跑 shell，收集每台的 stdout、stderr、rc、執行時間。
- **Playbook**：`PlayBookRunner` 跑指定的 yml，可以把參數當 extra vars 傳進去。
- **結果分類**：自訂 callback，把結果分成成功、失敗、連不上、略過四類，方便存資料庫或推到前端。

改寫自 [JumpServer](https://github.com/jumpserver/jumpserver) 的 Ansible 執行模組，只保留執行與收結果的部分。

技術：Python 3、Ansible 2.8（Python API：`TaskQueueManager`、`PlaybookExecutor`、`InventoryManager`）。

---

## 快速開始

```bash
pip install ansible==2.8.4
git clone https://github.com/Maliaotw/AnsibleRunner.git
cd AnsibleRunner/ansiblerunner   # runner.py 用相對路徑 import，要在這個目錄裡執行
```

### 對多台主機下指令

```python
from runner import CommandRunner

hosts = [
    {"hostname": "web1", "ip": "192.168.33.101", "port": 22,
     "username": "root", "private_key": "/home/me/.ssh/id_rsa"},
    {"hostname": "web2", "ip": "192.168.33.102", "port": 22,
     "username": "root", "password": "密碼"},
]

result = CommandRunner(inventory=hosts).execute("uptime", pattern="all")
result.results_command   # 每台主機的 stdout、stderr、rc、delta
result.results_raw       # 依 ok / failed / unreachable 分類的原始結果
```

不給 `inventory` 時會在本機（localhost）執行。

### 執行 Playbook

```python
from runner import PlayBookRunner

# 本機執行，options 會當成 Playbook 的 extra vars
runner = PlayBookRunner(hostname="localhost", path="../yml/test2.yml", options={"cmd": "ls"})
runner.run()

# 指定一台遠端主機（Playbook 的 hosts 要寫 web1 或 all）
runner = PlayBookRunner(
    hostname="web1",
    path="site.yml",
    inventory={"ip": "192.168.33.101", "port": 22, "username": "root", "password": "密碼"},
)
runner.run()
```

### Callback 事件

| 事件 | 說明 |
| --- | --- |
| `v2_playbook_on_play_start` | 任務開始 |
| `v2_runner_on_ok` | 任務成功 |
| `v2_runner_on_failed` | 任務失敗 |
| `v2_runner_on_unreachable` | 連不上主機 |

---

## 專案結構

```
ansiblerunner/
  runner.py       AdHocRunner、CommandRunner、PlayBookRunner
  inventory.py    BaseHost、BaseInventory：用 Python list 動態產生 Inventory
  callback.py     收集結果的 callback（Ad-hoc、指令、Playbook）
  option.py       Playbook 執行選項與 extra vars
  exceptions.py   AnsibleError
  test_*.py       unittest 範例（需要能連到的測試主機）
yml/              範例 Playbook
```

## 狀態

2019 年寫的版本。

- 只支援 Ansible 2.8：用到 `ansible.context.CLIARGS` 等內部 API，新版 Ansible 結構不同。
- 沒有 `setup.py`，不能 `pip install`，要在 `ansiblerunner/` 目錄內 import。
- `PlayBookRunner` 一次只能指定一台遠端主機；多台請用 `CommandRunner` 或自己建 `BaseInventory`。
