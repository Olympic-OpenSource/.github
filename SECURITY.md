<!-- SPDX-License-Identifier: Apache-2.0 -->
# Chính sách Bảo mật (Security Policy)

## Phiên bản được hỗ trợ
| Phiên bản | Hỗ trợ vá bảo mật |
| :--- | :---: |
| `v1.1.x` (`dev`) | Có |
| `v1.0.0` (`main`) | Có |

## Quy trình báo cáo lỗ hổng bảo mật
Nếu bạn phát hiện lỗ hổng bảo mật liên quan đến:
- Rò rỉ mật khẩu, API key hoặc khóa bí mật;
- Vượt quyền RBAC, lỗ hổng PostgreSQL Row-Level Security (RLS) hoặc bypass APISIX/Keycloak OIDC;
- Khả năng giả mạo sổ cái kiểm toán bất biến `asset_audit_trail` (SHA-256 chain);

**Vui lòng KHÔNG mở GitHub Issue công khai.** Hãy gửi báo cáo riêng qua tính năng **GitHub Security Advisories** (`Security -> Report a vulnerability`) trên kho lưu trữ tương ứng. Đội ngũ duy trì cam kết xác nhận trong vòng **48 giờ** và phát hành bản vá trong **7 ngày**.
