# Sổ học kinh nghiệm dự đoán giá cà phê

Cập nhật: 11/12/2026 18:45. Sổ giữ 60 ngày mốc gần nhất; mọi con số đo trên giá THẬT đã về, không con số nào do mô hình ngôn ngữ viết. Sai số tính bằng đ/kg (nội địa) hoặc USD/tấn (thế giới).

Đây là sổ nội bộ để cải thiện mô hình — không phải khuyến nghị mua bán.

## Trung bình 4 tỉnh

Đã ghi 17 mốc dự đoán, 16 mốc đã có giá thật để chấm.

### Sai số theo tầm dự đoán

| Tầm (ngày) | Số lần | Sai số TB | Đứng yên | Dải 90% phủ |
|---|---|---|---|---|
| 1 | 14 | 348 đ | 871 đ | 93% |
| 2 | 13 | 946 đ | 969 đ | 92% |
| 3 | 12 | 1.150 đ | 1.233 đ | 92% |
| 4 | 11 | 1.687 đ | 1.745 đ | 91% |
| 5 | 10 | 2.390 đ | 1.970 đ | 80% |
| 6 | 10 | 2.818 đ | 2.240 đ | 70% |
| 7 | 11 | 2.941 đ | 2.227 đ | 73% |

### Lớp xu hướng chậm (ngày 2–7)

Từ `tv-close-gemini-v12` các ngày 2–7 cộng thêm 0,5 × mức đổi trung bình mỗi ngày trên 20 phiên của chính chuỗi giá (từ `tv-close-gemini-v13`: 0,25 khi chuỗi vừa qua phiên sốc). Trên 15 mốc lớp có lên tiếng (65 lần chấm ngày 2–7): sai số TB **1.957 đ**, nếu bỏ lớp **1.824 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 15) rồi mới kết luận.

### Ngày-1: mô hình so với đứng yên

Trên 16 lần đo: sai số TB **424 đ**, đứng yên **875 đ**, đúng chiều 88%, dải 90% phủ 94%.
→ Mô hình **đang thắng** mốc đứng yên (−451 đ).

### Từng lớp giúp hay hại (ngày-1)

| Lớp | Có tiếng nói | Đúng chiều | Nếu bỏ lớp, sai số TB | Kết luận |
|---|---|---|---|---|
| truyền dẫn London | 14 | 100% | 881 đ | giúp (+457 đ) |
| dự đoán sàn London | 0 | — | 424 đ | chưa có tiếng nói |
| giá sàn đã chạy | 0 | — | 424 đ | chưa có tiếng nói |
| tín hiệu sàn | 0 | — | 424 đ | chưa có tiếng nói |
| xu hướng gần | 0 | — | 424 đ | chưa có tiếng nói |
| AI điều tiết | 0 | — | 424 đ | chưa có tiếng nói |
| xu hướng và mốc kỹ thuật từ nến | 0 | — | 424 đ | chưa có tiếng nói |
| cung cầu có dẫn nguồn | 0 | — | 424 đ | chưa có tiếng nói |
| các yếu tố thị trường đã qua kiểm định | 0 | — | 424 đ | chưa có tiếng nói |
| tỷ giá và thời tiết địa phương đã qua kiểm định | 0 | — | 424 đ | chưa có tiếng nói |

### Lớp đang đo BÓNG (chưa áp vào dự đoán)

**kỳ vọng của giới phân tích** — chỉ ĐO, dự đoán không dùng nhãn này; sổ tính "nếu áp thêm lớp này" bằng đúng hàm của bước ngày-1.
Trên 1 lần có nhãn (1 lần khác "đi ngang"): đúng chiều 0%; sai số TB thật **264 đ**, nếu áp thêm lớp này **307 đ**.
Luật chốt trước: cần ≥ 20 mẫu có nhãn khác "đi ngang" (hiện 1) rồi mới xét. Chưa đủ cơ sở để bàn đưa vào dự đoán.

### Lời đầu: dự đoán lúc giá vừa về, sàn London chưa có phiên mới

Từ `tv-close-gemini-v9` bản này lấy mức sàn DỰ ĐOÁN thay cho "đứng yên vì sàn chưa đi thêm". Trên 13 mốc: sai số TB **894 đ**, đoán đứng yên **892 đ**, đúng chiều 58%; lời cuối (sáng hôm sau, sàn đã đi thật) của chính các mốc đó **355 đ**.
Luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 13) rồi mới kết luận.

