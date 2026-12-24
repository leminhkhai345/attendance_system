<div align="center">

# 🎯 PBL5 Backend — Smart Attendance & Face Recognition API

**Hệ thống Backend RESTful API cho quản lý nhân sự, chấm công thông minh, phân ca, nghỉ phép, tăng ca (OT) và nhận diện khuôn mặt thời gian thực tích hợp AI.**

[![Django](https://img.shields.io/badge/Django-4.2-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.14-ff1709?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.3-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Celery](https://img.shields.io/badge/Celery-5.3-37814A?style=for-the-badge&logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![Redis](https://img.shields.io/badge/Redis-5.0-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![JWT](https://img.shields.io/badge/JWT-SimpleJWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://django-rest-framework-simplejwt.readthedocs.io/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Media-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)](https://cloudinary.com/)

<p align="center">
  <a href="#-tính-năng-nổi-bật">Tính năng</a> •
  <a href="#-kiến-trúc--luồng-nhận-diện-ai">Kiến trúc AI</a> •
  <a href="#-công-nghệ-sử-dụng">Công nghệ</a> •
  <a href="#-cấu-trúc-dự-án">Cấu trúc</a> •
  <a href="#-cài-đặt--khởi-chạy">Cài đặt</a> •
  <a href="#-hệ-thống-api-endpoints">API Endpoints</a> •
  <a href="#-kiểm-thử--chẩn-đoán">Kiểm thử</a>
</p>

</div>

---

## ✨ Tính năng nổi bật

### 🤖 AI Nhận diện khuôn mặt (Face Recognition Pipeline)
- **Phát hiện & Căn chỉnh khuôn mặt:** Sử dụng **MTCNN** (`facenet-pytorch`) kết hợp **ArcFace 5-point alignment** chuẩn hóa ảnh đầu vào (`112×96`).
- **Trích xuất đặc trưng tốc độ cao:** Mô hình **MobileFaceNet (PyTorch)** (`bm6.pth`) tạo vector đặc trưng **128 chiều** tối ưu cho cả server lẫn thiết bị biên.
- **Kiểm định chất lượng ảnh tự động:** Tự động kiểm tra độ tin cậy phát hiện, tỷ lệ diện tích khuôn mặt và độ nét (blur score) trước khi cho phép đăng ký.
- **Đăng ký đa góc & Lưu trữ đám mây:** Hỗ trợ đăng ký khuôn mặt đa góc chụp và đồng bộ ảnh lên **Cloudinary**.
- **Hỗ trợ thiết bị biên (Edge/IoT):** Tích hợp lệnh `run_pi_client` phục vụ kết nối thiết bị chấm công Raspberry Pi và API kiểm soát ra vào `smart-office-access`.

### 🏢 Quản trị nhân sự & Chấm công toàn diện
- **Chấm công thông minh:** Check-in / Check-out bằng khuôn mặt hoặc API, theo dõi trạng thái chấm công theo ngày (`today`) và lịch sử chi tiết.
- **Quản lý ca làm việc:** Tạo ca, phân ca hàng loạt, tra cứu ca cá nhân (`my`) và hủy phân ca linh hoạt.
- **Quy trình duyệt đơn:** Quản lý loại nghỉ phép, gửi đơn xin nghỉ phép (`leaves`) và đăng ký tăng ca (`overtime-requests`) với luồng phê duyệt/từ chối rõ ràng.
- **Thống kê & Xuất báo cáo:** Tổng hợp công theo tháng (`monthly`) và xuất file **Excel (`.xlsx`)** chuyên nghiệp với `openpyxl`.

### 🔐 Bảo mật & Chuẩn hóa hệ thống
- **Phân quyền theo vai trò (RBAC):** 3 cấp độ tài khoản `Admin`, `Manager` và `Employee`.
- **Xác thực JWT nâng cao:** Hỗ trợ Access Token (8 giờ), Refresh Token (7 ngày) với cơ chế **Rotation & Blacklist** chống dùng lại token cũ.
- **Định dạng API đồng nhất:** Toàn bộ phản hồi được chuẩn hóa thông qua `CustomJSONRenderer` và phân trang tự động `StandardResultsSetPagination`.

---

## 🧠 Kiến trúc & Luồng nhận diện AI

```mermaid
flowchart LR
    A["📷 Client / Webcam / Raspberry Pi"] --> B["🌐 Django REST API"]
    B --> C["🔍 MTCNN Detector\n& Quality Check"]
    C --> D["📐 ArcFace Alignment\n(112×96)"]
    D --> E["⚡ MobileFaceNet\n(bm6.pth • 128-d)"]
    E --> F{"🎯 Embedding Match\n(Threshold ≥ 0.65)"}
    F -- "Khớp" --> G["✅ Ghi nhận chấm công\n& Smart Office Access"]
    F -- "Đăng ký mới" --> H["☁️ Lưu ảnh Cloudinary\n& Vector vào DB"]
    F -- "Không khớp" --> I["📝 Ghi FaceLog cảnh báo"]
```

---

## 🛠️ Công nghệ sử dụng

| Nhóm | Công nghệ / Thư viện | Vai trò |
| :--- | :--- | :--- |
| **Core Backend** | `Django 4.2`, `Django REST Framework 3.14` | Xây dựng RESTful API, ORM, Admin |
| **Authentication** | `djangorestframework-simplejwt 5.3` | Xác thực JWT, Rotate & Blacklist token |
| **AI & Computer Vision** | `PyTorch 2.3`, `facenet-pytorch`, `OpenCV`, `NumPy` | MTCNN, ArcFace alignment, MobileFaceNet (`bm6.pth`) |
| **Database** | `PostgreSQL` (`psycopg2-binary`) / `MySQL` (`mysqlclient`) | Lưu trữ dữ liệu nghiệp vụ & embedding |
| **Async & Queue** | `Celery 5.3`, `Redis 5.0` | Xử lý tác vụ bất đồng bộ & background jobs |
| **Storage & Export** | `Cloudinary 1.41`, `Pillow 10.2`, `OpenPyXL 3.1` | Lưu trữ ảnh khuôn mặt & xuất báo cáo Excel |

---

## 📁 Cấu trúc dự án

```text
BE_PBL5_Original/
├── README.md
└── attendance_system/
    ├── apps/                        # Các Django app phân tách theo nghiệp vụ
    │   ├── accounts/                # CustomUser (RBAC), JWT auth, pagination & renderer
    │   ├── attendance/              # Check-in/out, trạng thái hôm nay, smart-office-access
    │   ├── employees/               # Quản lý phòng ban, nhân viên & đăng ký khuôn mặt
    │   ├── face_recognition/        # MTCNN + MobileFaceNet pipeline, validate, enroll, recognize
    │   ├── leaves/                  # Loại nghỉ phép & duyệt đơn nghỉ phép
    │   ├── overtime/                # Quản lý & duyệt yêu cầu tăng ca (OT)
    │   ├── reports/                 # Thống kê công theo tháng & xuất Excel
    │   └── shifts/                  # Quản lý ca làm việc & phân ca nhân viên
    ├── config/                      # Cấu hình dự án (URL, ASGI, WSGI, Celery)
    │   ├── settings/
    │   │   ├── base.py              # Cấu hình dùng chung
    │   │   ├── dev.py               # Môi trường phát triển (mặc định)
    │   │   └── prod.py              # Môi trường production (HTTPS, CORS whitelist, file log)
    │   ├── celery.py
    │   └── urls.py
    ├── scripts/                     # Công cụ chẩn đoán & kiểm thử thủ công (webcam 5 góc, diagnostic)
    ├── bm6.pth                      # Trọng số mô hình MobileFaceNet (128-dim)
    ├── manage.py
    └── requirements.txt
```

> [!IMPORTANT]
> **Quy ước phát triển:**
> - **Không đổi tên** các thư mục trong `apps/` sau khi đã tạo migration.
> - Logic nghiệp vụ phải đặt trong đúng app sở hữu dữ liệu tương ứng.
> - Các script thử nghiệm/chẩn đoán đặt trong `scripts/`, không đặt cạnh `manage.py`.

---

## 🚀 Cài đặt & Khởi chạy

### 1. Yêu cầu hệ thống
- **Python** `3.10+`
- **PostgreSQL** (mặc định) hoặc **MySQL**
- **Redis** *(tùy chọn, cần thiết nếu chạy Celery worker)*

### 2. Cài đặt môi trường & thư viện

```bash
# Clone dự án và di chuyển vào thư mục nguồn
git clone git@github.com:ThangPham1301/BE_PBL5_Original.git
cd BE_PBL5_Original/attendance_system

# Tạo môi trường ảo
python -m venv .venv
```

Kích hoạt môi trường ảo:

```bash
# Windows (PowerShell / CMD)
.\.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Cài đặt dependencies:

```bash
pip install -r requirements.txt
```

### 3. Cấu hình biến môi trường (`.env`)

Tạo file `.env` trong thư mục `attendance_system/` (cùng cấp với `manage.py`):

<details>
<summary><b>📄 Xem mẫu file <code>.env</code> đầy đủ (nhấn để mở)</b></summary>

```env
# --- Django Core ---
SECRET_KEY=your-super-secret-key-change-in-production
DEBUG=True
ALLOWED_HOSTS=*
# CORS_ALLOWED_ORIGINS=https://your-frontend.com  # Dùng cho config.settings.prod

# --- Database (PostgreSQL mặc định) ---
DB_ENGINE=django.db.backends.postgresql
DB_NAME=attendance_db
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=127.0.0.1
DB_PORT=5432

# --- Face Recognition (MobileFaceNet + MTCNN) ---
FACE_MATCH_THRESHOLD=0.65
FACE_EMBEDDER_MODEL=bm6.pth
FACE_EMBEDDING_SIZE=128
FACE_MTCNN_IMAGE_SIZE=112
FACE_MTCNN_IMAGE_WIDTH=96
FACE_MTCNN_MARGIN=10
FACE_MTCNN_MIN_FACE_SIZE=40
FACE_REGISTER_DETECT_THRESHOLD=0.9
FACE_REGISTER_MIN_AREA_RATIO=0.08
FACE_REGISTER_MIN_BLUR_SCORE=60
FACE_RECOGNITION_MTCNN_THRESHOLD=0.5

# --- Cloudinary (Lưu ảnh đăng ký khuôn mặt) ---
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
FACE_CLOUDINARY_FOLDER=attendance/face_registrations

# --- Celery & Redis ---
CELERY_BROKER_URL=redis://127.0.0.1:6379/0
CELERY_RESULT_BACKEND=redis://127.0.0.1:6379/0
```

</details>

### 4. Migrate Database & Chạy Server

```bash
# Chạy migration
python manage.py migrate

# Tạo tài khoản quản trị (tùy chọn)
python manage.py createsuperuser

# Khởi chạy Development Server
python manage.py runserver
```

> [!TIP]
> **Chạy các dịch vụ bổ trợ (nếu cần):**
> - **Celery Worker:** `celery -A config worker -l info`
> - **Raspberry Pi Client:** `python manage.py run_pi_client`
> - **Chế độ Production:** đặt biến môi trường `DJANGO_SETTINGS_MODULE=config.settings.prod`

---

## 📡 Hệ thống API Endpoints

Tất cả các API nghiệp vụ (ngoại trừ đăng nhập) yêu cầu header xác thực:
```http
Authorization: Bearer <access_token>
```

| Nhóm chức năng | Prefix | Endpoints chính |
| :--- | :--- | :--- |
| **🔐 Xác thực** | `/api/auth/` | `POST login/`, `POST refresh/`, `POST logout/` |
| **👥 Nhân sự** | `/api/` | CRUD `departments/`, CRUD `employees/`, `POST employees/{id}/register-face/` |
| **📅 Ca làm việc** | `/api/shifts/` | CRUD `shifts/`, `GET my/`, `POST assign/`, `GET assignments/`, `DELETE assignments/{assignment_id}/` |
| **⏱️ Chấm công** | `/api/attendance/` | `GET /`, `POST check-in/`, `POST check-out/`, `GET today/`, `GET smart-office-access/` |
| **🏖️ Nghỉ phép** | `/api/` | CRUD `leave-types/`, CRUD `leaves/`, `PUT leaves/{id}/approve/`, `PUT leaves/{id}/reject/` |
| **🌙 Tăng ca (OT)** | `/api/overtime-requests/` | CRUD `overtime-requests/`, `PUT {id}/approve/`, `PUT {id}/reject/` |
| **📊 Báo cáo** | `/api/reports/` | `GET monthly/`, `GET export/` *(tải file `.xlsx`)* |
| **🤖 Nhận diện AI** | `/api/face/` | `POST validate/`, `POST register/`, `POST enroll/`, `POST recognize/` |

---

## 🧪 Kiểm thử & Chẩn đoán

### Kiểm tra hệ thống Django

Chạy các lệnh kiểm tra sau từ thư mục `attendance_system/`:

```bash
# Kiểm tra cấu hình hệ thống
python manage.py check

# Chạy bộ unit test & integration test
python manage.py test

# Đảm bảo không bỏ sót migration
python manage.py makemigrations --check --dry-run
```

### Công cụ chẩn đoán AI (`scripts/`)

Thư mục `attendance_system/scripts/` cung cấp các script chạy độc lập phục vụ kiểm thử nhận diện khuôn mặt *(luôn chạy từ thư mục `attendance_system/`)*:

```bash
# Kiểm tra model, serializer, API và URL nhận diện khuôn mặt
python scripts/face_recognition/diagnostic.py

# Chụp và so sánh 5 góc khuôn mặt trực tiếp bằng webcam
python scripts/face_recognition/compare_webcam_5_angles_mtcnn.py
```

---

<div align="center">
  <sub>Built with ❤️ for <b>PBL5 — Smart Attendance System</b></sub>
</div>
