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
> **Chuẩn hóa hạ tầng chuyển đổi số** • **Chấm dứt thất thoát chi phí Cloud & SaaS** • **Kiểm toán bất biến minh bạch 100%**

* **Cổng Web Trực Tuyến:** [https://itasset-dxos-frontend-2r9b.vercel.app/](https://itasset-dxos-frontend-2r9b.vercel.app/)
* **Tài Liệu Kỹ Thuật Tập Trung:** [https://olympic-opensource.github.io/itasset-document/](https://olympic-opensource.github.io/itasset-document/)

---

## 📖 Về Dự Án

**ITAsset & FinOps DX-OS** (phát triển bởi đội ngũ **Olympic-OpenSource** cho **OLP PMNM 2026**) là hệ sinh thái phần mềm mã nguồn mở giải quyết trọn vẹn bài toán quản trị vòng đời tài sản số, dập tắt rủi ro an ninh mạng từ nhân sự nghỉ việc và cắt giảm lãng phí tài nguyên đám mây cho doanh nghiệp và cơ quan nhà nước.

### Bối Cảnh & Bài Toán Đặt Ra
1. **Shadow IT & Tài Sản Vô Chủ (Orphaned):** Nhân sự nghỉ việc hoặc đổi dự án nhưng tài khoản SSO, máy chủ đám mây (VM) và ghế bản quyền SaaS trả phí không được thu hồi kịp thời, gây lỗ hổng bảo mật nghiêm trọng và tiếp tục bị trừ tiền hàng tháng.
2. **Lãng Phí Đám Mây Khổng Lồ (Cloud Waste):** Hàng loạt máy ảo cấu hình cao chạy nền nhưng tải thực tế dưới 5% liên tục nhiều tuần (`CPU < 5% trong 14 ngày`), cùng các tài khoản phần mềm bỏ không (`SaaS > 30 ngày`) làm đội ngân sách vận hành từ 20% – 35%.
3. **Cấp Phát Thủ Công & Thiếu Rào Chắn (Guardrails):** Không có cơ chế kiểm soát hạn mức tự động khiến nhân viên tạo tài nguyên tùy ý vượt ngân sách phòng ban.
4. **Thiếu Bằng Chứng Kiểm Toán Chống Chối Bỏ:** Nhật ký sửa đổi/xóa tài sản lưu dạng bảng thông thường dễ bị can thiệp, không đáp ứng yêu cầu khắt khe của ISO/IEC 27001 và NIST SP 800-53.

### Giải Pháp Đột Phá
* **Hạ Tầng Lõi Headless (Lớp 1 - DX-OS Core):** Định danh Keycloak OIDC PKCE S256 (4 vai trò Staff, Lead, IT_Admin, FinOps), cổng bảo mật Apache APISIX, n8n Event Backbone và sổ cái kiểm toán bất biến chuỗi băm SHA-256 kết hợp PostgreSQL RLS fail-closed.
* **Logic Nghiệp Vụ, Dữ Liệu Mở & Plugins (Lớp 3 - Backend):** Bộ quy chuẩn phòng ngừa sai sót (Poka-yoke) chặn đứng đơn vượt trần ngân sách ngay tại API; plugin cắm/rút nóng IAM Lifecycle, Infra Provisioner quản lý container Docker theo TTL và FinOps AI Engine (Qdrant RAG + Ollama/Groq).
* **Trải Nghiệm Đa Không Gian H-P-D-I (Lớp 2 - Frontend):** Cổng giao diện React 19 + TypeScript phân tách 4 không gian làm việc chuyên biệt, bảng điều khiển BI Metabase 4 biểu đồ thực chứng và trợ lý hội thoại FinOps Assistant.

> **Tuyên bố Mã nguồn mở:** Dự án được cấp phép hoàn toàn theo **Apache License 2.0**, khai thác các bộ dữ liệu mở chuẩn hóa (*Microsoft Azure Public Dataset v1 CC-BY 4.0*, *Vantage Cloud Pricing MIT*, *Azure Retail Prices API*), bảo đảm **100% tệp tự viết có SPDX Header**, **0 PII** và không bị khóa chặt nhà cung cấp (*Vendor Lock-in*).

---

## 🏛️ Kiến Trúc Hệ Thống (H-P-D-I)

Hệ sinh thái tuân thủ mô hình **Strict 3-Layer Architecture** kết hợp mạng Docker cô lập `dxos-net`:

```mermaid
flowchart TB
    subgraph L2["Lớp 2 — Cổng Giao Diện H-P-D-I & BI (itasset-dxos-frontend)"]
        FE["Web Portal React 19 / Vite (:5173 / Nginx :80)\n[H] Self-service | [P] Process | [D] Analytics | [I] FinOps AI"]
        BI["Metabase BI (:3002)\n4 Biểu đồ Phân tích Chi phí & Zombie VM"]
        CHAT["Kênh Phê duyệt & Cảnh báo\nTelegram Bot (n8n Webhook)"]
    end

    subgraph L1["Lớp 1 — Lõi Headless Open-Core (itasset-dxos-core)"]
        APISIX["Apache APISIX Gateway (:9080)\nChặn /internal/* (403) | Rate-limit | OIDC JWKS"]
        KC["Keycloak 25 IAM (:8080)\nRealm: itasset-core | PKCE S256 | 4 Roles"]
        PG["PostgreSQL 16 (:5432)\nFORCE RLS (app_user) | Sổ cái SHA-256 | BI (readonly_user)"]
        MINIO["MinIO S3 (:9000/:9001)\nBuckets: policies, finops-reports"]
        N8N["n8n Event Backbone (:5678)\n01_dxos_event_router | 02_dxos_alert_dispatcher"]
    end

    subgraph L3["Lớp 3 — Nghiệp Vụ, Plugins & Dữ Liệu Mở (itasset-dxos-backend)"]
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
