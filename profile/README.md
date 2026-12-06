<!-- SPDX-License-Identifier: Apache-2.0 -->
<div align="center">

<p align="center">
  <span style="background-color: #0f172a; color: #38bdf8; padding: 4px 12px; border-radius: 9999px; font-weight: bold; font-size: 12px; border: 1px solid #1e293b;">
    ITASSET & FINOPS
  </span>
  &nbsp;
  <span style="background-color: #0f172a; color: #22c55e; padding: 4px 12px; border-radius: 9999px; font-weight: bold; font-size: 12px; border: 1px solid #1e293b;">
    OPEN-CORE PLATFORM
  </span>
</p>

# Nền Tảng Quản Trị Tài Sản CNTT & FinOps Mở (ITAsset & FinOps DX-OS)

*"Hạ tầng lõi bất biến — Dập tắt Shadow IT — Tối ưu chi phí Cloud & SaaS bằng Trí tuệ Nhân tạo"*

[![Website](https://img.shields.io/badge/Cổng%20Web-Vercel%20Live-22c55e?logo=vercel)](https://itasset-dxos-frontend-2r9b.vercel.app/)
[![Docs](https://img.shields.io/badge/Tài%20liệu-GitHub%20Pages-0ea5e9?logo=github)](https://olympic-opensource.github.io/itasset-document/)
[![Architecture](https://img.shields.io/badge/Kiến%20trúc-H--P--D--I-3b82f6)](#-kiến-trúc-hệ-thống-h-p-d-i)
[![License](https://img.shields.io/badge/Giấy%20phép-Apache%202.0-blue)](LICENSE)

**Ngôn ngữ:** **Tiếng Việt** | [English](https://olympic-opensource.github.io/itasset-document/)

</div>

---

### Sứ Mệnh
> **Chuẩn hóa hạ tầng lõi chuyển đổi số** • **Chấm dứt thất thoát chi phí Cloud & SaaS** • **Kiểm toán bất biến minh bạch 100%**

- **Cổng Web Trực Tuyến:** [https://itasset-dxos-frontend-2r9b.vercel.app/](https://itasset-dxos-frontend-2r9b.vercel.app/)
- **Tài Liệu Kỹ Thuật Tập Trung:** [https://olympic-opensource.github.io/itasset-document/](https://olympic-opensource.github.io/itasset-document/)

---

## 📖 Về Dự Án

**ITAsset & FinOps DX-OS** (phát triển bởi đội ngũ **Olympic-OpenSource** cho **OLP PMNM 2026**) là hệ sinh thái phần mềm mã nguồn mở kết hợp hạ tầng lõi headless cô lập, cơ chế bảo vệ ngân sách Poka-yoke, sổ cái kiểm toán băm chuỗi SHA-256 và trí tuệ nhân tạo FinOps AI (Qdrant Vector DB + Ollama/Groq LLM) nhằm quản trị trọn vẹn vòng đời tài sản CNTT doanh nghiệp.

### Bối Cảnh & Bài Toán Đặt Ra
Quá trình số hóa hạ tầng và chi tiêu đám mây tại các tổ chức thường đối mặt 4 thách thức lớn:
- **Shadow IT & Tài sản vô chủ (Orphaned):** Nhân sự nghỉ việc hoặc dự án kết thúc để lại tài khoản SSO, máy ảo Cloud và bản quyền SaaS không được thu hồi kịp thời, tạo lỗ hổng bảo mật và gây thất thoát ngân sách định kỳ.
- **Lãng phí điện toán đám mây (Cloud Waste):** Nhiều máy chủ cấu hình lớn chạy nền nhưng mức sử dụng CPU thực tế dưới 5% liên tục (`CPU < 5% trong 14 ngày`), cùng các ghế SaaS trả phí không ghi nhận đăng nhập (`> 30 ngày`) làm đội chi phí từ 20% – 35%.
- **Cấp phát tùy tiện & Thiếu rào chắn ngân sách:** Nhân sự gửi yêu cầu cấu hình tự do, vượt ngân sách phòng ban mà không có cơ chế chặn cứng tự động trước khi phê duyệt.
- **Rủi ro sửa đổi dữ liệu kiểm toán:** Nhật ký kiểm toán lưu trong bảng thông thường có thể bị chỉnh sửa hoặc xóa bởi người có quyền can thiệp CSDL, không đạt tiêu chuẩn chứng minh tính toàn vẹn theo ISO/IEC 27001 và NIST SP 800-53.

### Giải Pháp Của Chúng Tôi
ITAsset & FinOps DX-OS giải quyết triệt để 4 bài toán trên dựa trên 3 trụ cột kiến trúc:
- **Hạ Tầng Lõi Headless (DX-OS Core):** Tách bạch hoàn toàn hạ tầng nền tảng (PostgreSQL 16 RLS fail-closed, Keycloak 25 OIDC PKCE S256, Apache APISIX Gateway, MinIO S3, n8n Event Backbone) khỏi logic nghiệp vụ.
- **Nghiệp Vụ Poka-yoke & FinOps AI Cục Bộ:** Rào chắn ngân sách tự động (chặn request vượt trần ngân sách hoặc quá 4 vCPU / 4096 MB RAM / 14 ngày TTL với mã HTTP 422), kiểm toán SHA-256 bất biến, kết hợp RAG kho quy chế và LLM phân tích tài nguyên nhàn rỗi.
- **Trải Nghiệm Đa Không Gian H-P-D-I:** Cổng giao diện trực quan hóa 4 không gian nghiệp vụ (*Human / Self-service — Process / Governance — Data / Analytics — Intelligence / FinOps AI*), tích hợp bảng điều khiển Metabase BI và trợ lý đối thoại FinOps Assistant.

> **Tuyên bố Mã nguồn mở:** Toàn bộ hệ thống phát hành dưới giấy phép **Apache License 2.0**, khai thác bộ dữ liệu mở chuẩn hóa (*Microsoft Azure Public Dataset v1 CC-BY 4.0*, *Vantage Cloud Pricing MIT*, *Azure Retail Prices API*), bảo đảm **100% tệp tự viết có SPDX Header**, **0 PII** và không bị khóa chặt nhà cung cấp (*Vendor Lock-in*).

---

## 🏛️ Kiến Trúc Hệ Thống (H-P-D-I)

### 1. Thiết Kế Phân Tách 3 Tầng Nghiêm Ngặt

```mermaid
flowchart TB
    subgraph L2["Tầng 2 — Cổng Giao Diện H-P-D-I & BI (itasset-dxos-frontend)"]
        FE["Web Portal React 19 / Vite (:5173 / Nginx :80)\n[H] Self-service | [P] Process | [D] Analytics | [I] FinOps AI"]
        BI["Metabase BI (:3002)\n4 Biểu đồ Phân tích Chi phí & Zombie VM"]
        CHAT["Kênh Phê duyệt & Cảnh báo\nTelegram Bot (n8n Webhook)"]
    end

    subgraph L1["Tầng 1 — Lõi Headless Open-Core (itasset-dxos-core)"]
        APISIX["Apache APISIX Gateway (:9080)\nChặn /internal/* (403) | Rate-limit | OIDC JWKS"]
        KC["Keycloak 25 IAM (:8080)\nRealm: itasset-core | PKCE S256 | 4 Roles"]
        PG["PostgreSQL 16 (:5432)\nFORCE RLS (app_user) | Sổ cái SHA-256 | BI (readonly_user)"]
        MINIO["MinIO S3 (:9000/:9001)\nBuckets: policies, finops-reports"]
        N8N["n8n Event Backbone (:5678)\n01_dxos_event_router | 02_dxos_alert_dispatcher"]
    end

    subgraph L3["Tầng 3 — Nghiệp Vụ, Plugins & Dữ Liệu Mở (itasset-dxos-backend)"]
        BE["FastAPI Domain API (:8000)\nPoka-yoke Limits (422) | Audit Writer | /data/ Open Datasets"]
        P1["Plugin 1: iam-lifecycle (:8001)\nKill-switch Keycloak + Gắn cờ ORPHANED"]
        P2["Plugin 2: infra-provisioner (:8002)\nCấp phát & Thu hồi Docker Container theo TTL"]
        subgraph PROF["Profile cắm nóng: plugin-finops"]
            P3["Plugin 3: finops-ai (:8003)\nTính toán tiết kiệm + Qdrant RAG + Ollama"]
            QDRANT["Qdrant Vector DB (:6333)\nKho quy chế ISO 27001 / FinOps"]
            OLLAMA["Ollama Local LLM (:11434)\nModel: qwen2.5:1.5b"]
        end
    end

    FE -->|"OIDC PKCE S256"| KC
    FE -->|"REST + Bearer JWT"| APISIX
    APISIX -->|"Verify JWKS"| KC
    APISIX -->|"/api/v1/*"| BE
    BI -->|"SQL readonly_user"| PG
    BE -->|"app_user (RLS)"| PG
    BE -->|"S3 API"| MINIO
    BE -->|"Webhook Event"| N8N
    N8N -->|"hr.employee.offboarded"| P1
    N8N -->|"asset.provision.approved"| P2
    N8N -->|"Thẻ Inline Keyboard"| CHAT
    CHAT -->|"Callback /internal/*"| BE
    P1 -->|"Disable & Logout"| KC
    P1 -->|"Internal API"| BE
    P2 -->|"Docker Socket"| BE
    BE -.->|"Hot-plug Profile"| P3
    P3 --> QDRANT
    P3 --> OLLAMA
    P3 --> PG
    2. Điểm Độc Đáo Trong Thiết Kế
Sổ cái kiểm toán chuỗi băm SHA-256 bất biến: Mỗi sự kiện cấp phát, phê duyệt, thu hồi đều tính chuỗi băm prev_hash -> current_hash và serialize qua khóa giao dịch pg_advisory_xact_lock(). Trigger database chặn cứng mọi thao tác UPDATE và DELETE (insufficient_privilege). Kiểm chứng toàn vẹn trực tiếp bằng SQL gốc qua /api/v1/audit/verify.

Cách ly dữ liệu đa tầng RLS Fail-Closed: PostgreSQL kích hoạt FORCE ROW LEVEL SECURITY trên bảng assets và asset_requests cho app_user. Phiên kết nối bắt buộc nạp biến ngữ cảnh app.current_role và app.current_department_id; nếu thiếu biến ngữ cảnh, database mặc định trả về 0 dòng. Metabase BI kết nối qua role readonly_user độc lập chỉ đọc.

Quy chuẩn Poka-yoke & Kill-Switch tức thì: Chặn đứng yêu cầu sandbox vượt quá 4 vCPU, 4096 MB RAM hoặc 14 ngày TTL. Quy trình Offboarding nhân sự khóa Keycloak, hủy mọi phiên đăng nhập OIDC và chuyển toàn bộ tài sản liên quan sang ORPHANED trong vòng dưới 1 phút theo chuẩn ISO/IEC 27001 A.9.2.6.

Trí tuệ nhân tạo FinOps AI cục bộ & Human-in-the-Loop: Phát hiện máy ảo nhàn rỗi (CPU < 5% trong 14 ngày) và tài khoản SaaS > 30 ngày. Tiềm năng tiết kiệm được tính toán bằng logic xác định trên CSDL, trích xuất điều khoản quy chế qua Qdrant Vector DB và chờ cán bộ FinOps bấm xác nhận thu hồi 1 chạm.
ITASSET & FINOPS  •  OPEN-CORE PLATFORM  •  OLP PMNM 2026
Nền Tảng Quản Trị Tài Sản CNTT & FinOps Mở
(ITAsset & FinOps DX-OS)
"Hạ tầng lõi bất biến — Dập tắt Shadow IT — Tối ưu chi phí Cloud & SaaS bằng Trí tuệ Nhân tạo"
Ngôn ngữ: Tiếng Việt | Giấy phép: Apache License 2.0 | Đội ngũ: Olympic-OpenSource

Sứ Mệnh & Liên Kết Hệ Thống
Chuẩn hóa hạ tầng lõi chuyển đổi số • Chấm dứt thất thoát chi phí Cloud & SaaS • Kiểm toán bất biến minh bạch 100%
• Cổng Web Trực Tuyến: https://itasset-dxos-frontend-2r9b.vercel.app/
• Tài Liệu Kỹ Thuật Tập Trung: https://olympic-opensource.github.io/itasset-document/

1. Về Dự Án
ITAsset & FinOps DX-OS (phát triển bởi đội ngũ Olympic-OpenSource cho OLP PMNM 2026) là hệ sinh thái phần mềm mã nguồn mở kết hợp hạ tầng lõi headless cô lập, cơ chế bảo vệ ngân sách Poka-yoke, sổ cái kiểm toán băm chuỗi SHA-256 và trí tuệ nhân tạo FinOps AI (Qdrant Vector DB + Ollama/Groq LLM) nhằm quản trị trọn vẹn vòng đời tài sản CNTT doanh nghiệp.
Bối Cảnh & Bài Toán Đặt Ra
Quá trình số hóa hạ tầng và chi tiêu đám mây tại các tổ chức thường đối mặt 4 thách thức lớn:
•	Shadow IT & Tài sản vô chủ (Orphaned): Nhân sự nghỉ việc hoặc dự án kết thúc để lại tài khoản SSO, máy ảo Cloud và bản quyền SaaS không được thu hồi kịp thời, tạo lỗ hổng bảo mật và gây thất thoát ngân sách định kỳ.
•	Lãng phí điện toán đám mây (Cloud Waste): Nhiều máy chủ cấu hình lớn chạy nền nhưng mức sử dụng CPU thực tế dưới 5% liên tục (CPU < 5% trong 14 ngày), cùng các ghế SaaS trả phí không ghi nhận đăng nhập (> 30 ngày) làm đội chi phí từ 20% – 35%.
•	Cấp phát tùy tiện & Thiếu rào chắn ngân sách: Nhân sự gửi yêu cầu cấu hình tự do, vượt ngân sách phòng ban mà không có cơ chế chặn cứng tự động trước khi phê duyệt.
•	Rủi ro sửa đổi dữ liệu kiểm toán: Nhật ký kiểm toán lưu trong bảng thông thường có thể bị chỉnh sửa hoặc xóa bởi người có quyền can thiệp CSDL, không đạt tiêu chuẩn chứng minh tính toàn vẹn theo ISO/IEC 27001 và NIST SP 800-53.
Giải Pháp Của Chúng Tôi
ITAsset & FinOps DX-OS giải quyết triệt để 4 bài toán trên dựa trên 3 trụ cột kiến trúc:
•	Hạ Tầng Lõi Headless (DX-OS Core): Tách bạch hoàn toàn hạ tầng nền tảng (PostgreSQL 16 RLS fail-closed, Keycloak 25 OIDC PKCE S256, Apache APISIX Gateway, MinIO S3, n8n Event Backbone) khỏi logic nghiệp vụ.
•	Nghiệp Vụ Poka-yoke & FinOps AI Cục Bộ: Rào chắn ngân sách tự động (chặn request vượt trần ngân sách hoặc quá 4 vCPU / 4096 MB RAM / 14 ngày TTL với mã HTTP 422), kiểm toán SHA-256 bất biến, kết hợp RAG kho quy chế và LLM phân tích tài nguyên nhàn rỗi.
•	Trải Nghiệm Đa Không Gian H-P-D-I: Cổng giao diện trực quan hóa 4 không gian nghiệp vụ (Human / Self-service — Process / Governance — Data / Analytics — Intelligence / FinOps AI), tích hợp bảng điều khiển Metabase BI và trợ lý đối thoại FinOps Assistant.
Tuyên bố Mã nguồn mở
Toàn bộ hệ thống phát hành dưới giấy phép Apache License 2.0, khai thác bộ dữ liệu mở chuẩn hóa (Microsoft Azure Public Dataset v1 CC-BY 4.0, Vantage Cloud Pricing MIT, Azure Retail Prices API), bảo đảm 100% tệp tự viết có SPDX Header, 0 PII và không bị khóa chặt nhà cung cấp (Vendor Lock-in).

2. Kiến Trúc Hệ Thống (H-P-D-I)
2.1. Thiết Kế Phân Tách 3 Tầng Nghiêm Ngặt
Hệ sinh thái tuân thủ mô hình Strict 3-Layer Architecture kết hợp mạng Docker cô lập dxos-net giữa 3 kho lưu trữ độc lập:
[Sơ đồ Mermaid — Đặc tả luồng kiến trúc]
flowchart TB
    subgraph L2["Tầng 2 — Cổng Giao Diện H-P-D-I & BI (itasset-dxos-frontend)"]
        FE["Web Portal React 19 / Vite (:5173 / Nginx :80)\n[H] Self-service | [P] Process | [D] Analytics | [I] FinOps AI"]
        BI["Metabase BI (:3002)\n4 Biểu đồ Phân tích Chi phí & Zombie VM"]
        CHAT["Kênh Phê duyệt & Cảnh báo\nTelegram Bot (n8n Webhook)"]
    end

    subgraph L1["Tầng 1 — Lõi Headless Open-Core (itasset-dxos-core)"]
        APISIX["Apache APISIX Gateway (:9080)\nChặn /internal/* (403) | Rate-limit | OIDC JWKS"]
        KC["Keycloak 25 IAM (:8080)\nRealm: itasset-core | PKCE S256 | 4 Roles"]
        PG["PostgreSQL 16 (:5432)\nFORCE RLS (app_user) | Sổ cái SHA-256 | BI (readonly_user)"]
        MINIO["MinIO S3 (:9000/:9001)\nBuckets: policies, finops-reports"]
        N8N["n8n Event Backbone (:5678)\n01_dxos_event_router | 02_dxos_alert_dispatcher"]
    end

    subgraph L3["Tầng 3 — Nghiệp Vụ, Plugins & Dữ Liệu Mở (itasset-dxos-backend)"]
        BE["FastAPI Domain API (:8000)\nPoka-yoke Limits (422) | Audit Writer | /data/ Open Datasets"]
        P1["Plugin 1: iam-lifecycle (:8001)\nKill-switch Keycloak + Gắn cờ ORPHANED"]
        P2["Plugin 2: infra-provisioner (:8002)\nCấp phát & Thu hồi Docker Container theo TTL"]
        subgraph PROF["Profile cắm nóng: plugin-finops"]
            P3["Plugin 3: finops-ai (:8003)\nTính toán tiết kiệm + Qdrant RAG + Ollama"]
            QDRANT["Qdrant Vector DB (:6333)\nKho quy chế ISO 27001 / FinOps"]
            OLLAMA["Ollama Local LLM (:11434)\nModel: qwen2.5:1.5b"]
        end
    end

    FE -->|"OIDC PKCE S256"| KC
    FE -->|"REST + Bearer JWT"| APISIX
    APISIX -->|"Verify JWKS"| KC
    APISIX -->|"/api/v1/*"| BE
    BI -->|"SQL readonly_user"| PG
    BE -->|"app_user (RLS)"| PG
    BE -->|"S3 API"| MINIO
    BE -->|"Webhook Event"| N8N
    N8N -->|"hr.employee.offboarded"| P1
    N8N -->|"asset.provision.approved"| P2
    N8N -->|"Thẻ Inline Keyboard"| CHAT
    CHAT -->|"Callback /internal/*"| BE
    P1 -->|"Disable & Logout"| KC
    P1 -->|"Internal API"| BE
    P2 -->|"Docker Socket"| BE
    BE -.->|"Hot-plug Profile"| P3
    P3 --> QDRANT
    P3 --> OLLAMA
    P3 --> PG

2.2. Điểm Độc Đáo Trong Thiết Kế
•	Sổ cái kiểm toán chuỗi băm SHA-256 bất biến: Mỗi sự kiện cấp phát, phê duyệt, thu hồi đều tính chuỗi băm prev_hash -> current_hash và serialize qua khóa giao dịch pg_advisory_xact_lock(). Trigger database chặn cứng mọi thao tác UPDATE và DELETE (insufficient_privilege). Kiểm chứng toàn vẹn trực tiếp bằng SQL gốc qua /api/v1/audit/verify.
•	Cách ly dữ liệu đa tầng RLS Fail-Closed: PostgreSQL kích hoạt FORCE ROW LEVEL SECURITY trên bảng assets và asset_requests cho app_user. Phiên kết nối bắt buộc nạp biến ngữ cảnh app.current_role và app.current_department_id; nếu thiếu biến ngữ cảnh, database mặc định trả về 0 dòng. Metabase BI kết nối qua role readonly_user độc lập chỉ đọc.
•	Quy chuẩn Poka-yoke & Kill-Switch tức thì: Chặn đứng yêu cầu sandbox vượt quá 4 vCPU, 4096 MB RAM hoặc 14 ngày TTL. Quy trình Offboarding nhân sự khóa Keycloak, hủy mọi phiên đăng nhập OIDC và chuyển toàn bộ tài sản liên quan sang ORPHANED trong vòng dưới 1 phút theo chuẩn ISO/IEC 27001 A.9.2.6.
•	Trí tuệ nhân tạo FinOps AI cục bộ & Human-in-the-Loop: Phát hiện máy ảo nhàn rỗi (CPU < 5% trong 14 ngày) và tài khoản SaaS > 30 ngày. Tiềm năng tiết kiệm được tính toán bằng logic xác định trên CSDL, trích xuất điều khoản quy chế qua Qdrant Vector DB và chờ cán bộ FinOps bấm xác nhận thu hồi 1 chạm.
2.3. Luồng Dữ Liệu Xuyên Suốt 4 Không Gian H-P-D-I (Sequence Diagram)
[Sơ đồ Mermaid — Đặc tả luồng kiến trúc]
sequenceDiagram
    autonumber
    participant U as Nhân sự / Lead / Admin [H/P]
    participant FE as Web Frontend (React 19)
    participant KC as Keycloak IAM (:8080)
    participant GW as Apache APISIX (:9080)
    participant BE as FastAPI Backend (:8000)
    participant DB as PostgreSQL 16 (SHA-256 + RLS)
    participant N8N as n8n / Plugins (:5678 / :8001-:8003)

    Note over U,KC: Bước 1 — [H] Đăng nhập SSO OIDC PKCE S256
    U->>FE: Truy cập cổng H-P-D-I
    FE->>KC: Redirect đăng nhập OIDC PKCE S256
    KC-->>FE: Trả JWT (sub, preferred_username, roles)

    Note over FE,N8N: Bước 2 & 3 — [H -> P] Gửi đơn & Kiểm tra Poka-yoke
    U->>FE: Tạo đơn xin cấp Sandbox / SaaS
    FE->>GW: POST /api/v1/requests + Bearer JWT
    GW->>BE: Chuyển tiếp sau khi xác thực JWKS & Rate-limit
    BE->>BE: Kiểm tra Poka-yoke (CPU<=4, RAM<=4096, TTL<=14, Budget)
    BE->>DB: INSERT asset_requests (PENDING) + asset_audit_trail (SHA-256)
    BE->>N8N: Phát event asset.request.created

    Note over U,N8N: Bước 4 — [P] Phê duyệt & Cấp phát Sandbox Docker
    U->>GW: POST /api/v1/requests/{id}/decision (APPROVE)
    GW->>BE: Cập nhật APPROVED + Ghi sổ cái SHA-256
    BE->>N8N: Phát event asset.provision.approved
    N8N->>N8N: plugin-infra-provisioner tạo container (0.5 CPU / 256MB / TTL)

    Note over U,N8N: Bước 5 — [P] Kill-switch Offboarding (ISO/IEC 27001 A.9.2.6)
    U->>GW: POST /api/v1/hr/offboard/{user_id} (IT_Admin)
    GW->>BE: Ghi sổ cái HR_OFFBOARD_INITIATED
    BE->>N8N: Phát event hr.employee.offboarded
    N8N->>KC: plugin-iam-lifecycle khóa user & thu hồi mọi phiên OIDC
    N8N->>BE: Gắn cờ ORPHANED cho toàn bộ tài sản của nhân sự

    Note over U,N8N: Bước 6, 7 & 8 — [D -> I] Kiểm toán SHA-256 & Cắm nóng FinOps AI
    U->>GW: GET /api/v1/audit/verify
    GW->>BE: Kiểm chứng toàn chuỗi prev_hash -> current_hash
    U->>GW: GET /api/v1/finops/recommendations (khi bật profile plugin-finops)
    BE->>N8N: plugin-finops-ai đối chiếu telemetry + cloud_pricing + Qdrant RAG + Ollama
    U->>GW: POST /api/v1/finops/execute/{rec_id} (Human-in-the-loop thu hồi 1 chạm)

3. Cấu Trúc Các Repository Trong Hệ Sinh Thái
3.1. Hạ Tầng Lõi (Layer 1) — itasset-dxos-core
Headless Core Platform chạy trên Docker network dxos-net, tích hợp 5 service chính và 3 Named Volumes:
itasset-dxos-core/
├── apisix/              # Gateway standalone, chặn /internal/* (403), rate-limit, OIDC JWKS
├── keycloak/            # Realm itasset-core, 4 roles, 2 clients, 4 tài khoản mẫu
├── n8n/                 # Workflow Engine tự import 01_event_router & 02_alert_dispatcher
├── postgres/            # 01_schema.sql (8 bảng), 02_audit_trail.sql (SHA-256), 03_rls_and_roles.sql
├── scripts/             # start-all.ps1, start-all.sh, verify_core.ps1, check_spdx.sh
├── docker-compose.yml   # postgres, keycloak, apisix, minio, n8n
└── README.md            # Tài liệu triển khai hạ tầng & PoF Lớp 1

3.2. Logic Nghiệp Vụ & Dữ Liệu Mở (Layer 3) — itasset-dxos-backend
FastAPI Domain API, bộ dữ liệu mở chuẩn hóa /data/ và cụm microservice plugins cắm/rút nóng:
itasset-dxos-backend/
├── app/                 # FastAPI routes (assets, users, requests, audit, finops, chatbot)
├── data/
│   ├── processed/       # server_traces_sample.csv, cloud_pricing.csv, saas_catalog.csv
│   └── policies/        # 6 tài liệu quy chế RAG (ISO 27001, NIST AC-2, FinOps, Shadow IT)
├── plugins/
│   ├── iam-lifecycle/   # Port 8001: Khóa Keycloak Admin REST & gắn cờ ORPHANED
│   ├── infra-provisioner/# Port 8002: Docker SDK quản lý container sandbox & quét TTL reaper
│   └── finops-ai/       # Port 8003: Qdrant RAG + Ollama Qwen2.5 / Groq LLM
├── scripts/             # seed_data.py, ingest_policies.py, audit_nv18_csv.py
├── tests/               # pytest: test_api_poka_yoke, test_analytics_api, test_chatbot_rbac
└── docker-compose.yml   # Backend + Plugins (kèm profile plugin-finops: Qdrant, Ollama)

3.3. Cổng Giao Diện H-P-D-I & BI (Layer 2) — itasset-dxos-frontend
Giao diện người dùng React 19 Enterprise SaaS Light Mode, tích hợp Keycloak PKCE S256 và Metabase BI:
itasset-dxos-frontend/
├── frontend/src/
│   ├── auth/            # keycloak-js singleton, PKCE S256, permissions, ProtectedRoute
│   ├── api/             # Axios client, tự động gắn Bearer JWT, refresh token, error handler
│   ├── pages/           # SelfService [H], Process [P], Analytics [D], FinOpsAI [I], Home, Login
│   └── components/      # Sidebar H-P-D-I, Header, FinOpsChatbot, RecommendationDetailPanel
├── bi/metabase/         # docker-compose.metabase.yml, queries.sql (4 biểu đồ), provision_metabase.py
├── integrations/chat-bot/# bot_setup_guide.md, message_templates.json (Telegram Bot Inline Keyboard)
└── vercel.json          # Cấu hình rewrite SPA và Security Headers triển khai Vercel

3.4. Cổng Tài Liệu Kỹ Thuật (Docs Portal) — itasset-document
Hệ thống tài liệu kỹ thuật tĩnh xuất bản tự động qua GitHub Pages:
itasset-document/
├── docs/                # Kiến trúc, Hướng dẫn cài đặt, Hợp đồng API, Hồ sơ PoF
├── mkdocs.yml           # Cấu hình Material for MkDocs, tích hợp sơ đồ Mermaid
└── .github/workflows/   # Workflow deploy tự động lên GitHub Pages

4. Dữ Liệu Mở & Data Pipeline
[Sơ đồ Mermaid — Đặc tả luồng kiến trúc]
flowchart TD
    subgraph S1["1. Nguồn Dữ Liệu Mở"]
        D1["Azure Public Dataset v1\nvmtable.csv.gz (CC-BY 4.0)"]
        D2["Vantage Cloud Pricing\nec2instances.info (MIT)"]
        D3["Azure Retail Prices API\nREST API Công khai"]
        D4["Bảng giá niêm yết SaaS\n10 Nhà cung cấp công khai"]
    end

    subgraph S2["2. Chuẩn Hóa & Làm Sạch (scripts/fetch_and_prepare_open_data.py)"]
        P1["server_traces_sample.csv\n100 VM x 18-30 ngày (5.892 dòng RFC3339)\n20 Zombie VM (CPU < 5%)"]
        P2["cloud_pricing.csv\n2.756 cấu hình AWS + 41 dòng Azure\nKhớp 100/100 VM traces"]
        P3["saas_catalog.csv\n10 phần mềm SaaS phổ biến\nĐơn giá user/tháng"]
    end

    subgraph S3["3. Lưu Trữ & Ứng Dụng Nghiệp Vụ"]
        DB["PostgreSQL 16 (assets, telemetry_metrics, cloud_pricing)"]
        QD["Qdrant Vector DB (itasset_policies)"]
        MB["Metabase BI (4 Biểu đồ phân tích chi phí)"]
        AI["FinOps AI Engine (Phát hiện lãng phí & Thu hồi 1 chạm)"]
    end

    D1 --> P1
    D2 --> P2
    D3 --> P2
    D4 --> P3

    P1 --> DB
    P2 --> DB
    P3 --> DB
    P1 -.-> MB
    P2 -.-> MB
    DB --> AI
    QD --> AI

Nguồn dữ liệu	Loại dữ liệu	Phương thức	Tần suất & Ứng dụng
Azure Public Dataset v1	Chuỗi đo đạc CPU/RAM máy ảo thực tế	CSV chuẩn hóa RFC3339	Nạp khi khởi tạo; phát hiện 20 Zombie VM (CPU < 5%)
Vantage & Azure Retail API	Bảng giá máy ảo Cloud On-Demand	CSV / REST API	Tham chiếu đối chiếu chi phí máy ảo theo tháng
Bảng giá niêm yết SaaS	Giá thuê bao phần mềm theo user	CSV niêm yết	Thu hồi license SaaS không sử dụng > 30 ngày
Kho quy chế RAG (`/data/policies/`)	ISO 27001, NIST AC-2, FinOps	Markdown chunking	Nạp vào Qdrant Vector DB làm bằng chứng trích dẫn AI

5. Tính Năng Chính Theo Nhóm Người Dùng (RBAC)
Hệ thống thiết lập sẵn 4 vai trò chính thức với phân quyền giao diện và API rõ ràng:
5.1. Dành Cho Nhân Viên (Staff)
•	Cổng Cá nhân `[H]` (Self-Service): Theo dõi danh sách máy chủ sandbox và bản quyền SaaS đang được cấp phát cho tài khoản của mình.
•	Gửi yêu cầu tài nguyên Poka-yoke: Tạo đơn xin cấp sandbox hoặc SaaS với giới hạn an toàn tự động (tối đa 4 vCPU, 4096 MB RAM, 14 ngày TTL, lý do tối thiểu 5 ký tự).
•	Theo dõi trạng thái đơn: Cập nhật tiến trình phê duyệt của đơn theo thời gian thực (Pending -> Approved -> Provisioned).
5.2. Dành Cho Trưởng Nhóm (Lead)
•	Trung tâm Phê duyệt `[P]` (Approval Center): Xem xét danh sách đơn xin cấp tài nguyên của các thành viên trong phòng ban; phê duyệt (Approve) hoặc từ chối kèm lý do (Reject).
•	Bảo vệ ngân sách phòng ban: Hệ thống tự động cảnh báo và chặn đơn nếu tổng chi phí vượt hạn mức ngân sách tháng của phòng ban.
•	Phân tích chi phí bộ phận `[D]`: Xem số liệu chi tiêu Cloud và SaaS riêng của phòng ban mình phụ trách.
5.3. Dành Cho Quản Trị Viên CNTT (IT_Admin)
•	Quản trị toàn cục tài sản: Khởi tạo, gắn nhãn, phân bổ và điều chuyển tài sản trên toàn hệ thống.
•	Quy trình Offboarding (Kill-switch tức thì): Khóa tài khoản nhân sự nghỉ việc tại [P], tự động phát webhook hủy phiên Keycloak và đánh dấu ORPHANED toàn bộ tài sản liên quan.
•	Xác minh sổ cái kiểm toán bất biến: Thực thi kiểm chứng tính toàn vẹn của chuỗi băm mật mã SHA-256 qua endpoint /api/v1/audit/verify.
5.4. Dành Cho Chuyên Viên FinOps (FinOps)
•	Bảng điều khiển BI Metabase `[D]`: Theo dõi 4 biểu đồ chi phí Cloud/SaaS theo phòng ban, tỷ lệ tài nguyên nhàn rỗi, tài sản vô chủ và tiến độ tiết kiệm.
•	FinOps AI Center `[I]`: Kích hoạt quét phát hiện lãng phí (Ollama / Groq LLM + Qdrant RAG), xem bằng chứng trích dẫn quy chế và thực thi thu hồi 1 chạm (One-click Reclaim).
•	Trợ lý hội thoại FinOps Assistant: Hỏi đáp trực tiếp về cơ hội tối ưu chi phí, nguyên nhân chi phí tăng và tóm tắt ngân sách.
6. Tech Stack Chi Tiết
•	Lớp 1 — DX-OS Core (Hạ tầng nền tảng): Định danh & IAM: Keycloak 25.0 (Realm itasset-core, OIDC Authorization Code Flow + PKCE S256); API Gateway: Apache APISIX 3.9.1 standalone (Rate limiting, JWKS verification, chặn /internal/*); Cơ sở dữ liệu: PostgreSQL 16 Alpine (Row-Level Security, pgcrypto, trigger băm SHA-256 bất biến); Lưu trữ đối tượng: MinIO S3 (Buckets: policies, finops-reports); Điều phối sự kiện: n8n Workflow Engine 2.49.7 (Event router & Telegram alert dispatcher).
•	Lớp 3 — Domain Backend, Plugins & AI: Backend API: Python 3.12, FastAPI 0.115, Pydantic v2, psycopg 3 (native async connection pool); Plugin IAM Lifecycle: FastAPI, Keycloak Admin REST API; Plugin Infra Provisioner: Docker SDK for Python (quản lý container sandbox & TTL reaper); Plugin FinOps AI: Qdrant Vector DB 1.13, FastEmbed (bge-small-en-v1.5), Ollama (qwen2.5:1.5b) & Groq LLM (gpt-oss-120b); Testing & Quality: pytest, pytest-cov, gitleaks, audit_nv18_csv.py.
•	Lớp 2 — Web Frontend & BI: Web Portal: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React, Axios; Business Intelligence: Metabase BI OSS 0.50 (kết nối PostgreSQL qua readonly_user); Kênh duyệt chat: Telegram Bot Inline Keyboard tích hợp n8n Webhook; Testing & CI: Vitest, React Testing Library, Oxlint.
•	Tài liệu & CI/CD: Tài liệu: Material for MkDocs, GitHub Pages, Mermaid Diagrams; CI/CD: GitHub Actions (Secret Scan Gitleaks, SPDX Check, Unit Tests, Docker Smoke Check, Vercel Deploy); Giấy phép: 100% mã nguồn cấp phép theo Apache License 2.0.
7. Quy Trình CI/CD & Tự Động Hóa
Toàn bộ 3 kho lưu trữ của tổ chức Olympic-OpenSource đều tích hợp workflow GitHub Actions độc lập:
[Sơ đồ Mermaid — Đặc tả luồng kiến trúc]
flowchart TD
    DEV["Developer Push / Pull Request (dev / main)"] --> CHECK["GitHub Actions Workflow (ci.yml)"]

    subgraph QG["Quality Gates (Chặn lỗi tự động)"]
        G1["Secret Scan (Gitleaks)\nChống lọt mật khẩu, API key"]
        G2["SPDX Apache-2.0 Check\nQuét 100% tệp nguồn & cấu hình"]
        G3["Unit & Integration Tests\npytest (Backend) / vitest (Frontend)"]
        G4["Docker Build Smoke Check\nXác thực Dockerfile build thành công"]
    end

    CHECK --> G1
    CHECK --> G2
    CHECK --> G3
    CHECK --> G4

    G1 & G2 & G3 & G4 --> MERGE["Pass 100% Checks -> Merge vào nhánh dev / main"]
    MERGE --> VERCEL["Tự động Deploy Web Portal lên Vercel Production"]

8. Bảng Tra Cứu Nhanh API Chính (Tiền Tố `/api/v1`)
Phân hệ	Phương thức & Endpoint	Quyền yêu cầu	Chức năng chính
Hệ thống	GET /health	Công khai	Kiểm tra kết nối CSDL và trạng thái sống của Backend
Tài sản	GET /assets	Đã đăng nhập	Xem danh sách tài sản (Staff xem cá nhân/phòng ban, Admin xem toàn cục)
Tài sản	POST /assets	IT_Admin	Khởi tạo tài sản mới trực tiếp vào hệ thống (ghi sổ cái SHA-256)
Nhân sự	GET /users	Đã đăng nhập	Danh bạ nhân sự kèm phòng ban và số tài sản đang giữ (0 PII)
Yêu cầu	GET /requests	Đã đăng nhập	Lịch sử đơn xin cấp tài nguyên theo phạm vi vai trò
Yêu cầu	POST /requests	Staff / Lead	Gửi đơn xin cấp Sandbox/SaaS (chặn Poka-yoke HTTP 422 nếu vượt ngưỡng)
Phê duyệt	POST /requests/{id}/decision	Lead / IT_Admin	Phê duyệt hoặc từ chối đơn yêu cầu; phát lệnh cấp phát container
Nhân sự	POST /hr/offboard/{user_id}	IT_Admin	Kích hoạt Kill-switch: khóa Keycloak, hủy phiên OIDC, chuyển tài sản ORPHANED
Kiểm toán	GET /audit/trail	Lead / IT_Admin / FinOps	Xem nhật ký các giao dịch kèm mã băm current_hash
Kiểm toán	GET /audit/verify	Lead / IT_Admin / FinOps	Kiểm chứng toàn vẹn chuỗi băm SHA-256 trong CSDL
FinOps AI	GET /finops/status	Đã đăng nhập	Kiểm tra trạng thái plugin FinOps AI và tổng mức tiết kiệm đang mở
FinOps AI	POST /finops/scan	FinOps / IT_Admin	Kích hoạt phân tích lãng phí tài nguyên đám mây (Ollama + Qdrant)
FinOps AI	POST /finops/execute/{rec_id}	FinOps / IT_Admin	Thực thi thu hồi 1 chạm có kiểm soát; cập nhật CSDL và ghi sổ cái
Trợ lý AI	POST /chatbot/ask	Đã đăng nhập	Hỏi đáp ngữ cảnh FinOps và quy chế hệ thống có kiểm soát RBAC & lọc PII

9. Hướng Dẫn Bắt Đầu Nhanh (Local Stack)
Yêu Cầu Môi Trường
•	Docker Desktop (Linux containers) >= 24.0
•	Python 3.12
•	Node.js 20+ / 24 (kèm npm)
•	PowerShell 5.1+ hoặc 7+ (trên Windows) / Bash (trên Linux/macOS)
Đặt 3 repository ngang hàng trong cùng thư mục:
Olympic-OpenSource/
├── itasset-dxos-core/
├── itasset-dxos-backend/
└── itasset-dxos-frontend/

9.1. Khởi Chạy Hạ Tầng Lõi & Dịch Vụ Nền (Docker Compose)
cd itasset-dxos-core

# Khởi chạy toàn bộ Lớp 1 (PostgreSQL, Keycloak, APISIX, MinIO, n8n)
.\scripts\start-all.ps1 -WithFinOps

# Kiểm tra trạng thái các container
docker compose ps

9.2. Nạp Dữ Liệu Mở & Đồng Bộ Tài Khoản Kiểm Thử
cd ..\itasset-dxos-backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt -r scripts/requirements.txt

# Nạp 5 phòng ban, 50 nhân sự Keycloak, 100 máy ảo trace, 10 gói SaaS
python scripts/seed_data.py

# Nạp tài liệu quy chế vào MinIO và nhúng vector vào Qdrant
python scripts/ingest_policies.py

9.3. Khởi Chạy Cổng Giao Diện Web (React 19)
cd ..\itasset-dxos-frontend\frontend
npm ci
npm run dev

•	Cổng Web Portal: http://localhost:5173 (Đăng nhập qua Keycloak SSO)
•	API Gateway & Swagger Docs: http://localhost:9080/health
•	Keycloak Admin Console: http://localhost:8080 (admin / changeme_keycloak_admin_password)
•	Metabase BI: http://localhost:3002
9.4. Danh Sách Tài Khoản Mẫu Kiểm Thử (Mật khẩu mặc định: `123456`)
Tài khoản	Mật khẩu	Vai trò (`realmRoles`)	Phạm vi kiểm thử chức năng
`staff01`	123456	Staff	Truy cập Self-Service [H]: xem tài sản cá nhân, gửi đơn cấp Sandbox/SaaS
`lead01`	123456	Lead	Toàn quyền [H] + duyệt đơn tại [P] và xem chi phí phòng ban tại [D]
`admin01`	123456	IT_Admin	Quản trị toàn cục, thực thi Offboard nhân sự tại [P], duyệt thu hồi tại [I]
`finops01`	123456	FinOps	Truy cập [D] Analytics (Metabase BI), kích hoạt quét AI và thu hồi tại [I]

10. Đóng Góp & Bảo Mật
Chúng tôi hoan nghênh mọi đóng góp từ cộng đồng theo chuẩn mực phát triển phần mềm mã nguồn mở:
•	Tạo nhánh riêng từ dev: git checkout -b feat/ten-tinh-nang hoặc fix/mo-ta-loi.
•	Bắt buộc gắn tiêu đề bản quyền SPDX-License-Identifier: Apache-2.0 ở 3 dòng đầu của mọi tệp mới.
•	Chạy kiểm tra chất lượng trước khi commit: bash scripts/check_spdx.sh, pytest -v (Backend) hoặc npm run test && npm run lint (Frontend).
•	Tuân thủ định dạng commit chuẩn Conventional Commits (feat:, fix:, docs:, ci:).
Chính Sách Báo Lỗi Bảo Mật
Nếu phát hiện lỗ hổng liên quan đến rò rỉ khóa bí mật, vượt quyền RBAC hoặc sai lệch chuỗi băm sổ cái, vui lòng không mở Issue công khai. Hãy thông báo riêng qua tính năng GitHub Security Advisories của kho lưu trữ. Chúng tôi cam kết phản hồi trong vòng 48 giờ và phát hành bản vá trong 7 ngày.
11. Giấy Phép & Bản Quyền
Toàn bộ mã nguồn tự phát triển của hệ sinh thái ITAsset & FinOps DX-OS được phát hành theo giấy phép Apache License 2.0.
Copyright 2026 Olympic-OpenSource Team

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

12. Ghi Nhận Công Nghệ & Dữ Liệu Mở
Hệ sinh thái ITAsset & FinOps DX-OS được xây dựng dựa trên sự kế thừa các dự án mã nguồn mở và bộ dữ liệu mở tiêu biểu:
•	Keycloak — Định danh tập trung & xác thực chuẩn OIDC / PKCE S256
•	Apache APISIX — Cổng API Gateway hiệu năng cao, bảo vệ Zero-Trust
•	PostgreSQL — Quản trị CSDL quan hệ với Row-Level Security và pgcrypto
•	FastAPI & Pydantic — Nền tảng xây dựng Web API bất đồng bộ chuẩn OpenAPI
•	React 19 & Tailwind CSS v4 — Giao diện web hiện đại theo chuẩn Enterprise SaaS
•	MinIO S3 & n8n — Lưu trữ đối tượng và điều phối luồng sự kiện tự động
•	Qdrant & Ollama — Cơ sở dữ liệu vector và mô hình ngôn ngữ lớn cục bộ
•	Microsoft Azure Public Dataset v1 & Vantage — Dữ liệu đo lường VM và bảng giá đám mây mở
13. Đội Ngũ Phát Triển (Olympic-OpenSource)
Dự án được thiết kế và hoàn thiện bởi các thành viên đội thi Olympic-OpenSource:
Thành viên	Vai trò phụ trách chính	Phạm vi kho lưu trữ
Thuận (Matthew-dz)	Core & Backend Architect	itasset-dxos-core, itasset-dxos-backend
Khoa (khoacuoiia)	Frontend & BI/Chat Engineer	itasset-dxos-frontend
Trung (Palaleatac)	Data, PoF & QA Lead	itasset-document, Hồ sơ pháp lý & Dữ liệu mở /data/

ITAsset & FinOps DX-OS • Olympic Tin học Sinh viên Việt Nam 2026 — Khối Phần mềm Nguồn mở (OLP PMNM)
