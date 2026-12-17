# Sổ học kinh nghiệm dự đoán giá cà phê

Cập nhật: 17/12/2026 10:02. Sổ giữ 60 ngày mốc gần nhất; mọi con số đo trên giá THẬT đã về, không con số nào do mô hình ngôn ngữ viết. Sai số tính bằng đ/kg (nội địa) hoặc USD/tấn (thế giới).

Đây là sổ nội bộ để cải thiện mô hình — không phải khuyến nghị mua bán.

## Trung bình 4 tỉnh

Đã ghi 22 mốc dự đoán, 21 mốc đã có giá thật để chấm.

### Sai số theo tầm dự đoán

| Tầm (ngày) | Số lần | Sai số TB | Đứng yên | Dải 90% phủ |
|---|---|---|---|---|
| 1 | 18 | 347 đ | 806 đ | 94% |
| 2 | 17 | 897 đ | 959 đ | 94% |
| 3 | 16 | 1.182 đ | 1.100 đ | 94% |
| 4 | 15 | 1.424 đ | 1.620 đ | 93% |
| 5 | 15 | 2.011 đ | 1.907 đ | 87% |
| 6 | 14 | 2.321 đ | 1.936 đ | 79% |
| 7 | 16 | 2.333 đ | 2.194 đ | 81% |

### Lớp xu hướng chậm (ngày 2–7)

Từ `tv-close-gemini-v12` các ngày 2–7 cộng thêm 0,5 × mức đổi trung bình mỗi ngày trên 20 phiên của chính chuỗi giá (từ `tv-close-gemini-v13`: 0,25 khi chuỗi vừa qua phiên sốc). Trên 20 mốc lớp có lên tiếng (90 lần chấm ngày 2–7): sai số TB **1.702 đ**, nếu bỏ lớp **1.660 đ**.
→ Lớp ngang với khi bỏ lớp (+42 đ, trong ngưỡng 3%). Giữ theo quyết định của user.

### Ngày-1: mô hình so với đứng yên

Trên 21 lần đo: sai số TB **411 đ**, đứng yên **790 đ**, đúng chiều 86%, dải 90% phủ 95%.
→ Mô hình **đang thắng** mốc đứng yên (−379 đ).

### Từng lớp giúp hay hại (ngày-1)

| Lớp | Có tiếng nói | Đúng chiều | Nếu bỏ lớp, sai số TB | Kết luận |
|---|---|---|---|---|
| truyền dẫn London | 18 | 100% | 804 đ | giúp (+393 đ) |
| dự đoán sàn London | 0 | — | 411 đ | chưa có tiếng nói |
| giá sàn đã chạy | 0 | — | 411 đ | chưa có tiếng nói |
| tín hiệu sàn | 0 | — | 411 đ | chưa có tiếng nói |
| xu hướng gần | 0 | — | 411 đ | chưa có tiếng nói |
| AI điều tiết | 0 | — | 411 đ | chưa có tiếng nói |
| xu hướng và mốc kỹ thuật từ nến | 0 | — | 411 đ | chưa có tiếng nói |
| cung cầu có dẫn nguồn | 0 | — | 411 đ | chưa có tiếng nói |
| các yếu tố thị trường đã qua kiểm định | 0 | — | 411 đ | chưa có tiếng nói |
| tỷ giá và thời tiết địa phương đã qua kiểm định | 0 | — | 411 đ | chưa có tiếng nói |

### Lớp đang đo BÓNG (chưa áp vào dự đoán)

