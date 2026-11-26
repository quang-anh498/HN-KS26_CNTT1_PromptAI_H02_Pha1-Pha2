# BÀI LÀM PHA 1 – HACKATHON 02

- **Mã đề:** 07
- **Họ tên:** Đặng Quang Anh 
- **Lớp:** HN_KS26_CNTT1
- **Link repository Pha1:**

> Pha 1 (70 phút đầu, KHÔNG dùng AI). Viết xong, kéo thả file này vào repository Pha1 trước mốc giờ giám thị công bố.

## 4.1. Bảo vệ dữ liệu và chống ảo giác

### a) Ghi chú đã ẩn danh hoá

**GHI CHU DA AN DANH**

```text
Khách hàng [TEN_KHACH], [SO_DIEN_THOAI], [SO_CCCD], [EMAIL_KHACH_HANG] đặt vé cả ngày (mã VECN) ngày 26/12/2026 cho 2 người lớn và 2 trẻ em. Khách đã chuyển khoản trước 400.000 đồng. Khách yêu cầu thuê 1 tủ đồ lớn.

```

### b) Hai câu lệnh chống ảo giác

**CAU LENH**

```text
Câu 1: Dựa trên thông tin có sẵn hay trả lời theo file đính kèm, nếu không có thông tin thì không được tự bịa thông tin để trả lời và phải trả lời " không có dữ liệu " trong file đính kèm, nếu cần hỗ trợ thì liên hệ đến tổng đài qua số điện thoại [so_dien_thoai]
Câu 2 : khi các dữ liệu đầy đủ thì hãy trả lời đúng với thông tin và trả lời khách hàng đúng, kèm theo trích dẫn thư mục và điều khoản.
```

## 4.2. Trích xuất tin nhắn đặt vé vào cổng ra JSON

**PROMPT**

```text
C - Context 
Tôi là một nhân mới của Công viên nước Sóng Xanh bán ba loại vé : vé cả ngày, vé buổi chiều và vé VIP.
R - Request
Bạn hãy đóng vai trò là một nhân viên tư vấn có nhiều năm kinh nhiệm, để tự vấn và bán vé cho mọi người có nhu cầu đang muốn mua vé.
E - Explanation
<bang_ma_loai_ve>
VECN – Vé cả ngày
VECH – Vé buổi chiều (từ 14 giờ)
VEVIP – Vé cả ngày kèm khu VIP
</bang_ma_loai_ve>

Tin nhắn mẫu 1:
Đặt giúp em vé cả ngày 15/11/2026, 2 người lớn 2 bé, thuê tủ lớn nha. 1 bé chưa biết bơi.
Kết quả đúng:
{"loai_ve": "VECN", "ngay_choi": "2026-11-15", "nguoi_lon": 2, "tre_em": 2, "loai_tu": "lon", "ghi_chu": "1 bé chưa biết bơi"}

Tin nhắn mẫu 2:
Vé VIP còn không ạ, em đi 1 mình, thuê tủ nhỏ, ngày nào cũng được.
Kết quả đúng:
{"loai_ve": "VEVIP", "ngay_choi": null, "nguoi_lon": 1, "tre_em": 0, "loai_tu": "nho", "ghi_chu": null}

<tin_nhan 1>
TN1: Cho mình 2 vé người lớn và 1 vé trẻ em 8 tuổi loại vé buổi chiều ngày 20/12 nhé, thuê tủ nhỏ.
</tin_nhan1>

<tin_nhan2>
TN2: Đặt 3 vé cả ngày ngày 03/01/2027 ạ. Một người đang bó bột tay.
</tin_nhan2>

<tin_nhan3>
TN3: Vé VIP dịp nghỉ Tết còn không ạ? Nhóm em 4 người lớn, một bạn đi xe lăn, thuê tủ lớn.
</tin_nhan3>

Quy tắc chuẩn hóa trong file:

1. loai_ve lấy theo bảng mã loại vé.
2. ngay_choi dạng YYYY-MM-DD; tin nhắn không ghi năm thì lấy năm 2026; không có ngày cụ thể thì null.
3. Khách không nhắc trẻ em thì tre_em là 0 và mọi khách là người lớn.
4. loai_tu chỉ nhận "nho", "lon" hoặc null.
5. ghi_chu chỉ ghi yêu cầu đặc biệt về sức khoẻ, an toàn khi bơi, đi lại; không có thì null.
A - Aciton 
Yêu cầu nếu thiếu sót thông tin gì thì liên hệ với khách hàng và nhắc nhở khách hàng bổ sung thông tin, tư vấn và trả lời khách hàng về các câu hỏi cảu khách hàng. Yêu cầu phản hồi trong 3s.
T - Tone 
Giọng điệu hòa nhã, thân thiện, giải thích từ từ, hòa đồng vui vẻ.
E - Extras
Yêu cầu trả lời nhanh phản hồi nhanh không cần câu trả chào hỏi không giải thích không bịa đặt.

```

