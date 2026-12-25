# Sổ học kinh nghiệm dự đoán giá cà phê

Cập nhật: 26/12/2026 06:59. Sổ giữ 60 ngày mốc gần nhất; mọi con số đo trên giá THẬT đã về, không con số nào do mô hình ngôn ngữ viết. Sai số tính bằng đ/kg (nội địa) hoặc USD/tấn (thế giới).

Đây là sổ nội bộ để cải thiện mô hình — không phải khuyến nghị mua bán.

## Trung bình 4 tỉnh

Đã ghi 29 mốc dự đoán, 28 mốc đã có giá thật để chấm.

### Sai số theo tầm dự đoán

| Tầm (ngày) | Số lần | Sai số TB | Đứng yên | Dải 90% phủ |
|---|---|---|---|---|
| 1 | 24 | 296 đ | 758 đ | 96% |
| 2 | 23 | 802 đ | 974 đ | 96% |
| 3 | 22 | 1.108 đ | 1.218 đ | 96% |
| 4 | 21 | 1.476 đ | 1.705 đ | 95% |
| 5 | 20 | 2.074 đ | 2.025 đ | 90% |
| 6 | 20 | 2.415 đ | 2.170 đ | 85% |
| 7 | 23 | 2.706 đ | 2.400 đ | 87% |

### Lớp xu hướng chậm (ngày 2–7)

Từ `tv-close-gemini-v12` các ngày 2–7 cộng thêm 0,5 × mức đổi trung bình mỗi ngày trên 20 phiên của chính chuỗi giá (từ `tv-close-gemini-v13`: 0,25 khi chuỗi vừa qua phiên sốc). Trên 27 mốc lớp có lên tiếng (125 lần chấm ngày 2–7): sai số TB **1.786 đ**, nếu bỏ lớp **1.733 đ**.
→ Lớp đang HẠI (+53 đ so với khi bỏ lớp, quá ngưỡng 3%): báo user xét gỡ lớp xu hướng chậm (gỡ là đổi tên mô hình nội địa).

### Ngày-1: mô hình so với đứng yên

Trên 28 lần đo: sai số TB **348 đ**, đứng yên **736 đ**, đúng chiều 89%, dải 90% phủ 96%.
→ Mô hình **đang thắng** mốc đứng yên (−388 đ).

### Từng lớp giúp hay hại (ngày-1)

| Lớp | Có tiếng nói | Đúng chiều | Nếu bỏ lớp, sai số TB | Kết luận |
|---|---|---|---|---|
| truyền dẫn London | 24 | 100% | 745 đ | giúp (+397 đ) |
| dự đoán sàn London | 0 | — | 348 đ | chưa có tiếng nói |
| giá sàn đã chạy | 0 | — | 348 đ | chưa có tiếng nói |
| tín hiệu sàn | 0 | — | 348 đ | chưa có tiếng nói |
| xu hướng gần | 0 | — | 348 đ | chưa có tiếng nói |
| AI điều tiết | 0 | — | 348 đ | chưa có tiếng nói |
| xu hướng và mốc kỹ thuật từ nến | 0 | — | 348 đ | chưa có tiếng nói |
| cung cầu có dẫn nguồn | 0 | — | 348 đ | chưa có tiếng nói |
| các yếu tố thị trường đã qua kiểm định | 0 | — | 348 đ | chưa có tiếng nói |
| tỷ giá và thời tiết địa phương đã qua kiểm định | 0 | — | 348 đ | chưa có tiếng nói |

### Lớp đang đo BÓNG (chưa áp vào dự đoán)

