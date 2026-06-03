# Fix lỗi không điều chỉnh được độ sáng màn hình — Getac S410 trên Ubuntu 20.04

## Triệu chứng

- Không điều chỉnh được độ sáng qua phím Fn hoặc thanh trượt trong Settings
- Lệnh `ls /sys/class/backlight/` trả về **trống rỗng**
- GPU: Intel Arc/Xe (device ID `a720` hoặc tương tự)
- Kernel mặc định: `5.15.x`

---

## Nguyên nhân

GPU **Intel Arc A720M** (thế hệ Alchemist) yêu cầu kernel **6.x trở lên** để hỗ trợ backlight control. Kernel 5.15 đi kèm Ubuntu 20.04 quá cũ, không nhận được backlight controller.

Có thể xác nhận bằng lệnh:
```bash
lspci | grep -i vga
# Kết quả: Intel Corporation Device a720
ls /sys/class/backlight/
# Kết quả: trống
```

---

## Giải pháp: Nâng kernel lên 6.8.x

### Bước 1 — Tải script cài kernel mainline

```bash
wget https://raw.githubusercontent.com/pimlie/ubuntu-mainline-kernel.sh/master/ubuntu-mainline-kernel.sh
chmod +x ubuntu-mainline-kernel.sh
```

### Bước 2 — Tải file .deb của kernel 6.8.12

```bash
mkdir ~/kernel68 && cd ~/kernel68

wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v6.8.12/amd64/linux-headers-6.8.12-060812_6.8.12-060812.202501300202_all.deb
wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v6.8.12/amd64/linux-headers-6.8.12-060812-generic_6.8.12-060812.202501300202_amd64.deb
wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v6.8.12/amd64/linux-image-unsigned-6.8.12-060812-generic_6.8.12-060812.202501300202_amd64.deb
wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v6.8.12/amd64/linux-modules-6.8.12-060812-generic_6.8.12-060812.202501300202_amd64.deb
```

### Bước 3 — Cài kernel

```bash
sudo dpkg -i *.deb
```

> ⚠️ Lỗi DKMS liên quan NVIDIA driver trong quá trình cài là **bình thường**, không ảnh hưởng đến việc boot.

### Bước 4 — Reboot và chọn kernel mới

Reboot máy, giữ **Shift** khi khởi động để vào GRUB menu:

```
Advanced options for Ubuntu
  → Ubuntu, with Linux 6.8.12-060812-generic
```

### Bước 5 — Kiểm tra

```bash
uname -r
# Kết quả mong đợi: 6.8.12-060812-generic

ls /sys/class/backlight/
# Kết quả mong đợi: intel_backlight (hoặc tương tự)
```

Nếu có kết quả trong `/sys/class/backlight/` → độ sáng đã hoạt động bình thường.

---

## Lưu ý

- Gói `linux-generic-hwe-20.04` trên Ubuntu 20.04 **chỉ cài kernel 5.15**, không đủ cho Intel Arc.
- Nếu muốn kernel 6.x tự động boot mà không cần chọn GRUB mỗi lần, kiểm tra `/etc/default/grub` và đảm bảo `GRUB_DEFAULT=0` (chọn kernel mới nhất).
- Các tham số GRUB như `acpi_backlight=vendor`, `i915.enable_dpcd_backlight=3` **không có tác dụng** nếu kernel quá cũ.s