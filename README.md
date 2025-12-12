# Recommendation_systems_in_E-commerce
This is a recommendation systems project related to E-commerce, particularly in Amazon. 

# 🛒 Amazon Hybrid Recommendation System

> **Hệ thống gợi ý sản phẩm thông minh kết hợp giữa Content-Based và Collaborative Filtering.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Completed-green)]()

## 📖 Giới thiệu
[cite_start]Trong kỷ nguyên thương mại điện tử, người dùng thường bị "ngộp" trong hàng ngàn lựa chọn — một vấn đề được gọi là **hiện tượng Long Tail**[cite: 74, 80].

[cite_start]Dự án này xây dựng một **Hệ thống khuyến nghị lai (Hybrid Recommendation System)** dành cho dữ liệu Amazon[cite: 42]. [cite_start]Mục tiêu là cá nhân hóa trải nghiệm mua sắm, giúp người dùng tìm thấy sản phẩm họ thực sự cần dựa trên lịch sử hành vi và đặc điểm sản phẩm[cite: 39, 46].

## 🚀 Các phương pháp áp dụng

Hệ thống kết hợp các kỹ thuật tiên tiến nhất trong Recommendation System:

### 1. Content-Based Filtering (Lọc dựa trên nội dung)
* [cite_start]**Nguyên lý:** "Nếu bạn thích X, bạn sẽ thích Y vì chúng có đặc điểm giống nhau"[cite: 86].
* **Kỹ thuật:**
    * [cite_start]Xây dựng **Item Profiles** (Hồ sơ mặt hàng) và **User Profiles**[cite: 88, 151].
    * [cite_start]Sử dụng **TF-IDF** để trích xuất đặc trưng văn bản từ mô tả sản phẩm[cite: 117].
    * [cite_start]Đo độ tương đồng bằng **Cosine Similarity**[cite: 172].

### 2. Collaborative Filtering (Lọc cộng tác)
* [cite_start]**Nguyên lý:** Tận dụng "trí tuệ đám đông" — đề xuất dựa trên hành vi của những người dùng tương tự[cite: 189].
* **Chiến lược:**
    * [cite_start]**User-based:** Tìm người dùng có "gu" giống nhau[cite: 191].
    * [cite_start]**Item-based:** Tìm các sản phẩm thường được mua cùng nhau[cite: 192, 215].
* **Độ đo sử dụng:**
    * [cite_start]**Jaccard Similarity:** Đo mức độ chồng lắp giữa các tập hợp tương tác[cite: 231].
    * [cite_start]**Cosine Similarity:** Đo góc giữa các vector đánh giá[cite: 266].
    * [cite_start]**Pearson Correlation:** Xử lý sự chênh lệch trong thói quen chấm điểm (bias) của người dùng[cite: 303, 316].

## 📊 Dữ liệu
* [cite_start]**Nguồn:** Dữ liệu hành vi người dùng và thông tin sản phẩm trên **Amazon** (Source: Kaggle)[cite: 44].
* [cite_start]**Cấu trúc:** Bao gồm Ratings (Ma trận tương tác User-Item) và Metadata sản phẩm[cite: 59, 62].

## 🛠 Cài đặt & Sử dụng

1. **Clone repository:**
   ```bash
   git clone [https://github.com/your-username/amazon-recsys.git](https://github.com/your-username/amazon-recsys.git)