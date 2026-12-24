# 🐍 Python Environments

### Một nhà, nhiều nghề. Mỗi project một môi trường. Không còn cảnh “máy em chạy mà”! 😅

> Bộ sưu tập môi trường Python dùng chung cho Data, Risk, ML, Deep Learning và Dev. Chọn đúng môi trường, bật lên và làm việc.

[📚 Mở tài liệu hướng dẫn](https://nguyenngocbinh.github.io/python-environments/) · [🧰 Xem danh sách môi trường](docs/environments.md)

---

## 🎒 Chọn “đồ nghề”

| | Môi trường | Dùng khi bạn muốn… |
|---|---|---|
| 🏗️ | **[env_data](environments/env_data.yml)** | ETL, DB2, Oracle, SQL Server, Parquet, DuckDB, Pandas, Polars |
| 🏦 | **[env_risk](environments/env_risk.yml)** | IFRS 9, Basel IRB, PD/LGD/EAD, econometrics, scorecard |
| 🤖 | **[env_ml](environments/env_ml.yml)** | Machine Learning, XGBoost, LightGBM, CatBoost, SHAP |
| 🧠 | **[env_dl](environments/env_dl.yml)** | PyTorch, Deep Learning, GPU/CPU workloads |
| 🛠️ | **[env_dev](environments/env_dev.yml)** | FastAPI, automation, testing, linting, API development |

**Không biết chọn gì?** Làm dữ liệu thì bắt đầu với `env_data`; làm mô hình rủi ro thì `env_risk`. Đừng nhét tất cả vào một môi trường — Python không phải vali đi du lịch. 🧳

---

## ⚡ Bắt đầu trong 3 dòng

Cài [Miniforge](https://github.com/conda-forge/miniforge), mở PowerShell tại thư mục repo rồi chạy:

```powershell
conda env create -f environments/env_data.yml
conda activate env_data
python -m ipykernel install --user --name env_data --display-name "Python (env_data)"
```

Muốn dùng môi trường khác? Đổi `env_data` thành `env_risk`, `env_ml`, `env_dl` hoặc `env_dev`.

---

## 🧭 Đi đường nào cho nhanh?

- 📖 [Hướng dẫn cài đặt và sử dụng](docs/usage.md)
- 📴 [Cài đặt trên máy không có Internet](docs/offline.md)
- 🧩 [Danh mục và chi tiết các môi trường](docs/environments.md)
- 📏 [Quy ước quản lý package](docs/policy.md)
- 🤝 [Cách đóng góp và cập nhật](docs/contributing.md)

---

## 🧱 Luật chơi (đọc nhanh thôi!)

- 🧾 YAML là bản khai báo môi trường; lock file phải tạo riêng theo hệ điều hành và nền tảng.
- 🪟 Windows và 🐧 Linux không dùng chung lock file một cách mặc định.
- 📦 Không commit package cache, wheelhouse hay thư mục môi trường vào Git. Hãy lưu artifact offline ở kho nội bộ được phê duyệt.
- 🔌 Driver/native runtime (DB2, Oracle Client, ODBC, GPU...) phải được kiểm tra trên máy đích.
- 🔐 Không đưa mật khẩu, token, connection string nhạy cảm hoặc dữ liệu nội bộ lên repo.

---

## 🚀 Dự án này hướng tới điều gì?

**Conda-first · Platform-aware · Offline-ready**

Ưu tiên Conda/Miniforge cho môi trường có thư viện native và triển khai offline. Có thể dùng `uv` cho project Python thuần riêng biệt — nhưng đừng để Conda và uv cùng quản lý một môi trường.

---

<sub>Made for fewer dependency conflicts and more actual work. ☕</sub>
