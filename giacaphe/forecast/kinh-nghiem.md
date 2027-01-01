# Sổ học kinh nghiệm dự đoán giá cà phê

Cập nhật: 02/01/2027 06:15. Sổ giữ 60 ngày mốc gần nhất; mọi con số đo trên giá THẬT đã về, không con số nào do mô hình ngôn ngữ viết. Sai số tính bằng đ/kg (nội địa) hoặc USD/tấn (thế giới).

Đây là sổ nội bộ để cải thiện mô hình — không phải khuyến nghị mua bán.

## Trung bình 4 tỉnh

Đã ghi 33 mốc dự đoán, 32 mốc đã có giá thật để chấm.

### Sai số theo tầm dự đoán

| Tầm (ngày) | Số lần | Sai số TB | Đứng yên | Dải 90% phủ |
|---|---|---|---|---|
| 1 | 26 | 282 đ | 727 đ | 96% |
| 2 | 25 | 756 đ | 944 đ | 96% |
| 3 | 24 | 1.086 đ | 1.179 đ | 96% |
| 4 | 23 | 1.420 đ | 1.630 đ | 96% |
| 5 | 22 | 1.960 đ | 1.918 đ | 91% |
| 6 | 23 | 2.277 đ | 2.009 đ | 87% |
| 7 | 27 | 2.489 đ | 2.204 đ | 89% |

### Lớp xu hướng chậm (ngày 2–7)

Từ `tv-close-gemini-v12` các ngày 2–7 cộng thêm 0,5 × mức đổi trung bình mỗi ngày trên 20 phiên của chính chuỗi giá (từ `tv-close-gemini-v13`: 0,25 khi chuỗi vừa qua phiên sốc). Trên 31 mốc lớp có lên tiếng (140 lần chấm ngày 2–7): sai số TB **1.697 đ**, nếu bỏ lớp **1.647 đ**.
→ Lớp đang HẠI (+50 đ so với khi bỏ lớp, quá ngưỡng 3%): báo user xét gỡ lớp xu hướng chậm (gỡ là đổi tên mô hình nội địa).

### Ngày-1: mô hình so với đứng yên

Trên 32 lần đo: sai số TB **341 đ**, đứng yên **694 đ**, đúng chiều 88%, dải 90% phủ 97%.
→ Mô hình **đang thắng** mốc đứng yên (−353 đ).

### Từng lớp giúp hay hại (ngày-1)

| Lớp | Có tiếng nói | Đúng chiều | Nếu bỏ lớp, sai số TB | Kết luận |
|---|---|---|---|---|
| truyền dẫn London | 27 | 100% | 719 đ | giúp (+378 đ) |
| dự đoán sàn London | 0 | — | 341 đ | chưa có tiếng nói |
| giá sàn đã chạy | 0 | — | 341 đ | chưa có tiếng nói |
| tín hiệu sàn | 0 | — | 341 đ | chưa có tiếng nói |
| xu hướng gần | 0 | — | 341 đ | chưa có tiếng nói |
| AI điều tiết | 0 | — | 341 đ | chưa có tiếng nói |
| xu hướng và mốc kỹ thuật từ nến | 0 | — | 341 đ | chưa có tiếng nói |
| cung cầu có dẫn nguồn | 0 | — | 341 đ | chưa có tiếng nói |
| các yếu tố thị trường đã qua kiểm định | 0 | — | 341 đ | chưa có tiếng nói |
| tỷ giá và thời tiết địa phương đã qua kiểm định | 0 | — | 341 đ | chưa có tiếng nói |

### Lớp đang đo BÓNG (chưa áp vào dự đoán)

