# Data Warehouse & OLAP - Phân Tích Tai Nạn Giao Thông

## Giới thiệu đề tài

Đồ án tập trung vào việc xây dựng **kho dữ liệu (Data Warehouse)**, thực hiện **quy trình ETL**, xây dựng **mô hình OLAP**, và phát triển **Data Mining** để phân tích dữ liệu tai nạn giao thông trên toàn cầu (USA, UK, Canada, ...).

**Mục tiêu chính:**
- Thu thập, làm sạch và chuẩn hóa dữ liệu tai nạn từ nhiều quốc gia
- Xây dựng mô hình đa chiều (Star Schema) để phục vụ phân tích OLAP
- Phân cụm tai nạn bằng K-Means và phân loại mức độ nghiêm trọng bằng Machine Learning
- Tích hợp kết quả vào SSAS và Power BI để hỗ trợ ra quyết định

---

## Thông tin đề tài

| Thông tin | Chi tiết |
|-----------|---------|
| **Giảng viên hướng dẫn** | Đỗ Thị Minh Phụng |
| **Lớp** | IS217.Q13 |
| **Thành viên** | Phạm Thái Sơn – 23521361 |

---

## Bộ dữ liệu (Dataset)

| Thuộc tính | Nội dung |
|-----------|---------|
| **Tên cơ sở dữ liệu** | Road Accident Dataset |
| **Phạm vi** | Toàn cầu (USA, UK, Canada, ...) |
| **Số lượng records** | 12,642 vụ tai nạn |
| **Số lượng cột** | 30 thuộc tính |
| **Thời gian** | 2002 – 2017 |

**Các thuộc tính chính:**

| Nhóm | Thuộc tính |
|------|-----------|
| **Thời gian** | Year, Month, Day of Week, Time of Day |
| **Địa điểm** | Country, Region, Urban/Rural, Road Type |
| **Thời tiết** | Weather Conditions, Visibility Level, Road Condition |
| **Tài xế** | Driver Age Group, Driver Gender, Driver Alcohol Level, Driver Fatigue |
| **Tai nạn** | Accident Severity, Accident Cause, Number of Vehicles Involved |
| **Hậu quả** | Number of Injuries, Number of Fatalities, Economic Loss, Medical Cost, Insurance Claims |

---

## Kiến trúc hệ thống

```
┌─────────────────────────────────────────────────────────────────┐
│                      1. DATA SOURCES                            │
│         road_accident_dataset_realistic_final1.csv              │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   2. ETL PROCESS (SSIS)                         │
│   • Extract: Flat File (CSV)                                    │
│   • Transform: Làm sạch, mã hóa, chuẩn hóa                    │
│   • Load: Nạp vào SQL Server Data Warehouse                     │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              3. DATA WAREHOUSE (SQL Server)                     │
│   • Star Schema: Fact & Dimension Tables                        │
│   • FactAccident + DimTime, DimLocation, DimWeather,           │
│     DimDriver, DimRoad, DimVehicle                             │
└──────────────────────────┬──────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
   ┌─────────┐       ┌──────────┐       ┌──────────┐
   │  OLAP   │       │  Data    │       │ Power BI │
   │ (SSAS)  │       │ Mining   │       │ Reports  │
   └─────────┘       └──────────┘       └──────────┘
```

---

## Quy trình SSIS (ETL Workflow)

### Data Flow:
- **Extract:** Trích xuất từ file CSV nguồn
- **Transform:**
  - `Sort`: Sắp xếp, loại bỏ trùng lặp
  - `Derived Column`: Tính toán cột mới (nhóm tuổi, thời gian)
  - `Lookup / Merge Join`: Kết nối với bảng Dimension
  - `Data Conversion`: Chuyển đổi kiểu dữ liệu
- **Load:** Nạp vào bảng Dimension và Fact trong SQL Server

### Các bảng Dimension:
- **DimTime** – Năm, tháng, ngày trong tuần, thời điểm trong ngày
- **DimLocation** – Quốc gia, vùng, khu vực thành thị/nông thôn
- **DimWeather** – Thời tiết, điều kiện tầm nhìn, mặt đường
- **DimDriver** – Nhóm tuổi, giới tính, tình trạng cồn, mệt mỏi
- **DimRoad** – Loại đường, giới hạn tốc độ

### Bảng Fact:
- **FactAccident** – Mức độ nghiêm trọng, số thương vong, thiệt hại kinh tế, chi phí y tế, bảo hiểm

---

## Cấu trúc thư mục Project

```
Accident/
├── Dataset/
│   └── road_accident_dataset_realistic_final1.csv
├── Datamining/
│   └── DataMining_Process.ipynb
├── Accident_Warehouse.rar        # SSIS Project & SQL Scripts
├── SSAS.zip                      # SSAS Cube Project
├── PowerBI_Report.pbix           # Dashboard Power BI
├── Đồ án OLAP.docx               # Báo cáo đồ án
└── README.md
```

---

## Data Mining & Machine Learning

### Tổng quan

Phần Data Mining sử dụng **K-Means Clustering** để phân nhóm tai nạn và **2 mô hình phân loại** để dự đoán mức độ nghiêm trọng (`Accident Severity`: Minor / Moderate / Severe).

### Đặc trưng (Features) đầu vào

