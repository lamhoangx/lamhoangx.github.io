# Sổ học kinh nghiệm dự đoán giá cà phê

Cập nhật: 05/12/2026 06:15. Sổ giữ 60 ngày mốc gần nhất; mọi con số đo trên giá THẬT đã về, không con số nào do mô hình ngôn ngữ viết. Sai số tính bằng đ/kg (nội địa) hoặc USD/tấn (thế giới).

Đây là sổ nội bộ để cải thiện mô hình — không phải khuyến nghị mua bán.

## Trung bình 4 tỉnh

Đã ghi 11 mốc dự đoán, 10 mốc đã có giá thật để chấm.

### Sai số theo tầm dự đoán

| Tầm (ngày) | Số lần | Sai số TB | Đứng yên | Dải 90% phủ |
|---|---|---|---|---|
| 1 | 9 | 347 đ | 722 đ | 89% |
| 2 | 8 | 929 đ | 950 đ | 88% |
| 3 | 7 | 1.506 đ | 1.486 đ | 86% |
| 4 | 6 | 2.392 đ | 1.917 đ | 83% |
| 5 | 5 | 3.981 đ | 2.600 đ | 60% |
| 6 | 5 | 4.563 đ | 2.840 đ | 40% |
| 7 | 5 | 5.338 đ | 3.060 đ | 40% |

### Lớp xu hướng chậm (ngày 2–7)

Từ `tv-close-gemini-v12` các ngày 2–7 cộng thêm 0,5 × mức đổi trung bình mỗi ngày trên 20 phiên của chính chuỗi giá (từ `tv-close-gemini-v13`: 0,25 khi chuỗi vừa qua phiên sốc). Trên 9 mốc lớp có lên tiếng (35 lần chấm ngày 2–7): sai số TB **2.875 đ**, nếu bỏ lớp **2.279 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 9) rồi mới kết luận.

### Ngày-1: mô hình so với đứng yên

Trên 10 lần đo: sai số TB **422 đ**, đứng yên **750 đ**, đúng chiều 90%, dải 90% phủ 90%.
→ Mô hình **đang thắng** mốc đứng yên (−328 đ).

### Từng lớp giúp hay hại (ngày-1)

| Lớp | Có tiếng nói | Đúng chiều | Nếu bỏ lớp, sai số TB | Kết luận |
|---|---|---|---|---|
| truyền dẫn London | 9 | 100% | 760 đ | giúp (+338 đ) |
| dự đoán sàn London | 0 | — | 422 đ | chưa có tiếng nói |
| giá sàn đã chạy | 0 | — | 422 đ | chưa có tiếng nói |
| tín hiệu sàn | 0 | — | 422 đ | chưa có tiếng nói |
| xu hướng gần | 0 | — | 422 đ | chưa có tiếng nói |
| AI điều tiết | 0 | — | 422 đ | chưa có tiếng nói |
| xu hướng và mốc kỹ thuật từ nến | 0 | — | 422 đ | chưa có tiếng nói |
| cung cầu có dẫn nguồn | 0 | — | 422 đ | chưa có tiếng nói |
| các yếu tố thị trường đã qua kiểm định | 0 | — | 422 đ | chưa có tiếng nói |
| tỷ giá và thời tiết địa phương đã qua kiểm định | 0 | — | 422 đ | chưa có tiếng nói |

### Lớp đang đo BÓNG (chưa áp vào dự đoán)

**kỳ vọng của giới phân tích** — chỉ ĐO, dự đoán không dùng nhãn này; sổ tính "nếu áp thêm lớp này" bằng đúng hàm của bước ngày-1.
Trên 1 lần có nhãn (1 lần khác "đi ngang"): đúng chiều 0%; sai số TB thật **264 đ**, nếu áp thêm lớp này **307 đ**.
Luật chốt trước: cần ≥ 20 mẫu có nhãn khác "đi ngang" (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lời đầu: dự đoán lúc giá vừa về, sàn London chưa có phiên mới

Từ `tv-close-gemini-v9` bản này lấy mức sàn DỰ ĐOÁN thay cho "đứng yên vì sàn chưa đi thêm". Trên 8 mốc: sai số TB **756 đ**, đoán đứng yên **738 đ**, đúng chiều 43%; lời cuối (sáng hôm sau, sàn đã đi thật) của chính các mốc đó **358 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 8) rồi mới kết luận.

### Phân loại lỗi ngày-1

- đúng chiều, vừa: 6 lần
- bỏ lỡ cú đi: 1 lần
- đúng chiều, non tay: 1 lần
- bỏ lỡ cú đi lớn: 1 lần
- đoán cú đi không xảy ra: 1 lần

Tỷ lệ truyền dẫn thực (giá trong nước chép bao nhiêu phần cú đi của sàn London, trung vị trên 9 ngày sàn đi ≥ +0,50%): **0,80**.

### Hiệu chỉnh hệ số truyền dẫn (beta)

