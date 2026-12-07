# Sổ học kinh nghiệm dự đoán giá cà phê

Cập nhật: 08/12/2026 06:15. Sổ giữ 60 ngày mốc gần nhất; mọi con số đo trên giá THẬT đã về, không con số nào do mô hình ngôn ngữ viết. Sai số tính bằng đ/kg (nội địa) hoặc USD/tấn (thế giới).

Đây là sổ nội bộ để cải thiện mô hình — không phải khuyến nghị mua bán.

## Trung bình 4 tỉnh

Đã ghi 13 mốc dự đoán, 12 mốc đã có giá thật để chấm.

### Sai số theo tầm dự đoán

| Tầm (ngày) | Số lần | Sai số TB | Đứng yên | Dải 90% phủ |
|---|---|---|---|---|
| 1 | 10 | 341 đ | 700 đ | 90% |
| 2 | 10 | 869 đ | 940 đ | 90% |
| 3 | 9 | 1.319 đ | 1.244 đ | 89% |
| 4 | 8 | 1.912 đ | 1.588 đ | 88% |
| 5 | 7 | 3.023 đ | 2.029 đ | 71% |
| 6 | 6 | 4.050 đ | 2.400 đ | 50% |
| 7 | 7 | 4.155 đ | 2.214 đ | 57% |

### Lớp xu hướng chậm (ngày 2–7)

Từ `tv-close-gemini-v12` các ngày 2–7 cộng thêm 0,5 × mức đổi trung bình mỗi ngày trên 20 phiên của chính chuỗi giá (từ `tv-close-gemini-v13`: 0,25 khi chuỗi vừa qua phiên sốc). Trên 11 mốc lớp có lên tiếng (45 lần chấm ngày 2–7): sai số TB **2.411 đ**, nếu bỏ lớp **1.894 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 11) rồi mới kết luận.

### Ngày-1: mô hình so với đứng yên

Trên 12 lần đo: sai số TB **443 đ**, đứng yên **733 đ**, đúng chiều 83%, dải 90% phủ 92%.
→ Mô hình **đang thắng** mốc đứng yên (−290 đ).

### Từng lớp giúp hay hại (ngày-1)

| Lớp | Có tiếng nói | Đúng chiều | Nếu bỏ lớp, sai số TB | Kết luận |
|---|---|---|---|---|
| truyền dẫn London | 10 | 100% | 742 đ | giúp (+299 đ) |
| dự đoán sàn London | 0 | — | 443 đ | chưa có tiếng nói |
| giá sàn đã chạy | 0 | — | 443 đ | chưa có tiếng nói |
| tín hiệu sàn | 0 | — | 443 đ | chưa có tiếng nói |
| xu hướng gần | 0 | — | 443 đ | chưa có tiếng nói |
| AI điều tiết | 0 | — | 443 đ | chưa có tiếng nói |
| xu hướng và mốc kỹ thuật từ nến | 0 | — | 443 đ | chưa có tiếng nói |
| cung cầu có dẫn nguồn | 0 | — | 443 đ | chưa có tiếng nói |
| các yếu tố thị trường đã qua kiểm định | 0 | — | 443 đ | chưa có tiếng nói |
| tỷ giá và thời tiết địa phương đã qua kiểm định | 0 | — | 443 đ | chưa có tiếng nói |

### Lớp đang đo BÓNG (chưa áp vào dự đoán)

**kỳ vọng của giới phân tích** — chỉ ĐO, dự đoán không dùng nhãn này; sổ tính "nếu áp thêm lớp này" bằng đúng hàm của bước ngày-1.
Trên 1 lần có nhãn (1 lần khác "đi ngang"): đúng chiều 0%; sai số TB thật **264 đ**, nếu áp thêm lớp này **307 đ**.
Luật chốt trước: cần ≥ 20 mẫu có nhãn khác "đi ngang" (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lời đầu: dự đoán lúc giá vừa về, sàn London chưa có phiên mới

Từ `tv-close-gemini-v9` bản này lấy mức sàn DỰ ĐOÁN thay cho "đứng yên vì sàn chưa đi thêm". Trên 9 mốc: sai số TB **722 đ**, đoán đứng yên **711 đ**, đúng chiều 50%; lời cuối (sáng hôm sau, sàn đã đi thật) của chính các mốc đó **350 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 9) rồi mới kết luận.

### Phân loại lỗi ngày-1

