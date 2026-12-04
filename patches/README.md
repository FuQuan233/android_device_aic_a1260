# A1260 的 Android 源码补丁

`series` 每行记录 Android 子仓库、已核对的上游提交和补丁文件。普通 A1260 ROM 构建可在干净的 Android 源码根目录按序应用。

```sh
(
    set -eu
    patch_dir="$PWD/device/aic/a1260/patches"

    while read -r project base patch; do
        if [ "$(git -C "$project" rev-parse HEAD)" != "$base" ]; then
            printf '%s 的补丁基线应为 %s\n' "$project" "$base" >&2
            exit 1
        fi
    done < "$patch_dir/series"

    while read -r project base patch; do
        git -C "$project" apply "$patch_dir/$patch"
    done < "$patch_dir/series"
)
```

补丁覆盖 Soong 内存参数、内核模块检测、Mali 图形与背光、原生 ARM32 的网络程序、Health 定时器、模拟音频端口、蓝牙音频 HAL 实例声明和平台统计权限。

## 与 Z1 共用源码树

已按 Z1 的 `series` 准备源码时，下面两项补齐共用树里的 A1260 专用部分。

```sh
patch_dir="$PWD/device/aic/a1260/patches"
git -C external/drm_hwcomposer apply --include=Android.bp \
    "$patch_dir/drm-hwcomposer-mt6580-utgard.patch"
git -C hardware/interfaces apply "$patch_dir/bluetooth-audio-apex-manifest.patch"
```

TWRP 的固定清单和 Recovery、TWRP vendor、FreeType 补丁保存在 `device/jiabo/z1/patches/`。共用源码树可按 Z1 的构建说明准备这些项目。A1260 的 TWRP 产品配置由 A1260 设备树管理。

## 后续更新

验证涉及 Android 子仓库的改动后，把对应补丁和 `series` 的更新及时提交并推送到设备树。更新前在记录的基线上检查补丁能按序应用，并保留同一子仓库里已有的补丁顺序。