**kỳ vọng của giới phân tích** — chỉ ĐO, dự đoán không dùng nhãn này; sổ tính "nếu áp thêm lớp này" bằng đúng hàm của bước ngày-1.
Trên 1 lần có nhãn (1 lần khác "đi ngang"): đúng chiều 0%; sai số TB thật **264 đ**, nếu áp thêm lớp này **307 đ**.
Luật chốt trước: cần ≥ 20 mẫu có nhãn khác "đi ngang" (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lớp đang đo BÓNG: đà riêng trong nước (ngày đầu)

Chỉ ĐO, dự đoán không dùng: cộng 0,5 × trung bình phần lệch (giá thật − giá dự đoán) của 20 mốc đã chấm liền trước vào dự đoán ngày đầu.
Trên 12 mốc từ ngày 17/11/2026: sai số TB thật **210 đ**, nếu áp thêm lớp này **206 đ**.
Cả sổ (12 mốc, gồm những mốc đã dùng lúc chọn lớp — không dùng để kết luận): 210 đ so với 206 đ nếu áp.
Luật chốt trước: cần ≥ 20 mốc từ ngày 17/11/2026 (hiện 12) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lời đầu: dự đoán lúc giá vừa về, sàn London chưa có phiên mới

Từ `tv-close-gemini-v9` bản này lấy mức sàn DỰ ĐOÁN thay cho "đứng yên vì sàn chưa đi thêm". Trên 27 mốc: sai số TB **773 đ**, đoán đứng yên **711 đ**, đúng chiều 54%; lời cuối (sáng hôm sau, sàn đã đi thật) của chính các mốc đó **296 đ**.
→ Lời đầu đang THUA đoán đứng yên (+62 đ, quá ngưỡng 3%): báo user xét lại — sửa mô hình dự đoán sàn, hoặc bỏ phần dự đoán sàn khỏi bước ngày-1 (đổi tên mô hình).

### Phân loại lỗi ngày-1

- đúng chiều, vừa: 17 lần
- bỏ lỡ cú đi: 5 lần
- đoán cú đi không xảy ra: 5 lần
- đúng chiều, non tay: 2 lần
- đúng chiều, quá tay: 2 lần
- bỏ lỡ cú đi lớn: 1 lần

Tỷ lệ truyền dẫn thực (giá trong nước chép bao nhiêu phần cú đi của sàn London, trung vị trên 27 ngày sàn đi ≥ +0,50%): **0,73**.

### Hiệu chỉnh hệ số truyền dẫn (beta)

Đang dùng **beta 0,8** (mặc định 0,5). giữ 0,8: tốt nhất trên lưới là 0,8 (MAE 324 so với 324) nhưng chưa vượt ngưỡng cải thiện 3%.

| beta | Sai số TB nếu dùng |
|---|---|
| 0,3 | 557 đ |
| 0,4 | 475 đ |
| 0,5 | 417 đ |
| 0,6 | 374 đ |
| 0,7 | 344 đ |
| 0,8 | 324 đ |

### Năm lỗi lớn nhất và lý do

- **28/11/2026** (mốc 27/11/2026), sai 1.303 đ:
  - Đúng chiều, non tay: giá đi +2.400 đ, dự đoán +1.097 đ.
  - Lớp truyền dẫn London đúng chiều (+1.096 đ), bớt được 1.096 đ sai số.
  - Giá trong nước chép 1,09 lần cú đi +3,12% của sàn (hệ số truyền dẫn đang dùng 0,5).
- **30/11/2026** (mốc 28/11/2026), sai 1.099 đ:
  - Bỏ lỡ cú đi lớn: giá đi +1.000 đ, dự đoán −99 đ.
  - Mốc và ngày chấm cách nhau 2 ngày (nguồn nghỉ).
- **07/12/2026** (mốc 05/12/2026), sai 802 đ:
  - Bỏ lỡ cú đi: giá đi +800 đ, dự đoán −2 đ.
  - Mốc và ngày chấm cách nhau 2 ngày (nguồn nghỉ).
- **08/12/2026** (mốc 07/12/2026), sai 781 đ:
  - Đúng chiều, vừa: giá đi −2.000 đ, dự đoán −1.219 đ.
  - Lớp truyền dẫn London đúng chiều (−1.219 đ), bớt được 1.219 đ sai số.
  - Giá trong nước chép 0,82 lần cú đi −3,31% của sàn (hệ số truyền dẫn đang dùng 0,5).
- **12/12/2026** (mốc 11/12/2026), sai 637 đ:
  - Đúng chiều, quá tay: giá đi −1.100 đ, dự đoán −1.737 đ.
  - Lớp truyền dẫn London đúng chiều (−1.737 đ), bớt được 463 đ sai số.
  - Giá trong nước chép 0,44 lần cú đi −3,50% của sàn (hệ số truyền dẫn đang dùng 0,7).

## Các chuỗi khác — ngày-1

| Chuỗi | Số lần | Sai số TB | Đứng yên | Đúng chiều | Dải 90% phủ |
|---|---|---|---|---|---|
| Đắk Lắk | 32 | 333 đ | 703 đ | 88% | 97% |
| Lâm Đồng | 32 | 350 đ | 706 đ | 81% | 97% |
| Gia Lai | 32 | 332 đ | 697 đ | 88% | 97% |
| Đắk Nông | 32 | 380 đ | 697 đ | 78% | 97% |
| Robusta London | 33 | 6 USD | 39 USD | 100% | 94% |
| Arabica New York | 41 | 22 USD | 78 USD | 90% | 95% |

## Dự đoán sàn TRƯỚC PHIÊN (lời đầu của hai chuỗi sàn)

Bản dựng lúc bảng sàn vừa sang ngày, phiên tối nay chưa mở: chỉ có tín hiệu TradingView. Lời cuối (sáng hôm sau) lấy giá sàn đã chốt nên gần như đúng tuyệt đối — cột cuối để thấy phần chênh là thứ chỉ biết được khi phiên đã chạy.

| Chuỗi | Số mốc | Trước phiên: sai số TB | Đứng yên | Đúng chiều | Lời cuối |
|---|---|---|---|---|---|
| Robusta London | 32 | 40 USD | 40 USD | 58% | 6 USD |
| Arabica New York | 41 | 85 USD | 78 USD | 38% | 22 USD |

- Robusta London: → bản trước phiên ngang đoán đứng yên (0 USD, trong ngưỡng 3%). Giữ theo quyết định của user.
- Arabica New York: → bản trước phiên đang THUA đoán đứng yên (+7 USD, quá ngưỡng 3%): báo user xét bỏ tín hiệu TradingView khỏi bước trước phiên (đổi tên mô hình sàn).

## Cách đọc

- **Đứng yên** là sai số nếu chỉ đoán "ngày mai bằng hôm nay" — mốc đối chứng khó thắng nhất. Mô hình phải thắng cột này mới đáng giữ.
- **Nếu bỏ lớp** là sai số trung bình khi trừ phần đóng góp của lớp đó ra khỏi dự đoán, tính trên đúng đầu vào đã ghi lúc dự đoán. Lớn hơn sai số thật nghĩa là lớp đó đang giúp.
- **Dải 90% phủ** là tỷ lệ ngày giá thật rơi trong dải thấp–cao mô hình vẽ. Mục tiêu ~90%: thấp hơn nhiều là dải đang hẹp hơn sự thật.
- Hiệu chỉnh beta theo luật chốt trước: cần ≥ 20 mẫu có truyền dẫn, beta mới phải giảm sai số ≥ 3% so với beta đang dùng, và chỉ chọn trong lưới 0,3, 0,4, 0,5, 0,6, 0,7, 0,8.
