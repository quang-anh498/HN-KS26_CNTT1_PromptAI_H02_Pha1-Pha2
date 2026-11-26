# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 07
- **Họ tên:** Đặng Quang Anh
- **Lớp:**HN_KS26_CNTT1
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt vé vào cổng ra JSON

**KET QUA AI**

```text
4.2. Kết quả trích xuất tin nhắn đặt vé vào JSON
TN1:
{
  "loai_ve": "VECH",
  "ngay_choi": "2026-12-20",
  "nguoi_lon": 2,
  "tre_em": 1,
  "loai_tu": "nho",
  "ghi_chu": null
}


TN2:
{
  "loai_ve": "VECN",
  "ngay_choi": "2027-01-03",
  "nguoi_lon": 3,
  "tre_em": 0,
  "loai_tu": null,
  "ghi_chu": "1 người đang bó bột tay"
}


TN3:
{
  "loai_ve": "VEVIP",
  "ngay_choi": null,
  "nguoi_lon": 4,
  "tre_em": 0,
  "loai_tu": "lon",
  "ghi_chu": "1 bạn đi xe lăn"
}


Lưu ý:
- TN1: Ngày không ghi năm nên lấy năm 2026.
- TN2: Giữ nguyên năm 2027 theo tin nhắn.
- TN3: Chưa có ngày cụ thể nên ngay_choi là null.
- Cả 3 trường hợp đều đã ghi nhận thông tin sức khỏe hoặc hỗ trợ đi lại trong ghi_chu.
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e546-7b2c-83ec-9d94-4d40e98852bc

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
4.3. Báo giá bằng Chain-of-Thought
a) Tính tổng tiền theo từng bước
Bước 1: Tính tiền vé người lớn

- 8 người lớn × 250.000 = 2.000.000 đồng

Bước 2: Tính tiền vé trẻ em
- 4 trẻ em cao từ 1 m đến 1,4 m: 250.000 × 60% = 150.000 đồng/vé.
- 4 × 150.000 = 600.000 đồng
- 2 bé dưới 1 m được miễn phí = 0 đồng.
Bước 3: Tính tổng tiền vé

2.000.000 + 600.000 + 0 = 2.600.000 đồng

Bước 4: Tính giảm giá đoàn

Đoàn có 8 người lớn nên được giảm 10%.

2.600.000 × 10% = 260.000 đồng

Tiền vé sau giảm:

2.600.000 - 260.000 = 2.340.000 đồng

Bước 5: Tính phụ thu áo phao

6 × 40.000 = 240.000 đồng

Bước 6: Tính tổng tiền thanh toán

2.340.000 + 240.000 = 2.580.000 đồng
KẾT QUẢ CUỐI CÙNG
2.580.000 đồng
[RESULT:2580000 đồng]

Kết luận: Tổng số tiền đoàn cần thanh toán là 2.580.000 đồng.
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e5a2-64f4-83ec-b4b7-063fd3c274e6

### b) Kiểm tra kết quả AI

(Ghi kết luận AI đúng hay sai; nếu sai, ghi bước sai đầu tiên và kết quả đúng của bước đó – xoá dòng này)

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
a) Trạm 1 – JSON đầu ra
{
  "loai_su_co": "dong_khu_choi",
  "so_khach": 4,
  "so_khu_bi_dong": 2,
  "tom_tat": "Gia đình 4 người mua vé cả ngày, hai khu trò chơi đóng cửa không thông báo trước."
}


b) Kiểm tra JSON đầu ra
1. Đúng 4 trường: loai_su_co, so_khach, so_khu_bi_dong, tom_tat.
2. Dữ liệu chính xác: 4 khách, 2 khu vui chơi đóng cửa, đúng loại sự cố.
c) Câu lệnh viết tiếp để trả lời khách hàng
PROMPT:
Dựa trên thông tin khiếu nại và quy định đền bù:

- Số khách: 4 người.
- Số khu trò chơi bị đóng: 2 khu.
- Mức hoàn tiền: 60.000 đồng/khách/khu.
- Tổng tiền hoàn: 4 x 2 x 60.000 = 480.000 đồng.

Hãy viết email phản hồi khách hàng với thái độ lịch sự,
chuyên nghiệp, chân thành và xin lỗi về sự bất tiện.

Thông báo mức hoàn tiền dự kiến là 480.000 đồng.
Vì tổng mức đền bù vượt 400.000 đồng nên phải trình
Giám đốc vận hành phê duyệt trước khi gửi xác nhận
hoàn tiền chính thức.

Không tự ý xác nhận đã hoàn tiền khi chưa được duyệt.


d) Nội dung phản hồi khách hàng dự kiến
Kính gửi Quý khách,

Công viên nước Sóng Xanh chân thành xin lỗi gia đình vì sự bất tiện khi khu trượt nước chính và khu sóng nhân tạo đóng cửa mà không được thông báo trước.

Sau khi xem xét phản ánh, công viên đề xuất hoàn lại quý khách khoản tiền 480.000 đồng, được tính như sau:
- 4 khách × 2 khu bị đóng × 60.000 đồng = 480.000 đồng.
Chúng tôi ghi nhận lời khen của quý khách dành cho đội ngũ nhân viên cứu hộ và sẽ chuyển phản ánh đến bộ phận liên quan để cải thiện chất lượng dịch vụ.

Khoản hoàn tiền hiện cần được Giám đốc vận hành phê duyệt trước khi xác nhận chính thức.

Rất mong quý khách thông cảm và tiếp tục ủng hộ Công viên nước Sóng Xanh.

Trân trọng,

Bộ phận Chăm sóc khách hàng
Công viên nước Sóng Xanh




Lưu ý: Tổng đền bù là 480.000 đồng, vượt mức 400.000 đồng nên bắt buộc phải có Giám đốc vận hành phê duyệt.
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e61f-0940-83ec-a79e-81902a492fd5

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
(Dán câu trả lời của AI vào đây (bấm nút Copy dưới câu trả lời) – xoá dòng này)
```

**Link trò chuyện:**
