# PD2148 ROM 构建可行性探针

这是给 iQOO Z5（PD2148 / SM7325 / yupik）做 ROM 级适配前的一步**零成本验证**：用 GitHub Actions 免费 runner
跑一次磁盘腾挪 + AOSP 浅同步，用实测数字回答一个问题——**免费 runner 到底能不能承担整包构建**。

不涉及设备、不需要拆机、不动任何分区。

## 一、怎么用

1. 新建仓库（建议 **public**，公开仓库的 Actions 分钟数不计费；private 每月 2000 分钟，一次探针约 40–60 分钟）。
2. 把本目录的内容整体推到仓库根目录，保持 `.github/workflows/capacity-probe.yml` 的路径不变。
3. 到仓库 **Actions → capacity-probe → Run workflow**，参数保持默认即可（`android-14.0.0_r1` / 40 分钟 / 4 并发）。
4. 跑完后在 **Artifacts → probe-report** 下载 `report.txt`。

## 二、report.txt 里看什么

| 字段 | 含义 | 参考值 |
| --- | --- | --- |
| `df -h /`（初始） | 腾空间后的可用磁盘 | 通常 60–75 GB |
| `cores` / `free -g` | runner 规格 | 4 核 / 16 GB |
| `du -sh .` | 浅同步 40 分钟后源码占用的空间 | 30–50 GB 属正常 |
| `sync_exit` | `0` = 同步完成；`124` = 被 40 分钟超时截断 | —— |
| `剩余可用` + `结论` | 脚本按阈值自动给的判断 | 见下 |

判定阈值（脚本内置）：

- **≥ 45 GB 剩余**：空间勉强够单机型 `out`，但必须禁用 ccache 或改用分批构建；
- **25–45 GB**：只够继续同步和编译内核，不够整包；
- **< 25 GB**：免费 runner 判死，整包构建需要付费 larger runner 或云主机。

## 三、已知硬约束（不要靠调 workflow 绕过）

| 约束 | 实际值 | 影响 |
| --- | --- | --- |
| 单作业时长 | 6 小时硬上限 | 4 核编 LineageOS/AOSP 整包通常 4–6 小时以上 |
| 磁盘 | 镜像自带约 14 GB 空闲，腾挪后 60–75 GB | 源码 + 单机型 out 需要 100–130 GB |
| 内存 | 16 GB | `soong`/`clang` 并发一高就 OOM，需 `-j2` 级别 |
| `actions/cache` | 单仓库 10 GB | 装不下 AOSP 的 ccache（通常 20 GB+） |
| 私有仓库额度 | 2000 分钟/月 | 探针 + blobs 提取可跑十余次，整包构建不够 |

## 四、跑完之后的两条分支

**A. 剩余空间 ≥ 45 GB（说明有戏）**
下一步做 `extract-blobs` 工作流：把本机备份的 `vendor_b.img`、`odm_b.img`、`system_ext` 等传给 runner，
跑 `extract-files.py` 生成 device tree 的 `vendor/*.mk` 与 `proprietary/` 目录（产物几十 MB）。
注意：`vendor_b` 是 **erofs**，提取脚本需要 erofs 支持（`erofs-utils`），不是默认 ext4 路径。

**B. 剩余空间 < 25 GB（判死）**
整包构建改用云主机（8 核 32 GB + 200 GB SSD，按小时计费）或 GitHub 付费 larger runner。
GitHub Actions 仍可用于：内核编译、blobs 提取、device tree 静态检查。

## 五、附：本机需要先准备好的东西（不在本 workflow 内）

- `E:\deepseek\iqooz5_backup\` 里的原厂镜像（`vendor_b.img`、`odm_b.img`、`vendor_boot_b.img` 等）；
- 本机 `vendor_b`/`odm_b` 的 md5 记录（用于校验提取结果）；
- 同平台（SM7325/yupik）机型的 device tree 参考（如 vivo Y77/Y76、iQOO Z6 的社区仓库）。

> 提醒：`vendor_b` 为 erofs，`system_b` 为 ext4（GSI 场景下），两者处理工具链不同，不要在脚本里混用 `mount -t ext4`。