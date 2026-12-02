# Xiaomi SM8450 / SM8475 Unified Recovery Device Tree (Kernel 6.6)

Unified OrangeFox / TWRP device tree hỗ trợ:
- **mayfly** (Xiaomi 12S)
- **cupid** (Xiaomi 12)
- **zeus** (Xiaomi 12 Pro)
- **unicorn** (Xiaomi 12S Pro)

Linux Kernel 6.6 (GKI) + Vendor DLKM.

## Yêu cầu phụ thuộc
- `hardware/qcom-caf/bootctrl` (LineageOS lineage-21.0-caf)

## Cài đặt cấu trúc thư mục

Thư mục gốc của device tree là `device/xiaomi/sm8450-common`. Tạo symlink cho cả 4 thiết bị:

```sh
cd device/xiaomi

# Tạo symlink cho từng thiết bị trỏ về sm8450-common:
ln -s sm8450-common mayfly
ln -s sm8450-common cupid
ln -s sm8450-common zeus
ln -s sm8450-common unicorn
```

## Cách build

```sh
source build/envsetup.sh

# Chọn thiết bị cần build:
lunch twrp_mayfly-eng    # Xiaomi 12S
lunch twrp_cupid-eng     # Xiaomi 12
lunch twrp_zeus-eng      # Xiaomi 12 Pro
lunch twrp_unicorn-eng   # Xiaomi 12S Pro

# Tiến hành build:
mka recoveryimage -j$(nproc)
```

## Cấu hình module & phần cứng
- Toàn bộ 261 recovery module Kernel 6.6 nằm tại `prebuilt/kernel-6.6/modules/`.
- Firmware cảm ứng STMicroelectronics (`fts_touch_spi.ko`) tách riêng theo thiết bị trong `prebuilt/<device>/vendor/firmware/`:
  - `mayfly`: `st_fts_l3s.ftb` (+ `st_fts_l3s_thp.ftb`)
  - `cupid`: `st_fts_l3.ftb` (+ `st_fts_l3_thp.ftb`)
  - `zeus`: `st_fts_l1.ftb`
  - `unicorn`: `st_fts_l1.ftb`
- `BoardConfig.mk` tự động phát hiện `DEVICE_PATH` và cấu hình hiển thị / độ sáng theo từng máy:
  - Tỷ lệ 20:9 chung `OF_SCREEN_H := 2400` cho cả 4 máy (`OF_STATUS_H := 108` cho `mayfly`/`cupid`, `102` cho `zeus`/`unicorn`).
  - Độ sáng tối đa `TW_MAX_BRIGHTNESS`: `4095` (`mayfly`/`cupid`), `8191` (`zeus`), `2047` (`unicorn`).
