# KidSafe – bản phát hành

Repo này chỉ chứa **bộ cài KidSafe**. Tải ở mục [Releases](../../releases/latest).

| Máy | File |
|---|---|
| Windows 10/11 (64-bit) | `KidSafe-Setup.exe` |
| Mac chip Apple (M1, M2, M3…) | `KidSafe-macOS-arm64.dmg` |
| Mac chip Intel | `KidSafe-macOS-x86_64.dmg` |

## ⚠️ Mac báo “… chưa được mở” / “Apple không thể xác minh…” khi cài lần đầu

Bình thường thôi: KidSafe chưa mua chứng nhận của Apple. Không cần Terminal, làm thế này:

1. Bấm **Xong** (đừng bấm “Chuyển vào Thùng rác”).
2. Bấm menu Apple (góc trái trên cùng) → **Cài đặt hệ thống** → **Quyền riêng tư & Bảo mật**.
3. Cuộn xuống **dưới cùng**, phần **Bảo mật**: thấy dòng *“… Cài đặt KidSafe.pkg” đã bị chặn…* → bấm **Vẫn mở**.
4. Nhập mật khẩu máy (hoặc Touch ID) → bấm **Mở**. Trình cài đặt KidSafe hiện ra.

Nút “Vẫn mở” chỉ hiện khoảng 1 giờ sau khi bị chặn; không thấy thì bấm đúp lại file cài rồi làm lại từ bước 1.
**Windows** báo “Windows đã bảo vệ PC của bạn”: bấm **Thông tin thêm** → **Vẫn chạy**.

Trong bộ cài Mac có file *Hướng dẫn cài đặt* (có hình minh hoạ), Windows có ở menu Start.

KidSafe đã cài trên máy sẽ tự kiểm tra repo này và báo khi có bản mới.