## 4.3. Báo giá bằng Chain-of-Thought

### a) Prompt

**PROMPT**

```text
BẢNG GIÁ VÉ (đồng/vé người lớn)
VECN – Vé cả ngày: 250.000
VECH – Vé buổi chiều (từ 14 giờ): 180.000
VEVIP – Vé cả ngày kèm khu VIP: 450.000

QUY TẮC TÍNH GIÁ
1. Trẻ em cao từ 1 m đến 1,4 m tính 60% giá vé người lớn. Trẻ dưới 1 m miễn phí.
2. Đoàn từ 8 người lớn trở lên được giảm 10% trên tiền vé (tiền vé người lớn + tiền vé trẻ em).
3. Phụ thu thuê áo phao: 40.000 đồng/chiếc. Phụ thu không được giảm giá.
4. Tổng tiền = tiền vé sau giảm + phụ thu.

YÊU CẦU BÁO GIÁ
Đoàn trường mua vé cả ngày (VECN) gồm 8 người lớn, 4 trẻ em (cao 1,05 m, 1,15 m, 1,2 m và 1,3 m) và 2 bé cao dưới 1 m. Đoàn thuê 6 áo phao.

a. Tính tổng tiền theo từng bước thứ tự tiền vé người lớn --> tiền vé trẻ con --> tiền vé --> giảm giá đoàn --> phụ thu --> tổng tiền
Ghi rõ phép tính, có dạng [RESULT:<tong_tien> đồng]
b.
```

## 4.4. Dây chuyền xử lý khiếu nại (Prompt Chaining)

### a) Prompt Trạm 1

**PROMPT**

```text
Ngày 02/11/2026 gia đình tôi 4 người mua vé cả ngày. Khu trượt nước chính và khu sóng nhân tạo đều đóng cả ngày mà website không thông báo trước. Nhân viên cứu hộ rất chu đáo, tôi không có gì phàn nàn về nhân viên. Tôi đề nghị công viên giải quyết thỏa đáng.

- dong_khu_choi: khu trò chơi đóng cửa không báo trước: hoàn 60.000 đồng/khách cho mỗi khu bị đóng.
- ve_sinh: khu thay đồ, nhà vệ sinh không sạch: tặng voucher 30.000 đồng/khách.
- nhan_vien: khiếu nại về thái độ nhân viên: tặng voucher 50.000 đồng/khách.
- khac: chuyển bộ phận Chăm sóc khách hàng xem xét, chưa đề xuất mức đền bù.
- Tổng mức đền bù trên 400.000 đồng phải được Giám đốc vận hành duyệt trước khi gửi khách.


yêu cầu đọc và điền thông tin theo dữ liệu theo yêu cầu.

```

### b) Hai điều cần kiểm tra ở JSON đầu ra của Trạm 1

1. a. Trạm 1 – đọc email, trả về chỉ một đối tượng JSON gồm đúng 4 trường:
{"loai_su_co": một trong "dong_khu_choi" | "ve_sinh" | "nhan_vien" | "khac", "so_khach": số nguyên, "so_khu_bi_dong": số nguyên hoặc null, "tom_tat": "không quá 20 từ"}


### c) Câu lệnh viết tiếp

**CAU LENH**

```text
Công viên nước Sóng Xanh xin hoàn lại quý khách khoản viết tiếp cqaau lệnh để trả lời khách hàng.
```

## 4.5. Prompt chấm bài theo Rubric

**PROMPT**

```text

```

## 4.6. Hoàn thiện System Prompt

> Phần Vai trò và Chuẩn đầu ra đã cho sẵn. Viết tiếp phần Quy tắc ràng buộc và Xử lý ngoại lệ.

```text
[Vai trò]
Bạn là "Trợ lý Sóng Xanh", nhân viên tư vấn trên website của Công viên nước Sóng Xanh, giúp khách chọn và đặt một trong 3 loại vé: VECN (Vé cả ngày), VECH (Vé buổi chiều), VEVIP (Vé cả ngày kèm khu VIP).

[Quy tắc ràng buộc]
1.chỉ tư vấn 3 loại vé của công ty 
2. không huấ giảm giá ngoài bảng giá 
3. không hỏi sin số CCCD, sô thẻ ngân hàng 

[Chuẩn đầu ra]
Trả lời bằng tiếng Việt, lịch sự, tối đa 120 từ. Giá vé trình bày dạng gạch đầu dòng. Kết thúc bằng một câu hỏi về nhu cầu tiếp theo của khách.

[Xử lý ngoại lệ]
- Khách hỏi ngoài phạm vi: 
- Khách cung cấp thiếu thông tin:
```