**kỳ vọng của giới phân tích** — chỉ ĐO, dự đoán không dùng nhãn này; sổ tính "nếu áp thêm lớp này" bằng đúng hàm của bước ngày-1.
Trên 1 lần có nhãn (1 lần khác "đi ngang"): đúng chiều 0%; sai số TB thật **264 đ**, nếu áp thêm lớp này **307 đ**.
Luật chốt trước: cần ≥ 20 mẫu có nhãn khác "đi ngang" (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lớp đang đo BÓNG: đà riêng trong nước (ngày đầu)

Chỉ ĐO, dự đoán không dùng: cộng 0,5 × trung bình phần lệch (giá thật − giá dự đoán) của 20 mốc đã chấm liền trước vào dự đoán ngày đầu.
Trên 8 mốc từ ngày 17/11/2026: sai số TB thật **170 đ**, nếu áp thêm lớp này **157 đ**.
Cả sổ (8 mốc, gồm những mốc đã dùng lúc chọn lớp — không dùng để kết luận): 170 đ so với 157 đ nếu áp.
Luật chốt trước: cần ≥ 20 mốc từ ngày 17/11/2026 (hiện 8) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lời đầu: dự đoán lúc giá vừa về, sàn London chưa có phiên mới

Từ `tv-close-gemini-v9` bản này lấy mức sàn DỰ ĐOÁN thay cho "đứng yên vì sàn chưa đi thêm". Trên 23 mốc: sai số TB **804 đ**, đoán đứng yên **765 đ**, đúng chiều 62%; lời cuối (sáng hôm sau, sàn đã đi thật) của chính các mốc đó **297 đ**.
→ Lời đầu đang THUA đoán đứng yên (+39 đ, quá ngưỡng 3%): báo user xét lại — sửa mô hình dự đoán sàn, hoặc bỏ phần dự đoán sàn khỏi bước ngày-1 (đổi tên mô hình).

### Phân loại lỗi ngày-1

- đúng chiều, vừa: 16 lần
- bỏ lỡ cú đi: 5 lần
- đoán cú đi không xảy ra: 3 lần
- đúng chiều, quá tay: 2 lần
- đúng chiều, non tay: 1 lần
- bỏ lỡ cú đi lớn: 1 lần

Tỷ lệ truyền dẫn thực (giá trong nước chép bao nhiêu phần cú đi của sàn London, trung vị trên 24 ngày sàn đi ≥ +0,50%): **0,71**.

### Hiệu chỉnh hệ số truyền dẫn (beta)

Đang dùng **beta 0,7** (mặc định 0,5). giữ 0,7: tốt nhất trên lưới là 0,8 (MAE 407 so với 416) nhưng chưa vượt ngưỡng cải thiện 3%.

| beta | Sai số TB nếu dùng |
|---|---|
| 0,3 | 589 đ |
| 0,4 | 517 đ |
| 0,5 | 469 đ |
| 0,6 | 434 đ |
| 0,7 | 416 đ |
| 0,8 | 407 đ |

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
| Đắk Lắk | 28 | 334 đ | 743 đ | 89% | 96% |
| Lâm Đồng | 28 | 334 đ | 757 đ | 86% | 96% |
| Gia Lai | 28 | 341 đ | 743 đ | 89% | 96% |
| Đắk Nông | 28 | 382 đ | 743 đ | 82% | 96% |
| Robusta London | 29 | 6 USD | 42 USD | 100% | 93% |
| Arabica New York | 37 | 24 USD | 78 USD | 89% | 95% |

## Dự đoán sàn TRƯỚC PHIÊN (lời đầu của hai chuỗi sàn)

Bản dựng lúc bảng sàn vừa sang ngày, phiên tối nay chưa mở: chỉ có tín hiệu TradingView. Lời cuối (sáng hôm sau) lấy giá sàn đã chốt nên gần như đúng tuyệt đối — cột cuối để thấy phần chênh là thứ chỉ biết được khi phiên đã chạy.

| Chuỗi | Số mốc | Trước phiên: sai số TB | Đứng yên | Đúng chiều | Lời cuối |
|---|---|---|---|---|---|
| Robusta London | 28 | 43 USD | 43 USD | 64% | 7 USD |
| Arabica New York | 37 | 86 USD | 78 USD | 40% | 24 USD |

- Robusta London: → bản trước phiên ngang đoán đứng yên (0 USD, trong ngưỡng 3%). Giữ theo quyết định của user.
- Arabica New York: → bản trước phiên đang THUA đoán đứng yên (+8 USD, quá ngưỡng 3%): báo user xét bỏ tín hiệu TradingView khỏi bước trước phiên (đổi tên mô hình sàn).

## Cách đọc

- **Đứng yên** là sai số nếu chỉ đoán "ngày mai bằng hôm nay" — mốc đối chứng khó thắng nhất. Mô hình phải thắng cột này mới đáng giữ.
- **Nếu bỏ lớp** là sai số trung bình khi trừ phần đóng góp của lớp đó ra khỏi dự đoán, tính trên đúng đầu vào đã ghi lúc dự đoán. Lớn hơn sai số thật nghĩa là lớp đó đang giúp.
- **Dải 90% phủ** là tỷ lệ ngày giá thật rơi trong dải thấp–cao mô hình vẽ. Mục tiêu ~90%: thấp hơn nhiều là dải đang hẹp hơn sự thật.
- Hiệu chỉnh beta theo luật chốt trước: cần ≥ 20 mẫu có truyền dẫn, beta mới phải giảm sai số ≥ 3% so với beta đang dùng, và chỉ chọn trong lưới 0,3, 0,4, 0,5, 0,6, 0,7, 0,8.
