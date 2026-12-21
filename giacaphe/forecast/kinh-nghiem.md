# Sổ học kinh nghiệm dự đoán giá cà phê

Cập nhật: 22/12/2026 06:15. Sổ giữ 60 ngày mốc gần nhất; mọi con số đo trên giá THẬT đã về, không con số nào do mô hình ngôn ngữ viết. Sai số tính bằng đ/kg (nội địa) hoặc USD/tấn (thế giới).

Đây là sổ nội bộ để cải thiện mô hình — không phải khuyến nghị mua bán.

## Trung bình 4 tỉnh

Đã ghi 25 mốc dự đoán, 24 mốc đã có giá thật để chấm.

### Sai số theo tầm dự đoán

| Tầm (ngày) | Số lần | Sai số TB | Đứng yên | Dải 90% phủ |
|---|---|---|---|---|
| 1 | 20 | 323 đ | 800 đ | 95% |
| 2 | 20 | 867 đ | 980 đ | 95% |
| 3 | 19 | 1.201 đ | 1.200 đ | 95% |
| 4 | 18 | 1.534 đ | 1.667 đ | 94% |
| 5 | 17 | 2.131 đ | 1.976 đ | 88% |
| 6 | 16 | 2.391 đ | 1.975 đ | 81% |
| 7 | 19 | 2.577 đ | 2.153 đ | 84% |

### Lớp xu hướng chậm (ngày 2–7)

Từ `tv-close-gemini-v12` các ngày 2–7 cộng thêm 0,5 × mức đổi trung bình mỗi ngày trên 20 phiên của chính chuỗi giá (từ `tv-close-gemini-v13`: 0,25 khi chuỗi vừa qua phiên sốc). Trên 23 mốc lớp có lên tiếng (105 lần chấm ngày 2–7): sai số TB **1.796 đ**, nếu bỏ lớp **1.727 đ**.
→ Lớp đang HẠI (+69 đ so với khi bỏ lớp, quá ngưỡng 3%): báo user xét gỡ lớp xu hướng chậm (gỡ là đổi tên mô hình nội địa).

### Ngày-1: mô hình so với đứng yên

Trên 24 lần đo: sai số TB **380 đ**, đứng yên **767 đ**, đúng chiều 88%, dải 90% phủ 96%.
→ Mô hình **đang thắng** mốc đứng yên (−387 đ).

### Từng lớp giúp hay hại (ngày-1)

| Lớp | Có tiếng nói | Đúng chiều | Nếu bỏ lớp, sai số TB | Kết luận |
|---|---|---|---|---|
| truyền dẫn London | 20 | 100% | 777 đ | giúp (+397 đ) |
| dự đoán sàn London | 0 | — | 380 đ | chưa có tiếng nói |
| giá sàn đã chạy | 0 | — | 380 đ | chưa có tiếng nói |
| tín hiệu sàn | 0 | — | 380 đ | chưa có tiếng nói |
| xu hướng gần | 0 | — | 380 đ | chưa có tiếng nói |
| AI điều tiết | 0 | — | 380 đ | chưa có tiếng nói |
| xu hướng và mốc kỹ thuật từ nến | 0 | — | 380 đ | chưa có tiếng nói |
| cung cầu có dẫn nguồn | 0 | — | 380 đ | chưa có tiếng nói |
| các yếu tố thị trường đã qua kiểm định | 0 | — | 380 đ | chưa có tiếng nói |
| tỷ giá và thời tiết địa phương đã qua kiểm định | 0 | — | 380 đ | chưa có tiếng nói |

### Lớp đang đo BÓNG (chưa áp vào dự đoán)

**kỳ vọng của giới phân tích** — chỉ ĐO, dự đoán không dùng nhãn này; sổ tính "nếu áp thêm lớp này" bằng đúng hàm của bước ngày-1.
Trên 1 lần có nhãn (1 lần khác "đi ngang"): đúng chiều 0%; sai số TB thật **264 đ**, nếu áp thêm lớp này **307 đ**.
Luật chốt trước: cần ≥ 20 mẫu có nhãn khác "đi ngang" (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lớp đang đo BÓNG: đà riêng trong nước (ngày đầu)

Chỉ ĐO, dự đoán không dùng: cộng 0,5 × trung bình phần lệch (giá thật − giá dự đoán) của 20 mốc đã chấm liền trước vào dự đoán ngày đầu.
Trên 4 mốc từ ngày 17/11/2026: sai số TB thật **181 đ**, nếu áp thêm lớp này **163 đ**.
Cả sổ (4 mốc, gồm những mốc đã dùng lúc chọn lớp — không dùng để kết luận): 181 đ so với 163 đ nếu áp.
Luật chốt trước: cần ≥ 20 mốc từ ngày 17/11/2026 (hiện 4) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lời đầu: dự đoán lúc giá vừa về, sàn London chưa có phiên mới

Từ `tv-close-gemini-v9` bản này lấy mức sàn DỰ ĐOÁN thay cho "đứng yên vì sàn chưa đi thêm". Trên 19 mốc: sai số TB **882 đ**, đoán đứng yên **811 đ**, đúng chiều 53%; lời cuối (sáng hôm sau, sàn đã đi thật) của chính các mốc đó **326 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 19) rồi mới kết luận.