- đúng chiều, vừa: 6 lần
- bỏ lỡ cú đi: 3 lần
- đúng chiều, non tay: 1 lần
- bỏ lỡ cú đi lớn: 1 lần
- đoán cú đi không xảy ra: 1 lần

Tỷ lệ truyền dẫn thực (giá trong nước chép bao nhiêu phần cú đi của sàn London, trung vị trên 10 ngày sàn đi ≥ +0,50%): **0,71**.

### Hiệu chỉnh hệ số truyền dẫn (beta)

Đang dùng **beta 0,5** (mặc định 0,5). giữ 0,5: tốt nhất trên lưới là 0,6 (MAE 494 so với 503) nhưng chưa vượt ngưỡng cải thiện 3%.

| beta | Sai số TB nếu dùng |
|---|---|
| 0,3 | 582 đ |
| 0,4 | 531 đ |
| 0,5 | 503 đ |
| 0,6 | 494 đ |
| 0,7 | 497 đ |
| 0,8 | 507 đ |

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
- **25/11/2026** (mốc 24/11/2026), sai 489 đ:
  - Đúng chiều, vừa: giá đi −1.000 đ, dự đoán −511 đ.
  - Lớp truyền dẫn London đúng chiều (−511 đ), bớt được 511 đ sai số.
  - Giá trong nước chép 0,98 lần cú đi −1,44% của sàn (hệ số truyền dẫn đang dùng 0,5).
- **01/12/2026** (mốc 30/11/2026), sai 351 đ:
  - Đoán cú đi không xảy ra: giá đi +100 đ, dự đoán +451 đ.
  - Giá trong nước chép 0,11 lần cú đi +1,22% của sàn (hệ số truyền dẫn đang dùng 0,5).

## Các chuỗi khác — ngày-1

| Chuỗi | Số lần | Sai số TB | Đứng yên | Đúng chiều | Dải 90% phủ |
|---|---|---|---|---|---|
| Đắk Lắk | 12 | 426 đ | 750 đ | 83% | 92% |
| Lâm Đồng | 12 | 428 đ | 700 đ | 75% | 92% |
| Gia Lai | 12 | 426 đ | 750 đ | 83% | 92% |
| Đắk Nông | 12 | 476 đ | 733 đ | 75% | 92% |
| Robusta London | 13 | 12 USD | 50 USD | 100% | 85% |
| Arabica New York | 21 | 18 USD | 80 USD | 95% | 100% |

## Dự đoán sàn TRƯỚC PHIÊN (lời đầu của hai chuỗi sàn)

Bản dựng lúc bảng sàn vừa sang ngày, phiên tối nay chưa mở: chỉ có tín hiệu TradingView. Lời cuối (sáng hôm sau) lấy giá sàn đã chốt nên gần như đúng tuyệt đối — cột cuối để thấy phần chênh là thứ chỉ biết được khi phiên đã chạy.

| Chuỗi | Số mốc | Trước phiên: sai số TB | Đứng yên | Đúng chiều | Lời cuối |
|---|---|---|---|---|---|
| Robusta London | 12 | 53 USD | 52 USD | 67% | 13 USD |
| Arabica New York | 21 | 83 USD | 80 USD | 50% | 18 USD |

- Robusta London: luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 12) rồi mới kết luận.
- Arabica New York: → bản trước phiên đang THUA đoán đứng yên (+3 USD, quá ngưỡng 3%): báo user xét bỏ tín hiệu TradingView khỏi bước trước phiên (đổi tên mô hình sàn).

## Cách đọc

- **Đứng yên** là sai số nếu chỉ đoán "ngày mai bằng hôm nay" — mốc đối chứng khó thắng nhất. Mô hình phải thắng cột này mới đáng giữ.
- **Nếu bỏ lớp** là sai số trung bình khi trừ phần đóng góp của lớp đó ra khỏi dự đoán, tính trên đúng đầu vào đã ghi lúc dự đoán. Lớn hơn sai số thật nghĩa là lớp đó đang giúp.
- **Dải 90% phủ** là tỷ lệ ngày giá thật rơi trong dải thấp–cao mô hình vẽ. Mục tiêu ~90%: thấp hơn nhiều là dải đang hẹp hơn sự thật.
- Hiệu chỉnh beta theo luật chốt trước: cần ≥ 20 mẫu có truyền dẫn, beta mới phải giảm sai số ≥ 3% so với beta đang dùng, và chỉ chọn trong lưới 0,3, 0,4, 0,5, 0,6, 0,7, 0,8.
