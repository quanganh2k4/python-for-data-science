# Ad Clicks A/B Testing Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Data Analysis](https://img.shields.io/badge/Data-Analysis-Pandas%20%7C%20Seaborn-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

> **[Click here to jump to the English Version](#english-version)**

---

# 🇻🇳 PHẦN 1: TIẾNG VIỆT

## 1. Tổng quan dự án
Dự án này ứng dụng phương pháp **A/B Testing** và phân tích thống kê để đánh giá hiệu quả của các chiến dịch quảng cáo cho một cửa hàng bán giày trực tuyến giả định là **ShoeFly**.

Chúng tôi phân tích hai phiên bản quảng cáo (**Ad A** và **Ad B**) trên các nền tảng khác nhau (Facebook, Email, Google, Twitter) để xem phiên bản nào thu hút người dùng nhấp chuột nhiều hơn. Mục tiêu là đưa ra khuyến nghị dựa trên dữ liệu để tối ưu hóa chi phí marketing.

## 2. Thành viên thực hiện
**Môn học:** Python cho Khoa học dữ liệu  
**Giảng viên:** ThS. Hà Văn Thảo  
**Lớp:** 22TTH - Khoa Toán - Tin học

| MSSV | Họ và Tên | Vai trò |
| :--- | :--- | :--- |
| **22110023** | Lâm Gia Bảo | Phân tích dữ liệu & Coding |
| **22110008** | Trần Duy An | Trực quan hóa dữ liệu |
| **22110014** | Đậu Quang Anh | Kiểm định giả thuyết |
| **22110035** | Trần Quốc Danh | Báo cáo & Tài liệu |

## 3. Công nghệ sử dụng
- **Ngôn ngữ:** Python
- **Thư viện chính:**
    * `Pandas`: Xử lý và làm sạch dữ liệu.
    * `Matplotlib` & `Seaborn`: Vẽ biểu đồ trực quan hóa.
    * `Scipy`: Thực hiện các kiểm định thống kê (Chi-square, T-test...).

## 4. Dữ liệu
Dự án được phát triển dựa trên bộ dữ liệu từ repository sau:
- **Nguồn gốc:** [pedramsafaeifar/Ad_Clicks___AB_Testing](https://github.com/pedramsafaeifar/Ad_Clicks___AB_Testing)
- **Tên file:** `ad_clicks.csv`
- **Mô tả:** Dữ liệu tương tác người dùng bao gồm thời gian, nguồn quảng cáo và nhóm thử nghiệm.

## 5. Kết quả chính (Key Findings)
Dựa trên quá trình phân tích, nhóm đã rút ra các kết luận sau:

1.  **Hiệu suất nền tảng:** **Facebook** là nền tảng thu hút được nhiều lượt truy cập nhất (Traffic cao nhất) trong số 4 nền tảng đã triển khai.
2.  **So sánh Quảng cáo:**
    * **Quảng cáo A (Ad A)** nhìn chung hoạt động hiệu quả hơn và thu hút nhiều lượt nhấp chuột hơn **Quảng cáo B (Ad B)** vào hầu hết các ngày trong tuần (ngoại trừ thứ Ba).
    * Tỷ lệ nhấp chuột (CTR) của Ad A cao hơn đáng kể so với Ad B.
3.  **Khuyến nghị kinh doanh:** Nhà bán lẻ nên ưu tiên sử dụng **Quảng cáo A** và tập trung ngân sách marketing vào nền tảng **Facebook** để tối ưu hóa khả năng tiếp cận khách hàng.

---
<br>

<a name="english-version"></a>
# 🇬🇧 PART 2: ENGLISH VERSION

## 1. Project Overview
This mini-project applies **A/B Testing** and statistical analysis to evaluate the effectiveness of advertisement campaigns for a fictional online shoe retailer named **ShoeFly**. 

We analyze two versions of an ad (**Ad A** and **Ad B**) across different platforms (Facebook, Email, Google, Twitter) to determine which version drives more user engagement (clicks). The goal is to provide data-driven recommendations to optimize marketing costs.

## 2. Team Members
**Course:** Python for Data Science  
**Instructor:** ThS. Ha Van Thao  
**Class:** 22TTH - Faculty of Mathematics and Computer Science

| Student ID | Name | Role |
| :--- | :--- | :--- |
| **22110023** | Lam Gia Bao | Data Analysis & Coding |
| **22110008** | Tran Duy An | Data Visualization |
| **22110014** | Dau Quang Anh | Hypothesis Testing |
| **22110035** | Tran Quoc Danh | Reporting & Documentation |

## 3. Technologies Used
- **Language:** Python
- **Libraries:**
    * `Pandas`: Data manipulation.
    * `Matplotlib` & `Seaborn`: Data visualization.
    * `Scipy`: Statistical hypothesis testing.

## 4. Dataset
The project is developed based on the dataset from the following repository:
- **Original Repo:** [pedramsafaeifar/Ad_Clicks___AB_Testing](https://github.com/pedramsafaeifar/Ad_Clicks___AB_Testing)
- **File:** `ad_clicks.csv`
- **Description:** User interaction data including timestamp, ad source, and experimental group.

## 5. Key Findings
Based on our analysis, here are the conclusions:

1.  **Platform Performance:** **Facebook** is the platform that attracts the most traffic among the 4 platforms tested.
2.  **Ad Comparison:**
    * **Ad A** generally performs better and receives more clicks than **Ad B** on most days of the week (except Tuesday).
    * Specifically, Ad A has a higher Click-Through Rate (CTR).
3.  **Business Recommendation:** The retailer should prioritize **Ad A** for their campaigns and focus their budget on **Facebook** to maximize reach and efficiency.

---
### 7. Acknowledgements
Special thanks to our instructor, **ThS. Ha Van Thao**, for guiding us through this project.
