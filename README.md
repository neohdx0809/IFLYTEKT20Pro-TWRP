# TWRP for iFlytek AI Learning Tablet T20 Pro (RK3588S)

科大讯飞 AI 学习机 T20 Pro（瑞芯微 RK3588S）的 TWRP Recovery 设备树与编译工程。

## 设备信息

| 项目 | 规格 |
| :--- | :--- |
| 品牌 | iFLYTEK（科大讯飞） |
| 型号 | T20 Pro |
| 代号 | ctg3 |
| SoC | Rockchip RK3588S |
| 板卡设备树 | `rk3588s-tablet-ctg30-ssd-v11.dts` |
| 内核 | Linux 5.10.66（Android Common Kernel） |
| Android | 12L（SDK 32，`SQ3A.220605.009.B1`） |
| 屏幕 | 2560×1600（landscape） |
| 存储 | eMMC + SSD，super 动态分区 |
| 数据分区 | f2fs |

## 目录结构

```
├── .github/workflows/build.yml   # GitHub Actions 编译工作流
├── BoardConfig.mk                # 板级编译配置
├── ctg3.mk                       # 产品 makefile
├── recovery.fstab                # TWRP 分区挂载表
├── prebuilt/                     # 从原厂 recovery.img 提取的内核/设备树
│   ├── kernel                    #   Image（ARM64，未压缩）
│   ├── dtb.img                   #   多 DTB（v10 + v11）
│   ├── dtbo.img                  #   recovery dtbo
│   └── resource.img              #   Rockchip resource（备用）
└── recovery/root/                # recovery init 脚本
```

## 使用 GitHub Actions 编译

1. 进入本仓库 **Actions** 页面。
2. 选择 **Build TWRP** 工作流。
3. 点击 **Run workflow**，选择 `main` 分支后运行。
4. 编译完成后，在运行结果页面的 **Artifacts** 下载 `twrp-recovery-ctg3`（内含 `recovery.img`）。

## 本地编译

```bash
mkdir twrp && cd twrp
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags

# 放入设备树
git clone https://github.com/neohdx0809/IFLYTEKT20Pro-TWRP.git device/iflytek/ctg3

source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true
lunch ctg3-eng
make recoveryimage -j$(nproc --all)
# 产物: out/target/product/ctg3/recovery.img
```

## 刷入方法（谨慎操作）

设备为 RK3588S，可通过以下任一方式刷入 `recovery` 分区：

- **fastboot**：`fastboot flash recovery recovery.img`
- **RKDevTool / upgrade_tool**（Loader 模式）：勾选 `recovery` 分区烧写。
- **root 后 dd**：`dd if=recovery.img of=/dev/block/by-name/recovery`

> ⚠️ 刷机有风险，操作前请务必备份原厂 `recovery` 分区（已附原厂镜像）。若开机验证/avb 校验开启，可能需要先关闭 vbmeta 校验或使用解锁的 bootloader。

## 致谢

- [TeamWin / TWRP](https://github.com/TeamWin/android_bootable_recovery)
- [minimal-manifest-twrp](https://github.com/minimal-manifest-twrp)
- [KawaiiSparkle/android_iflytek_T20Pro](https://github.com/KawaiiSparkle/android_iflytek_T20Pro)（同机型设备树参考）
- [kinguser981/TWRP-Recovery-Builder-2024](https://github.com/kinguser981/TWRP-Recovery-Builder-2024)（Actions 编译流程参考）
