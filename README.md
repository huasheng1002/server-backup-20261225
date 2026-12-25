# 服务器项目完整备份（2026-12-25）

备份位置：`C:\Users\CL\backup\2026-12-25\`

## 目录内容

| 路径 | 内容 |
|---|---|
| `server-files/` | 从服务器 `192.168.0.115` 拉回并解压的代码/配置/状态 |
| `server-backup-20261225.tar.gz` | 上述 server-files 的压缩归档（可整包带走） |
| `samba/linux-share/` | `\\192.168.0.115\linux-share` 共享全部内容（sfx-outbox / sfx-processed / netdisk / sfx-suffix / sfx-清单 等） |
| `samba/panctl/` | `\\192.168.0.115\panctl` 共享（项目脚本、inbox/outbox、任务状态） |
| `samba/panctl-logs/` | `panctl-logs` 隐藏共享（panctl.db、日志） |
| `samba/repack/` | `repack` 共享（剩余 inject 等） |
| `windows-local/` | Windows 本地仓库/副本：archive-pipeline（含 .git）、panctl、netdisk-upload |

## server-files 结构

```
server-files/
├── projects/
│   ├── archive-pipeline/     # 融合仓库（repack/repack-legacy/sfxpack/netdisk）
│   ├── panctl/               # 下载调度器（含 import_xlsx.py / repack_upload_xlsx.py / cleanup_downloads.py）
│   ├── sfxpack/              # 线上运行的 sfxpack（含 stub）
│   └── netdisk-upload/       # 早期旧目录
├── config/
│   ├── sfxpack/              # config.json / naming.json / catalog.json
│   ├── panctl/               # config.json（含 OpenList/aria2 密钥）
│   ├── systemd-user/         # sfx*/panctl*/aria2 用户单元
│   ├── baidupcs-download/    # 下载账号 拔火罐9999 的 BaiduPCS-Go 配置
│   ├── baidupcs-upload/      # 上传账号 下水道王八之神 的 BaiduPCS-Go 配置
│   ├── cookie/               # 百度cookie.json / 夸克cookies.json / 迅雷cookies.json
│   ├── netdisk-xlsx/         # 上传清单副本
│   ├── sfx-清单/             # sfxpack 打包台账
│   ├── sfx-suffix/           # 后缀池
│   ├── repack-inject/        # 注入资源（资源说明.txt）
│   ├── repack-pipeline-config.json / input-passwords.txt
│   └── bashrc
└── state/
    ├── netdisk-upload/       # state.json + runs
    └── panctl/               # panctl.db + 日志
```

## 注意

- 备份含 Cookie/凭证（`config/baidupcs-*`、`config/cookie`、`config/panctl/config.json`），请妥善保管。
- 恢复服务器时：代码放回对应目录；`config/sfxpack` → `~/.config/sfxpack`；`config/panctl` → `~/.config/panctl`；`config/systemd-user/*` → `~/.config/systemd/user/`；`config/baidupcs-download/pcs_config.json` → `~/.config/BaiduPCS-Go/pcs_config.json`；`config/baidupcs-upload/pcs_config.json` → `~/.config/baidupcs-upload-home/.config/BaiduPCS-Go/pcs_config.json`；`state/netdisk-upload` → `~/.netdisk-upload`；`state/panctl` → `~/.local/share/panctl`。
- 恢复后执行 `systemctl --user daemon-reload` 并 `enable --now` 相应服务/定时器。