### Phân loại lỗi ngày-1

- đúng chiều, vừa: 10 lần
- bỏ lỡ cú đi: 3 lần
- đúng chiều, non tay: 1 lần
- bỏ lỡ cú đi lớn: 1 lần
- đoán cú đi không xảy ra: 1 lần

Tỷ lệ truyền dẫn thực (giá trong nước chép bao nhiêu phần cú đi của sàn London, trung vị trên 14 ngày sàn đi ≥ +0,50%): **0,80**.

### Hiệu chỉnh hệ số truyền dẫn (beta)

Đang dùng **beta 0,7** (mặc định 0,5). giữ 0,7: tốt nhất trên lưới là 0,7 (MAE 468 so với 468) nhưng chưa vượt ngưỡng cải thiện 3%.

| beta | Sai số TB nếu dùng |
|---|---|
| 0,3 | 603 đ |
| 0,4 | 540 đ |
| 0,5 | 498 đ |
| 0,6 | 475 đ |
| 0,7 | 468 đ |
| 0,8 | 469 đ |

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
- **25/11/2026** (mốc 24/11/2026), sai 489 đ:
  - Đúng chiều, vừa: giá đi −1.000 đ, dự đoán −511 đ.
  - Lớp truyền dẫn London đúng chiều (−511 đ), bớt được 511 đ sai số.
  - Giá trong nước chép 0,98 lần cú đi −1,44% của sàn (hệ số truyền dẫn đang dùng 0,5).

## Các chuỗi khác — ngày-1

| Chuỗi | Số lần | Sai số TB | Đứng yên | Đúng chiều | Dải 90% phủ |
|---|---|---|---|---|---|
| Đắk Lắk | 16 | 412 đ | 888 đ | 88% | 94% |
| Lâm Đồng | 16 | 433 đ | 869 đ | 81% | 94% |
| Gia Lai | 16 | 411 đ | 888 đ | 88% | 94% |
| Đắk Nông | 16 | 462 đ | 900 đ | 81% | 94% |
| Robusta London | 16 | 10 USD | 50 USD | 100% | 88% |
| Arabica New York | 24 | 20 USD | 78 USD | 88% | 100% |

## Dự đoán sàn TRƯỚC PHIÊN (lời đầu của hai chuỗi sàn)

Bản dựng lúc bảng sàn vừa sang ngày, phiên tối nay chưa mở: chỉ có tín hiệu TradingView. Lời cuối (sáng hôm sau) lấy giá sàn đã chốt nên gần như đúng tuyệt đối — cột cuối để thấy phần chênh là thứ chỉ biết được khi phiên đã chạy.

| Chuỗi | Số mốc | Trước phiên: sai số TB | Đứng yên | Đúng chiều | Lời cuối |
|---|---|---|---|---|---|
| Robusta London | 15 | 52 USD | 52 USD | 67% | 10 USD |
| Arabica New York | 24 | 81 USD | 78 USD | 39% | 20 USD |

- Robusta London: luật chốt trước: cần ≥ 20 mốc đã chấm (hiện 15) rồi mới kết luận.
- Arabica New York: → bản trước phiên đang THUA đoán đứng yên (+3 USD, quá ngưỡng 3%): báo user xét bỏ tín hiệu TradingView khỏi bước trước phiên (đổi tên mô hình sàn).

## Cách đọc

- **Đứng yên** là sai số nếu chỉ đoán "ngày mai bằng hôm nay" — mốc đối chứng khó thắng nhất. Mô hình phải thắng cột này mới đáng giữ.
- **Nếu bỏ lớp** là sai số trung bình khi trừ phần đóng góp của lớp đó ra khỏi dự đoán, tính trên đúng đầu vào đã ghi lúc dự đoán. Lớn hơn sai số thật nghĩa là lớp đó đang giúp.
- **Dải 90% phủ** là tỷ lệ ngày giá thật rơi trong dải thấp–cao mô hình vẽ. Mục tiêu ~90%: thấp hơn nhiều là dải đang hẹp hơn sự thật.
- Hiệu chỉnh beta theo luật chốt trước: cần ≥ 20 mẫu có truyền dẫn, beta mới phải giảm sai số ≥ 3% so với beta đang dùng, và chỉ chọn trong lưới 0,3, 0,4, 0,5, 0,6, 0,7, 0,8.