Đang dùng **beta 0,5** (mặc định 0,5). giữ 0,5: tốt nhất trên lưới là 0,5 (MAE 487 so với 487) nhưng chưa vượt ngưỡng cải thiện 3%.

| beta | Sai số TB nếu dùng |
|---|---|
| 0,3 | 574 đ |
| 0,4 | 520 đ |
| 0,5 | 487 đ |
| 0,6 | 489 đ |
| 0,7 | 507 đ |
| 0,8 | 532 đ |

### Năm lỗi lớn nhất và lý do

- **28/11/2026** (mốc 27/11/2026), sai 1.303 đ:
  - Đúng chiều, non tay: giá đi +2.400 đ, dự đoán +1.097 đ.
  - Lớp truyền dẫn London đúng chiều (+1.096 đ), bớt được 1.096 đ sai số.
  - Giá trong nước chép 1,09 lần cú đi +3,12% của sàn (hệ số truyền dẫn đang dùng 0,5).
- **30/11/2026** (mốc 28/11/2026), sai 1.099 đ:
  - Bỏ lỡ cú đi lớn: giá đi +1.000 đ, dự đoán −99 đ.
  - Mốc và ngày chấm cách nhau 2 ngày (nguồn nghỉ).
- **25/11/2026** (mốc 24/11/2026), sai 489 đ:
  - Đúng chiều, vừa: giá đi −1.000 đ, dự đoán −511 đ.
  - Lớp truyền dẫn London đúng chiều (−511 đ), bớt được 511 đ sai số.
  - Giá trong nước chép 0,98 lần cú đi −1,44% của sàn (hệ số truyền dẫn đang dùng 0,5).
- **01/12/2026** (mốc 30/11/2026), sai 351 đ:
  - Đoán cú đi không xảy ra: giá đi +100 đ, dự đoán +451 đ.
  - Giá trong nước chép 0,11 lần cú đi +1,22% của sàn (hệ số truyền dẫn đang dùng 0,5).
- **24/11/2026** (mốc 23/11/2026), sai 264 đ:
  - Đúng chiều, vừa: giá đi −600 đ, dự đoán −336 đ.
  - Lớp truyền dẫn London đúng chiều (−336 đ), bớt được 336 đ sai số.
  - Giá trong nước chép 0,89 lần cú đi −0,94% của sàn (hệ số truyền dẫn đang dùng 0,5).

## Các chuỗi khác — ngày-1

| Chuỗi | Số lần | Sai số TB | Đứng yên | Đúng chiều | Dải 90% phủ |
|---|---|---|---|---|---|
| Đắk Lắk | 10 | 402 đ | 770 đ | 90% | 90% |
| Lâm Đồng | 10 | 393 đ | 700 đ | 80% | 90% |
| Gia Lai | 10 | 402 đ | 770 đ | 90% | 90% |
| Đắk Nông | 10 | 442 đ | 730 đ | 80% | 90% |
| Robusta London | 11 | 3 USD | 39 USD | 100% | 100% |
| Arabica New York | 19 | 18 USD | 88 USD | 95% | 100% |

## Dự đoán sàn TRƯỚC PHIÊN (lời đầu của hai chuỗi sàn)

Bản dựng lúc bảng sàn vừa sang ngày, phiên tối nay chưa mở: chỉ có tín hiệu TradingView. Lời cuối (sáng hôm sau) lấy giá sàn đã chốt nên gần như đúng tuyệt đối — cột cuối để thấy phần chênh là thứ chỉ biết được khi phiên đã chạy.

| Chuỗi | Số mốc | Trước phiên: sai số TB | Đứng yên | Đúng chiều | Lời cuối |
|---|---|---|---|---|---|
| Robusta London | 10 | 42 USD | 40 USD | 60% | 4 USD |
| Arabica New York | 19 | 91 USD | 88 USD | 44% | 18 USD |

- Robusta London: luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 10) rồi mới kết luận.
- Arabica New York: luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 19) rồi mới kết luận.

## Cách đọc

- **Đứng yên** là sai số nếu chỉ đoán "ngày mai bằng hôm nay" — mốc đối chứng khó thắng nhất. Mô hình phải thắng cột này mới đáng giữ.
- **Nếu bỏ lớp** là sai số trung bình khi trừ phần đóng góp của lớp đó ra khỏi dự đoán, tính trên đúng đầu vào đã ghi lúc dự đoán. Lớn hơn sai số thật nghĩa là lớp đó đang giúp.
- **Dải 90% phủ** là tỷ lệ ngày giá thật rơi trong dải thấp–cao mô hình vẽ. Mục tiêu ~90%: thấp hơn nhiều là dải đang hẹp hơn sự thật.
- Hiệu chỉnh beta theo luật chốt trước: cần ≥ 20 mẫu có truyền dẫn, beta mới phải giảm sai số ≥ 3% so với beta đang dùng, và chỉ chọn trong lưới 0,3, 0,4, 0,5, 0,6, 0,7, 0,8.