**kỳ vọng của giới phân tích** — chỉ ĐO, dự đoán không dùng nhãn này; sổ tính "nếu áp thêm lớp này" bằng đúng hàm của bước ngày-1.
Trên 1 lần có nhãn (1 lần khác "đi ngang"): đúng chiều 0%; sai số TB thật **264 đ**, nếu áp thêm lớp này **307 đ**.
Luật chốt trước: cần ≥ 20 mẫu có nhãn khác "đi ngang" (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lớp đang đo BÓNG: đà riêng trong nước (ngày đầu)

Chỉ ĐO, dự đoán không dùng: cộng 0,5 × trung bình phần lệch (giá thật − giá dự đoán) của 20 mốc đã chấm liền trước vào dự đoán ngày đầu.
Trên 1 mốc từ ngày 17/11/2026: sai số TB thật **235 đ**, nếu áp thêm lớp này **191 đ**.
Cả sổ (1 mốc, gồm những mốc đã dùng lúc chọn lớp — không dùng để kết luận): 235 đ so với 191 đ nếu áp.
Luật chốt trước: cần ≥ 20 mốc từ ngày 17/11/2026 (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lời đầu: dự đoán lúc giá vừa về, sàn London chưa có phiên mới

Từ `tv-close-gemini-v9` bản này lấy mức sàn DỰ ĐOÁN thay cho "đứng yên vì sàn chưa đi thêm". Trên 17 mốc: sai số TB **859 đ**, đoán đứng yên **818 đ**, đúng chiều 56%; lời cuối (sáng hôm sau, sàn đã đi thật) của chính các mốc đó **352 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 17) rồi mới kết luận.

### Phân loại lỗi ngày-1

- đúng chiều, vừa: 11 lần
- bỏ lỡ cú đi: 4 lần
- đoán cú đi không xảy ra: 3 lần
- đúng chiều, non tay: 1 lần
- bỏ lỡ cú đi lớn: 1 lần
- đúng chiều, quá tay: 1 lần

Tỷ lệ truyền dẫn thực (giá trong nước chép bao nhiêu phần cú đi của sàn London, trung vị trên 18 ngày sàn đi ≥ +0,50%): **0,72**.

### Hiệu chỉnh hệ số truyền dẫn (beta)

Đang dùng **beta 0,7** (mặc định 0,5). giữ 0,7: tốt nhất trên lưới là 0,8 (MAE 466 so với 469) nhưng chưa vượt ngưỡng cải thiện 3%.

| beta | Sai số TB nếu dùng |
|---|---|
| 0,3 | 601 đ |
| 0,4 | 537 đ |
| 0,5 | 501 đ |
| 0,6 | 479 đ |
| 0,7 | 469 đ |
| 0,8 | 466 đ |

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
| Đắk Lắk | 21 | 392 đ | 790 đ | 86% | 95% |
| Lâm Đồng | 21 | 402 đ | 800 đ | 81% | 95% |
| Gia Lai | 21 | 392 đ | 800 đ | 86% | 95% |
| Đắk Nông | 21 | 450 đ | 800 đ | 76% | 95% |
| Robusta London | 21 | 7 USD | 47 USD | 100% | 90% |
| Arabica New York | 29 | 23 USD | 72 USD | 86% | 97% |

## Dự đoán sàn TRƯỚC PHIÊN (lời đầu của hai chuỗi sàn)

Bản dựng lúc bảng sàn vừa sang ngày, phiên tối nay chưa mở: chỉ có tín hiệu TradingView. Lời cuối (sáng hôm sau) lấy giá sàn đã chốt nên gần như đúng tuyệt đối — cột cuối để thấy phần chênh là thứ chỉ biết được khi phiên đã chạy.

| Chuỗi | Số mốc | Trước phiên: sai số TB | Đứng yên | Đúng chiều | Lời cuối |
|---|---|---|---|---|---|
| Robusta London | 20 | 48 USD | 48 USD | 65% | 8 USD |
| Arabica New York | 29 | 75 USD | 72 USD | 41% | 23 USD |

- Robusta London: → bản trước phiên ngang đoán đứng yên (0 USD, trong ngưỡng 3%). Giữ theo quyết định của user.
- Arabica New York: → bản trước phiên đang THUA đoán đứng yên (+3 USD, quá ngưỡng 3%): báo user xét bỏ tín hiệu TradingView khỏi bước trước phiên (đổi tên mô hình sàn).

## Cách đọc

- **Đứng yên** là sai số nếu chỉ đoán "ngày mai bằng hôm nay" — mốc đối chứng khó thắng nhất. Mô hình phải thắng cột này mới đáng giữ.
- **Nếu bỏ lớp** là sai số trung bình khi trừ phần đóng góp của lớp đó ra khỏi dự đoán, tính trên đúng đầu vào đã ghi lúc dự đoán. Lớn hơn sai số thật nghĩa là lớp đó đang giúp.
- **Dải 90% phủ** là tỷ lệ ngày giá thật rơi trong dải thấp–cao mô hình vẽ. Mục tiêu ~90%: thấp hơn nhiều là dải đang hẹp hơn sự thật.
- Hiệu chỉnh beta theo luật chốt trước: cần ≥ 20 mẫu có truyền dẫn, beta mới phải giảm sai số ≥ 3% so với beta đang dùng, và chỉ chọn trong lưới 0,3, 0,4, 0,5, 0,6, 0,7, 0,8.
