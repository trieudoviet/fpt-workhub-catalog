# FPT WorkHub v3.3 — Kho Mẫu Chuẩn & Dự Phòng DR (`catalog.json`)

Thư mục này chứa manifest chính thức (chỉ đọc) của **Kho Mẫu, SOP & FAQ FPTU Quy Nhơn** dùng cho tính năng đồng bộ từ xa (`POST /v1/workhub/library/sync`, `LIB-20/22`).

## 1. Thông số cấu hình `workhub-policy.json` (`D-14`, `D-20`)

- **Kênh chính (GitHub Public Catalog Repo — chỉ đọc, tách riêng khỏi repo mã nguồn Private):**
  ```text
  https://raw.githubusercontent.com/trieudoviet/fpt-workhub-catalog/main/catalog.json
  ```
- **Mã băm toàn vẹn (`expected_catalog_sha256`):** xem trong [SHA256SUMS.txt](SHA256SUMS.txt).
- **Kênh dự phòng (Google Drive Read-only Mirror — đã xác minh khớp SHA-256):**
  ```text
  https://drive.google.com/uc?export=download&id=1G_ki2LxRyw6CLZ3Li_I3F3UlD-d0LsM_
  ```
- **File chính sách mẫu sẵn sàng triển khai:** [workhub-policy.json](workhub-policy.json) (các giá trị mặc định này cũng đã được nhúng sẵn trong ứng dụng để người dùng cuối chỉ cần cài phần mềm là dùng ngay, không phải cấu hình tay).
- **Lưu ý toàn vẹn (`AT-41`):** Bất kỳ sai lệch 1 byte nào giữa tệp tải về (từ GitHub hay Drive) với `expected_catalog_sha256` đều sẽ bị ứng dụng từ chối nạp (`fail-closed`).

## 2. Quy trình cập nhật mẫu mới (chỉ Phòng IT thao tác, trong suốt với người dùng)

1. Sửa/thêm mẫu rồi chạy:
   ```bash
   cd /work/fpt-workhub
   app/.venv/bin/python catalog/build_catalog.py
   ```
   Script sẽ tự cập nhật `catalog/catalog.json`, `catalog/SHA256SUMS.txt` và `catalog/workhub-policy.json`.
2. Commit & push lên GitHub nhánh `main` (URL `raw.githubusercontent.com/.../main/catalog/catalog.json` tự cập nhật trong vài phút).
3. Trên Google Drive, bấm **Manage versions → Upload new version** cho tệp `catalog.json` cũ (giữ nguyên `FILE_ID` `1G_ki2LxRyw6CLZ3Li_I3F3UlD-d0LsM_` nên không phải đổi URL).
4. Nếu có thay đổi nội dung mẫu, cập nhật `DEFAULT_CATALOG_SHA256` (khi build bản mới) hoặc cập nhật `expected_catalog_sha256` trong `workhub-policy.json` (khi không rebuild `.exe`).
