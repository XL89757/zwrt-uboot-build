# zwrt-uboot-build

基于 [fxfall/zwrt-uboot](https://github.com/fxfall/zwrt-uboot)（U-Boot 2026.10，GPL-2.0+）的 **ZWRT 链式引导 U-Boot 云端编译仓库**，通过 GitHub Actions 一键产出以下机型的最新 `.uimg` 与零依赖单文件安装器：

| 机型 | boards 标识 | SoC | 引导分区布局 | 网口架构 |
| --- | --- | --- | --- | --- |
| ZTE G7615V1 | `g7615` | ZX279132 | 3 MiB (`3m`) | SPI-NAND + 直连 XMAC1 `MDIO0 RTL8221B@1` 2.5G |
| ZTE G7615V2 | `g7615v2` | ZX279133 | 3 MiB (`3m`) | SPI-NAND + `ZX279201` 交换 + 2.5G |
| ZTE F7005TV3 | `f7005tv3` | ZX279133 | 3 MiB (`3m`) | SPI-NAND + 直连 2.5G XMAC0 |
| F7005TV3 只读探针 | `f7005tv3_probe` | ZX279133 | 3 MiB (`3m`) | 同上，**100% 锁死 Flash 写入，开机自动进 WebUI** |

> 原厂 U-Boot（Stage-1 / Stage-2）**一字节不改**。ZWRT U-Boot 以双槽（Slot A + Slot B）形式写入原厂引导分区尾部空闲空间，通过原厂 Env 中的 `run ub_boot` 链式加载；双槽任一损坏会自动回退执行 `ub_orig_bootcmd` 启动原系统，属于「可恢复」的刷写方案。

---

## 一、产物清单

每次构建（push 或手动触发）自动发布一个 Release（标签 `uboot-<run>-<attempt>`），包含：

| 文件 | 说明 |
| --- | --- |
| `<board>-<soc>-uboot2026.10-<commit>.uimg` | 256 KiB 内独立可启动镜像（入口 `0x81000000`），用于 **TTL 串口 TFTP 纯内存试跑** 或 WebUI 双槽更新 |
| `<board>-<soc>-uboot2026.10-<commit>.sym` | 对应符号表，便于调试 / 分析崩溃地址 |
| `zwrt-uboot-install-<board>` | 静态链接 ARM64 单文件安装器（内嵌 `.uimg`，零外部依赖），负责体检、双槽写入、Env 链式配置、卸载与回滚 |
| `SHA256SUMS` | 全部产物的 SHA-256 校验清单 |

本次 Release 中应包含 4 个 `.uimg`（g7615 / g7615v2 / f7005tv3 / f7005tv3_probe）、4 个 `.sym`、4 个安装器与 `SHA256SUMS`。下载后请先校验：

```sh
sha256sum -c SHA256SUMS
```

> 若在 Windows 上，可用 `certutil -hashfile <文件> SHA256` 对照 `SHA256SUMS` 中的值。

---

## 二、如何生成 / 重新编译

### 1. 自动触发
向 `main` 分支推送任意提交（包括本 README）即自动编译全部机型并发布 Release。

### 2. 手动触发（可筛选机型 / 指定上游提交）
仓库页面 **Actions → 编译 ZWRT U-Boot → Run workflow**：

- `boards`：默认 `g7615 g7615v2 f7005tv3 f7005tv3_probe`，可只填其中一个单独编译；
- `uboot_ref`：上游 `fxfall/zwrt-uboot` 的分支、Tag 或 commit，默认 `main`。

也可用 API 触发：

```sh
curl -X POST -H "Authorization: Bearer <你的GitHub Token>" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/XL89757/zwrt-uboot-build/actions/workflows/build.yml/dispatches \
  -d '{"ref":"main","inputs":{"boards":"g7615 g7615v2 f7005tv3 f7005tv3_probe","uboot_ref":"main"}}'
```

Workflow 逻辑（见 `.github/workflows/build.yml`）：
1. 安装 `aarch64-linux-gnu-` 交叉工具链、`dtc`、`libssl-dev` 等；
2. 拉取上游源码，调用 `tools/zwrt_zte/build_all_zwrt_zte.sh` 按 `BOARDS_FILTER` 编译生成 `.uimg`；
3. 调用 `tools/zwrt_zte/build_installer.sh` 为每个 `.uimg` 打包单文件安装器；
4. 生成 `SHA256SUMS` 并通过 `softprops/action-gh-release` 发布 Release。

---

## 三、ZWRT U-Boot 使用说明

### 0. 安全前提（刷前必读）

1. **先备份**：在设备的原厂系统 / 当前系统内导出引导分区留底：
   ```sh
   cat /proc/mtd
   dd if=/dev/mtd0 of=/tmp/mtd0_boot_backup.bin
   [ -e /sys/firmware/fdt ] && cp /sys/firmware/fdt /tmp/stock_fdt.dtb
   ```
   或用安装器 `--flash` 时自动生成的 `/tmp/zwrt-boot-backup-*.bin`（**务必 scp 拉回电脑保存**）。
2. **验证状态**：
   - `f7005tv3`：已在本仓库维护者的 F7005TV3 真机完成「TTL 纯内存试跑 → 双槽 + Env 写入 → 冷启动链式引导」全流程验证（2026-12-23，上游 `dbec010`）。
   - `g7615` / `g7615v2`：**仅完成编译与宿主仿真，尚无本仓库真机验证记录**，务必先做第四节的 TTL 纯内存试跑再持久化写入。
3. **TTL 接线**：3.3V USB-TTL（严禁 5V），只接 `GND / TX / RX` 三线，**不要接 VCC**；串口参数 `115200 8N1`，无流控。
4. **网线**：电脑网线接设备任一 LAN 口；纯内存试跑时电脑设为静态 IP `192.168.1.100/24`，并准备好 TFTP 服务器（如 `tftpd64`）。

### 1. 方式一：TTL 纯内存试跑（0 字节写 Flash，强烈推荐首测）

断电重启，TTL 串口连续敲回车 / 空格打断原厂 U-Boot 倒计时，进入原厂 `=>` 提示符后：

```text
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.100

# .uimg 入口为 0x81000000，必须下载到 0x89200000 避免自覆盖
tftpboot 0x89200000 f7005tv3-zx279133-uboot2026.10-gdbec010.uimg

bootm start 0x89200000
bootm loados
dcache flush
icache flush
```

随后按目的三选一：

| 模式 | 命令（新版原厂 V3.0.6+） | 旧版 V2.0.x 替代 | 用途 |
| --- | --- | --- | --- |
| A 直进 WebUI 恢复模式 | `bootm go httpd` | `go 81000000 httpd` | 测网口 / DHCP / WebUI / Telnet |
| B 模拟正常开机链式流程 | `bootm go wps` | `go 81000000 wps` | 测 5 秒窗口、按键拦截、自动引导系统 |
| C 直进 U-Boot 命令行 | `bootm go` | `go 81000000` | 测 Flash 识别、手工命令 |

**验收清单**：
- 串口打印 `f7005tv3 ZX279133 (2026.10-<commit>, EL3, mode=...)` 横幅、SPI-NAND 型号容量、PSCI Stage-2 `VERIFIED`、写栅栏区间；
- lan 口 Link Up，电脑能 DHCP 获取 `192.168.x.x` 或手动设同网段，浏览器可打开 `http://192.168.1.1`；
- 试跑结束 `reset` 重启即完全恢复原厂（Flash 未被写入）。

> 只读探针版 `f7005tv3_probe` 物理锁死写入并开机自动进入 WebUI，适合上电摸底；测完同样 `reset` 即可。

### 2. 方式二：单文件安装器持久化刷入

把与机型匹配的 `zwrt-uboot-install-<board>` 传入设备 `/tmp`（安装器内置防错板校验，按 DTS `compatible` 与 SoC 核对，刷错机型会被拒绝）：

```sh
scp zwrt-uboot-install-f7005tv3 root@192.168.1.1:/tmp/
ssh root@192.168.1.1
chmod +x /tmp/zwrt-uboot-install-f7005tv3

# 1) 只读体检（0 写入）：检查布局、坏块、Stage-2 边界、Env CRC32、双槽空闲区
/tmp/zwrt-uboot-install-f7005tv3 --check

# 2) 正式刷入：写序为 Slot B → Slot A → Env，全程写栅栏保护原厂 Stage-1/2，写完读回逐字节比对
/tmp/zwrt-uboot-install-f7005tv3 --flash

# 3) 把自动备份拉回电脑留底（救砖用）
scp root@192.168.1.1:/tmp/zwrt-boot-backup-*.bin ./
```

> **若设备当前是 ZWRT/OpenWrt 系统且 DTS 把引导分区设为只读**：需先 `insmod mtd-rw i_want_a_brick=1`（安装 `kmod-mtd-rw` 或匹配内核的模块），刷完 `rmmod mtd-rw`。若无法加载该模块（如定制内核版本不匹配），可按第五节「先内存启动 → WebUI 更新双槽 → 原厂 U-Boot 写入 Env」的方式完成，无需解锁 mtd0。

#### 安装器参数速查

| 参数 | 作用 |
| --- | --- |
| `--check` | 默认动作，只读体检，不写 Flash |
| `--flash` | 一键安装 / 幂等升级（自动跳过未变化块，减少磨损） |
| `--flash --ip 192.168.10.1` | 自定义 U-Boot 恢复界面 IP（`192.168.<0..254>.1`） |
| `--flash --backup /tmp/orig.bin --reboot` | 指定备份路径，100% 校验通过后自动重启 |
| `--uninstall` | 卸载：还原 `ub_orig_bootcmd`，Slot A/B 擦回 `0xFF` |
| `--rollback /tmp/orig.bin` | 按备份回滚 Slot A/B 与 Env（不碰 Stage-1/2） |
| `--export-uimg /tmp/u.uimg` | 从安装器抽出 `.uimg`（只读分区亦可用） |
| `--export-stitched /tmp/boot.bin` | 离线导出完整 3 MiB 缝合镜像（含 Env 链式配置） |
| `--mtd /dev/mtd0` | 手动指定 MTD 设备 |

### 3. 刷好后如何进入恢复界面（WebUI / Telnet）

正常冷启动后，链路为：

```text
原厂 U-Boot 2021.01（一阶段，未改动）
   └─ run ub_boot → 读取 Slot A/B 的 ZWRT U-Boot 2026.10（EL3）
        ├─ 5 秒 LOS 红灯规律闪烁窗口 ──► 进入恢复模式（httpd + DHCP + DNS + Telnet）
        └─ 无操作 ──► 自动引导 OpenWrt / ZWRT 系统
```

触发恢复模式的方式（任选其一）：
1. **按键**：开机看到 LOS 红灯 250ms 周期闪烁的 5 秒内，轻按机身 `Reset` / `WPS` / `WLAN` 任一键，灯转为 80ms 急闪即松手；
2. **网络拦截**：5 秒窗口内接 LAN 线时，U-Boot 监听 UDP `:37541`，发送拦截包即可，无需按机身键；
3. **TTL 串口**：窗口内按回车 / 空格进 WebUI Failsafe，按 `Ctrl-C` 进 U-Boot 命令行；
4. **Warm-Cookie**：Linux 下向保留物理地址写入 `"SYZH"` 后 `reboot` 直进 WebUI（ZX279133 `0x8f9fff80`）；
5. **只读探针版**：开机无条件自动进入 WebUI。

进入后电脑网线直连任意 LAN 口，DHCP 自动分配地址，浏览器访问 `http://192.168.1.1`（或 `http://failsafe.lan`）。若没拿到 DHCP，手动设静态 IP 如 `192.168.1.2/24`。

**WebUI / 恢复模式功能**：
- 上传 `sysupgrade` / `kernel` / `ubi` 固件刷写（受写栅栏保护，不可覆写原厂只读分区）；
- 上传 `.uimg` 更新 U-Boot 双槽（Slot A/B，本仓库产物即为此格式）；
- 自定义分区表（`G76P`/`ZWPT` 配置池，断电原子切换）；
- `telnet 192.168.1.1` 进入命令行维护；串口命令：`httpd`（启恢复服务）、`zwrtboot auto`（标准 5 秒窗口+自动引导）、`zwrtip <ip>`（修改恢复 IP）、`zwrtled`、`reset`。

### 4. 升级 / 更换 U-Boot

- **已能进系统时**：重新执行新版安装器 `--flash`（幂等，只改写变化的块），或 `--uninstall` 后再 `--flash`；
- **只能进恢复模式时**：在 WebUI 的「更新 U-Boot」处上传新的 `<board>-...uimg`，选择「双槽 B+A」写入（写栅栏保证原厂 Stage-1/2 不动）；写入后重启即可由新双槽链式加载；
- **纯内存临时运行新版**：按第 1 节 TFTP 加载，不落盘。

### 5. 救砖与恢复原厂

因为原厂 Stage-1/Stage-2 从未被改写，且 `ub_orig_bootcmd` 保留了原厂启动命令：

- **系统进不去但能进 ZWRT U-Boot**：进 WebUI（第 3 节第 1~3 种方式）上传固件重刷系统，或用 Telnet / 串口执行命令排查；
- **连 ZWRT U-Boot 也进不去**：TTL 打断**原厂** U-Boot 倒计时，出现在原厂 `=>` 后：
  ```text
  printenv ub_orig_bootcmd        # 查看刷机前保存的原厂启动命令
  run ub_orig_bootcmd             # 不改 Flash，单次直接启动原系统
  ```
  进入系统后执行 `/tmp/zwrt-uboot-install-<board> --uninstall`（或 `--rollback /tmp/zwrt-boot-backup-*.bin`）即可彻底还原；
- **原厂 U-Boot 下手动还原 Env**：`setenv bootcmd "${ub_orig_bootcmd}"` → `printenv bootcmd` 核对无误 → `saveenv` → `reset`；
- **终极兜底**：用刷前备份的 `mtd0_boot.bin` 在原厂 U-Boot 下通过 TFTP + `mtd erase/write` 写回；或只写回原厂 Env 扇区（`3m` 布局：Flash `0x280000`，长度 `0x20000`）。

### 6. 已知注意事项

- 原厂 U-Boot 的 `tftpboot` 下载地址必须是 `0x89200000`，不要用 `0x81000000`（会与 `.uimg` 入口自覆盖）；
- 原厂 U-Boot 写 Flash 命令为 `mtd erase <part> <off> <len>` / `mtd write <part> <addr> <off> <len>`，写 Env 只操作 `0x280000 + 0x20000` 区间，切勿触碰 `[0x000000, 0x1c0000)`；
- 部分机器网口刚启动时链路协商较慢（lan 口掉线重连），刷机/试跑时如 TFTP 超时等待几秒重试；
- 安装器的 `--check` 若提示 `REFUSED mtd1 slot write`，说明实际布局/Env 与标准 `3m` 不符，安全门禁已拦截，请先导出 `mtd0` 核查，不要强行绕过。

---

## 四、目录与维护

```text
.github/workflows/build.yml   # 云端编译 + 打包安装器 + 发布 Release
README.md                     # 本说明
```

- 上游项目：<https://github.com/fxfall/zwrt-uboot>（GPL-2.0+）
- 产物仅由上游开源代码编译，不含任何闭源微码；刷机风险与后果由操作者自行承担，请务必先备份、先做纯内存试跑。
