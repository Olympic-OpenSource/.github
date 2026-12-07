<!-- SPDX-License-Identifier: Apache-2.0 -->
# Hướng dẫn Đóng góp (Contributing Guidelines)

Cảm ơn bạn đã quan tâm và đóng góp cho hệ sinh thái mã nguồn mở **ITAsset & FinOps DX-OS** (`Olympic-OpenSource`).

## 1. Quy trình Git Flow
1. Tạo nhánh mới từ `dev`:
   - Tính năng mới: `feat/<mo-ta-ngan>`
   - Sửa lỗi: `fix/<mo-ta-ngan>`
   - Tài liệu / cấu hình: `docs/<mo-ta-ngan>` hoặc `chore/<mo-ta-ngan>`
2. Sử dụng chuẩn **Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`, `ci:`, `chore:`).
3. Mở Pull Request về nhánh `dev`, liên kết Issue tương ứng (`Closes #<id>`), và đảm bảo toàn bộ GitHub Actions CI đều xanh trước khi merge.

## 2. Yêu cầu Tuân thủ Mã nguồn mở & Bảo mật
- **Giấy phép:** Toàn bộ mã nguồn tự phát triển tuân thủ **Apache License 2.0**. Mọi tệp nguồn/cấu hình mới bắt buộc có header `SPDX-License-Identifier: Apache-2.0` trong 3 dòng đầu tiên.
- **Không lộ Secret:** Tuyệt đối không commit tệp `.env`, JWT thật, hoặc mật khẩu vào Git (CI tự động kiểm tra bằng `Gitleaks`).
- **Thư viện bên thứ ba:** Chỉ sử dụng thư viện có giấy phép tương thích OSI; khi thêm thư viện mới phải ghi rõ vào `THIRD_PARTY_LICENSES.md`.

## 3. Kiểm thử trước khi gửi PR
- **Core:** `bash scripts/check_spdx.sh` và `docker compose config -q`
- **Backend:** `pytest -v`, `ruff check`, `bash scripts/check_spdx.sh`
- **Frontend:** `npm run test`, `npx tsc --noEmit`, `npm run lint`, `npm run build`, `bash scripts/check_spdx.sh`
