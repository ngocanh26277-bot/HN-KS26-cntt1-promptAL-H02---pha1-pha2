# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 07
- **Họ tên:**NGUYỄN THỊ NGỌC ÁNH
- **Lớp:**CNTT1
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** https://github.com/ngocanh26277-bot/HN-KS26-cntt1-promptAL-H02---pha1-pha2/edit/main/bai_lam_pha2.md

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt vé vào cổng ra JSON

**KET QUA AI**

```text
[
  {
    "ma_goi": "SVT",
    "ngay_su_kien": "2026-12-20",
    "nguoi_lon": 2,
    "tre_em": 1,
    "loai_ve": "thuong",
    "ghi_chu": null
  },
  {
    "ma_goi": "FZ",
    "ngay_su_kien": "2027-01-05",
    "nguoi_lon": 3,
    "tre_em": 0,
    "loai_ve": null,
    "ghi_chu": "hỗ trợ xe lăn cho 1 người"
  },
  {
    "ma_goi": "VIP",
    "ngay_su_kien": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "loai_ve": "vip",
    "ghi_chu": "hỗ trợ tìm chỗ cho 1 người khiếm thị"
  }
]
```

**Link trò chuyện:**https://share.gemini.google/lMTz64F8Q6xe

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Tiền người lớn:Giá vé cả ngày (VECN) cho 1 người lớn là 250.000 đồng.Đoàn có 8 người lớn: $8 \times 250.000 = 2.000.000$ đồng.Tiền trẻ em:Cả 4 trẻ em (cao 1,05 m, 1,15 m, 1,2 m và 1,3 m) đều thuộc mức chiều cao từ 1 m đến 1,4 m nên tính 60% giá vé người lớn: $250.000 \times 60\% = 150.000$ đồng/vé.2 bé cao dưới 1 m được miễn phí (0 đồng/vé).Tổng tiền vé trẻ em: $(4 \times 150.000) + (2 \times 0) = 600.000$ đồng.Giảm giá nhóm:Tổng tiền vé chưa giảm (tiền vé người lớn + tiền vé trẻ em): $2.000.000 + 600.000 = 2.600.000$ đồng.Vì đoàn có 8 người lớn (đạt điều kiện từ 8 người lớn trở lên) nên được giảm 10% trên tiền vé: $2.600.000 \times 10\% = 260.000$ đồng.Tiền vé sau giảm: $2.600.000 - 260.000 = 2.340.000$ đồng.Phụ thu:Đoàn thuê 6 áo phao với đơn giá 40.000 đồng/chiếc (không áp dụng giảm giá): $6 \times 40.000 = 240.000$ đồng.Tổng tiền:Tổng tiền = tiền vé sau giảm + phụ thu = $2.340.000 + 240.000 = 2.580.000$ đồng.[RESULT: 2.580.000 đồng]
```

**Link trò chuyện:**https://share.gemini.google/lhDsTvBgDDCr

### b) Kiểm tra kết quả AI

KẾT QUẢ AL ĐÚNG NHƯ KẾT QUẢ MÌNH TÍNH

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
Bạn là hệ thống tiếp nhận khiếu nại của Công viên nước Sóng Xanh. Hãy đọc nội dung email dưới đây và trả về DUY NHẤT một đối tượng JSON hợp lệ (không giải thích thêm, không bọc trong markdown) gồm đúng 4 trường sau:

{
  "loai_su_co": "dong_khu_choi" | "ve_sinh" | "nhan_vien" | "khac",
  "so_khach": <số nguyên, mặc định là 1 nếu khách không nêu rõ số lượng>,
  "so_khu_bi_dong": <số nguyên nếu loai_su_co là "dong_khu_choi", ngược lại để null>,
  "tom_tat": "<tóm tắt nội dung khiếu nại ngắn gọn dưới 20 từ>"
}

Quy tắc phân loại:
- "dong_khu_choi": Khiếu nại về việc khu trò chơi/đường trượt đóng cửa, bảo trì không báo trước.
- "ve_sinh": Khiếu nại về nhà vệ sinh, khu thay đồ, tủ đồ hoặc nước hồ bơi bẩn.
- "nhan_vien": Khiếu nại về thái độ phục vụ, cách ứng xử của nhân viên/bảo vệ.
- "khac": Các vấn đề khác (giá vé, đồ ăn, mất đồ, thời tiết...).

Email khách hàng:
"""
[CHÈN_NỘI_DUNG_EMAIL_TẠI_ĐÂY]
"""
```

**Link trò chuyện:**https://share.gemini.google/cGdcAHawMyYr

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
Hiện tại nội dung bạn gửi vẫn chưa có thẻ <bai_can_cham>...</bai_can_cham> chứa phần trả lời của nhân viên bán vé tập sự.

Bạn vui lòng bổ sung đoạn văn bản cần chấm (nằm trong cặp thẻ <bai_can_cham>...</bai_can_cham>) ở tin nhắn tiếp theo để mình tiến hành đánh giá ngay nhé!
```

**Link trò chuyện:**https://share.gemini.google/xdv2orDqEkjN