### Phân loại lỗi ngày-1

- đúng chiều, vừa: 13 lần
- bỏ lỡ cú đi: 5 lần
- đoán cú đi không xảy ra: 3 lần
- đúng chiều, non tay: 1 lần
- bỏ lỡ cú đi lớn: 1 lần
- đúng chiều, quá tay: 1 lần

Tỷ lệ truyền dẫn thực (giá trong nước chép bao nhiêu phần cú đi của sàn London, trung vị trên 20 ngày sàn đi ≥ +0,50%): **0,68**.

### Hiệu chỉnh hệ số truyền dẫn (beta)

Đang dùng **beta 0,7** (mặc định 0,5). giữ 0,7: tốt nhất trên lưới là 0,8 (MAE 425 so với 432) nhưng chưa vượt ngưỡng cải thiện 3%.

| beta | Sai số TB nếu dùng |
|---|---|
| 0,3 | 605 đ |
| 0,4 | 534 đ |
| 0,5 | 484 đ |
| 0,6 | 450 đ |
| 0,7 | 432 đ |
| 0,8 | 425 đ |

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
| Đắk Lắk | 24 | 363 đ | 767 đ | 88% | 96% |
| Lâm Đồng | 24 | 367 đ | 779 đ | 83% | 96% |
| Gia Lai | 24 | 363 đ | 775 đ | 88% | 96% |
| Đắk Nông | 24 | 411 đ | 775 đ | 79% | 96% |
| Robusta London | 25 | 7 USD | 46 USD | 100% | 92% |
| Arabica New York | 33 | 24 USD | 74 USD | 88% | 94% |

## Dự đoán sàn TRƯỚC PHIÊN (lời đầu của hai chuỗi sàn)

Bản dựng lúc bảng sàn vừa sang ngày, phiên tối nay chưa mở: chỉ có tín hiệu TradingView. Lời cuối (sáng hôm sau) lấy giá sàn đã chốt nên gần như đúng tuyệt đối — cột cuối để thấy phần chênh là thứ chỉ biết được khi phiên đã chạy.

| Chuỗi | Số mốc | Trước phiên: sai số TB | Đứng yên | Đúng chiều | Lời cuối |
|---|---|---|---|---|---|
| Robusta London | 24 | 47 USD | 47 USD | 62% | 8 USD |
| Arabica New York | 33 | 81 USD | 74 USD | 42% | 24 USD |

- Robusta London: → bản trước phiên ngang đoán đứng yên (0 USD, trong ngưỡng 3%). Giữ theo quyết định của user.
- Arabica New York: → bản trước phiên đang THUA đoán đứng yên (+7 USD, quá ngưỡng 3%): báo user xét bỏ tín hiệu TradingView khỏi bước trước phiên (đổi tên mô hình sàn).

## Cách đọc

- **Đứng yên** là sai số nếu chỉ đoán "ngày mai bằng hôm nay" — mốc đối chứng khó thắng nhất. Mô hình phải thắng cột này mới đáng giữ.
- **Nếu bỏ lớp** là sai số trung bình khi trừ phần đóng góp của lớp đó ra khỏi dự đoán, tính trên đúng đầu vào đã ghi lúc dự đoán. Lớn hơn sai số thật nghĩa là lớp đó đang giúp.
- **Dải 90% phủ** là tỷ lệ ngày giá thật rơi trong dải thấp–cao mô hình vẽ. Mục tiêu ~90%: thấp hơn nhiều là dải đang hẹp hơn sự thật.
- Hiệu chỉnh beta theo luật chốt trước: cần ≥ 20 mẫu có truyền dẫn, beta mới phải giảm sai số ≥ 3% so với beta đang dùng, và chỉ chọn trong lưới 0,3, 0,4, 0,5, 0,6, 0,7, 0,8.