| Đặc trưng | Mô tả |
|----------|-------|
| `Speed Limit` | Giới hạn tốc độ tại điểm xảy ra |
| `Driver Alcohol Level` | Nồng độ cồn của tài xế |
| `Driver Fatigue` | Chỉ số mệt mỏi của tài xế |
| `Visibility Level` | Mức độ tầm nhìn |
| `Traffic Volume` | Lưu lượng giao thông |
| `Weather Conditions` | Điều kiện thời tiết |
| `Road Condition` | Tình trạng mặt đường |
| `Urban/Rural` | Khu vực thành thị / nông thôn |
| `Time of Day` | Thời điểm trong ngày |
| `Driver Age Group` | Nhóm tuổi tài xế |
| `Vehicle Condition` | Tình trạng phương tiện |
| `Road Type` | Loại đường |
| `Number of Vehicles Involved` | Số phương tiện liên quan |
| `Pedestrians Involved` | Có người đi bộ tham gia không |
| `Cyclists Involved` | Có người đi xe đạp không |

**Phân tách dữ liệu:** Training 80% / Test 20%

---

## K-Means Clustering

Sử dụng K=3 (xác định bằng phương pháp Elbow), phân nhóm dựa trên 10 đặc trưng số.

### Kết quả 3 cụm:

| Cụm | Nhãn | Số vụ | Đặc điểm nổi bật |
|-----|------|-------|-----------------|
| 0 | **Urban (High Traffic)** | ~33% | Đô thị, đông đúc, tốc độ thấp (~37 km/h), thiệt hại thấp |
| 1 | **Rural (Routine)** | ~41% | Nông thôn, vắng người, tài xế mệt mỏi cao, tốc độ ~75 km/h |
| 2 | **Catastrophic (High Loss)** | ~26% | Tốc độ cao (~81 km/h), 100% Severe, thiệt hại $324,964/vụ |

**Đặc điểm cụm Catastrophic:**
- Số người chết trung bình: **1.52 người/vụ** (vs ~0.13 ở 2 nhóm kia)
- Thiệt hại kinh tế: **gấp ~5 lần** hai nhóm còn lại
- Xảy ra chủ yếu trên đường quốc lộ / cao tốc

---

## Random Forest

Ensemble method kết hợp 100 cây quyết định để phân loại mức độ nghiêm trọng tai nạn.

**Kết quả trên Test Set:**

| Metric | Giá trị |
|--------|--------|
| Accuracy | 62.46% |
| Precision (Minor) | 63% |
| Precision (Severe) | 63% |
| Recall (Minor) | 78% |
| Recall (Severe) | 69% |

**Top Feature Importance:**
1. `Traffic Volume` – Lưu lượng giao thông
2. `Speed Limit` – Giới hạn tốc độ
3. `Driver Fatigue` – Mệt mỏi tài xế
4. `Driver Alcohol Level` – Nồng độ cồn
5. `Visibility Level` – Tầm nhìn

---

## XGBoost

Gradient Boosting tối ưu với 200 cây, learning_rate=0.1, max_depth=6.

**Kết quả trên Test Set:**

| Metric | Giá trị |
|--------|--------|
| Accuracy | Tham khảo notebook |
| Target | Minor / Moderate / Severe |

---

## Nhận xét chung về Data Mining

- Lớp **Moderate** khó phân loại nhất (Recall chỉ 3% với Random Forest) do đặc điểm chồng lấp với Minor và Severe
- **Catastrophic cluster** rõ ràng nhất: 100% Severe, tốc độ cao và thiệt hại đột biến
- Các yếu tố quan trọng nhất ảnh hưởng đến mức độ nghiêm trọng: **tốc độ, tầm nhìn, mệt mỏi, và lưu lượng giao thông**

---

## Tích hợp SSAS & OLAP

**Dimensions:**
- `DimTime`, `DimLocation`, `DimWeather`, `DimDriver`, `DimRoad`

**Measures:**
- `Number of Accidents` – Tổng số vụ tai nạn
- `Number of Fatalities` – Tổng số người chết
- `Number of Injuries` – Tổng số người bị thương
- `Economic Loss` – Tổng thiệt hại kinh tế
- `Medical Cost` – Chi phí y tế
- `Emergency Response Time` – Thời gian phản ứng khẩn cấp

**Phân tích OLAP tiêu biểu:**
- Số vụ tai nạn theo quốc gia / năm / mùa
- Thiệt hại kinh tế theo loại đường và thời tiết
- Mức độ nghiêm trọng theo nhóm tuổi và nồng độ cồn
- So sánh tỷ lệ tử vong giữa khu vực đô thị và nông thôn

---

## Power BI Dashboard

File `PowerBI_Report.pbix` bao gồm:
- Tổng quan số vụ tai nạn theo thời gian và vị trí địa lý
- Phân tích nguyên nhân tai nạn (Mechanical Failure, Weather, Distracted Driving, ...)
- Bản đồ phân bố tai nạn theo quốc gia / vùng
- So sánh thiệt hại kinh tế giữa các nhóm tai nạn

---

## Công cụ & Công nghệ

| Thành phần | Công cụ |
|-----------|---------|
| **ETL** | SQL Server Integration Services (SSIS) |
| **Data Warehouse** | SQL Server |
| **OLAP** | SQL Server Analysis Services (SSAS) |
| **Reporting** | Power BI |
| **Data Mining** | Python (pandas, scikit-learn, XGBoost) |
| **Development** | Visual Studio, Jupyter Notebook |

---

## Hướng dẫn chạy Data Mining

```bash
# Cài đặt dependencies
pip install pandas numpy scikit-learn xgboost matplotlib seaborn openpyxl

# Chạy notebook
jupyter notebook Datamining/DataMining_Process.ipynb
```

---

**Cập nhật lần cuối:** Tháng 6, 2026
