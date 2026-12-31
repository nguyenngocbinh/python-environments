# 🐍 Python Environments

### Một bộ môi trường Python thống nhất cho Data, Risk, Machine Learning và Development.

Quản lý môi trường tập trung, giảm xung đột thư viện và hỗ trợ triển khai nhất quán trên nhiều nền tảng — từ máy phát triển đến máy chủ nội bộ.

**Nguyên tắc:** Conda-first · Platform-aware · Offline-ready

[📚 Tài liệu hướng dẫn](https://nguyenngocbinh.github.io/python-environments/) · [🧭 Danh mục môi trường](docs/environments.md)

---

## 🧰 Chọn môi trường phù hợp

Mỗi môi trường được thiết kế cho một nhóm công việc cụ thể. Chọn đúng bộ công cụ để tránh tình trạng một môi trường phải “gánh” quá nhiều vai trò.

| | Môi trường | Phạm vi sử dụng |
|---|---|---|
| 🏗️ | **[env_data](environments/env_data.yml)** | Data Engineering, ETL, DB2, Oracle, SQL Server, Parquet, DuckDB, Pandas, Polars |
| 🏦 | **[env_risk](environments/env_risk.yml)** | Credit Risk, IFRS 9, Basel IRB, PD/LGD/EAD, econometrics, scorecard |
| 🤖 | **[env_ml](environments/env_ml.yml)** | Machine Learning, XGBoost, LightGBM, CatBoost, SHAP |
| 🧠 | **[env_dl](environments/env_dl.yml)** | PyTorch, Deep Learning, GPU/CPU workloads |
| 🛠️ | **[env_dev](environments/env_dev.yml)** | FastAPI, automation, testing, linting, API development |

<sub>💡 Gợi ý: xử lý dữ liệu bắt đầu với `env_data`; phát triển mô hình rủi ro bắt đầu với `env_risk`. Không cần cài mọi thư viện vào cùng một môi trường — mỗi công việc có một bộ công cụ riêng.</sub>

---

## ⚡ Khởi tạo nhanh

Cài đặt [Miniforge](https://github.com/conda-forge/miniforge), mở PowerShell tại thư mục repository và chạy:

```powershell
conda env create -f environments/env_data.yml
conda activate env_data
python -m ipykernel install --user --name env_data --display-name "Python (env_data)"
```

Để khởi tạo môi trường khác, thay `env_data` bằng `env_risk`, `env_ml`, `env_dl` hoặc `env_dev`.

---

## 🗺️ Tài liệu và hướng dẫn

| Tài liệu | Nội dung |
|---|---|
| 📖 [Installation & Usage](docs/usage.md) | Cài đặt, kích hoạt và sử dụng môi trường |
| 📴 [Offline Deployment](docs/offline.md) | Chuẩn bị package và triển khai trên máy không có Internet |
| 🧩 [Environment Catalog](docs/environments.md) | Thành phần và mục đích của từng môi trường |
| 📏 [Package Policy](docs/policy.md) | Quy ước lựa chọn và quản lý dependency |
| 🤝 [Contributing](docs/contributing.md) | Quy trình cập nhật và đóng góp |

---

## 🔒 Nguyên tắc quản lý

- 🧾 **Environment YAML** là định nghĩa đầu vào; lock file cần được tạo và kiểm thử riêng cho từng hệ điều hành, kiến trúc và nền tảng.
- 🖥️ **Windows và Linux** không mặc định dùng chung lock file.
- 📦 **Package cache, wheelhouse và environment đã cài đặt** không đưa vào Git. Sử dụng kho artifact nội bộ được phê duyệt cho triển khai offline.
- 🔌 **Native dependencies và driver** như DB2 client/runtime, Oracle Client, ODBC Driver và GPU runtime cần được xác nhận trên máy đích.
- 🔐 **Quản lý mật khẩu:** các môi trường đều cài `keyring` để lưu thông tin xác thực trong credential store của hệ điều hành; không lưu mật khẩu, token hoặc connection string trong repository.
- 🔐 **Thông tin nhạy cảm** như mật khẩu, token, connection string và dữ liệu nội bộ không được lưu trong repository.

---

## 🎯 Định hướng kỹ thuật

- **Conda-first:** ưu tiên Conda/Miniforge cho môi trường có thư viện native và yêu cầu triển khai offline.
- **Platform-aware:** quản lý dependency theo hệ điều hành và nền tảng triển khai.
- **Offline-ready:** hỗ trợ chuẩn bị package và triển khai trong mạng nội bộ.
- **uv (optional):** có thể sử dụng cho project Python thuần độc lập; không dùng Conda và uv đồng thời để quản lý cùng một environment.

---

<sub>🧪 Ít xung đột dependency hơn, nhiều thời gian hơn cho công việc thực chất.</sub>
