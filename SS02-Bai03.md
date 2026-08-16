# Bài 3: Phân tích Tài chính — Tính toán chi phí AI

## Dữ kiện đầu vào

| Thông số | Giá trị |
|---|---|
| Số hóa đơn xử lý/ngày | 10,000 |
| Input token/hóa đơn | 1,500 |
| Output token/hóa đơn | 500 |
| **Tổng input token/ngày** | 10,000 × 1,500 = **15,000,000 token** (15M) |
| **Tổng output token/ngày** | 10,000 × 500 = **5,000,000 token** (5M) |

---

## 1. Tính toán chi phí cơ bản (chưa tính lỗi/retry)

### Mô hình A — DeepSeek Chat (Direct API)

Giá: Input $0.14 / 1M token · Output $0.28 / 1M token

```
Chi phí Input/ngày  = 15M × $0.14 / 1M = $2.10
Chi phí Output/ngày = 5M  × $0.28 / 1M = $1.40
──────────────────────────────────────────────
Tổng chi phí/ngày   = $2.10 + $1.40 = $3.50

Tổng chi phí/tháng (30 ngày) = $3.50 × 30 = $105.00
```

### Mô hình B — OpenRouter → Gemini 2.5 Flash (API Aggregator)

Giá: Input $0.075 / 1M token · Output $0.30 / 1M token

```
Chi phí Input/ngày  = 15M × $0.075 / 1M = $1.125
Chi phí Output/ngày = 5M  × $0.30  / 1M = $1.50
──────────────────────────────────────────────
Tổng chi phí/ngày   = $1.125 + $1.50 = $2.625

Tổng chi phí/tháng (30 ngày) = $2.625 × 30 = $78.75
```

### Bảng so sánh sơ bộ

| | Mô hình A (DeepSeek) | Mô hình B (OpenRouter/Gemini) |
|---|---|---|
| Chi phí/ngày | **$3.50** | **$2.625** |
| Chi phí/tháng | **$105.00** | **$78.75** |
| Chênh lệch | — | Rẻ hơn A **$26.25/tháng** (~25% thấp hơn) |

→ Nếu chỉ xét thuần túy tài chính lý thuyết (chưa tính lỗi), **Mô hình B rẻ hơn Mô hình A khoảng 25%**, chủ yếu nhờ giá input thấp hơn gần một nửa (dù giá output nhỉnh hơn không đáng kể).

---

## 2. Điều chỉnh chi phí Mô hình B khi tính tỷ lệ lỗi/retry

**Giả thiết đề bài**: tỷ lệ lỗi/mất kết nối của Aggregator là 0.5%, gây retry tốn thêm **~5% tổng số token đầu vào hàng ngày** (retry phải gửi lại nguyên phần input đã mất kết nối, cộng thêm vào lượng input đã tính).

```
Token input phát sinh do retry/ngày = 15,000,000 × 5% = 750,000 token

Chi phí input retry/ngày = 750,000 × $0.075 / 1,000,000 = $0.05625
```

### Chi phí Mô hình B sau điều chỉnh

```
Chi phí Input thực tế/ngày  = $1.125 + $0.05625 = $1.18125
Chi phí Output/ngày         = $1.50   (không đổi — retry chỉ phát sinh thêm input, không phát sinh thêm output theo giả thiết đề bài)
────────────────────────────────────────────────────────────
Tổng chi phí thực tế/ngày   = $1.18125 + $1.50 = $2.68125

Tổng chi phí thực tế/tháng (30 ngày) = $2.68125 × 30 = $80.4375 ≈ $80.44
```

### Bảng so sánh sau điều chỉnh

| | Mô hình A | Mô hình B (lý thuyết) | Mô hình B (thực tế, có retry) |
|---|---|---|---|
| Chi phí/ngày | $3.50 | $2.625 | **$2.68125** |
| Chi phí/tháng | $105.00 | $78.75 | **≈ $80.44** |
| Phát sinh do retry | — | — | +$1.69/tháng (~2.1%) |

**Nhận xét**: dù có tính thêm chi phí retry, mức tăng thêm rất nhỏ (~2.1% chi phí của B), **Mô hình B vẫn rẻ hơn Mô hình A đáng kể** (≈ $80.44 so với $105.00/tháng, tiết kiệm ≈ $24.56/tháng, tương đương ~23.4%). Về mặt thuần túy tài chính ngắn hạn, chi phí retry không đủ lớn để đảo ngược lợi thế giá của B.

---

## 3. Phân tích các yếu tố phi tài chính (góc nhìn Kỹ sư giải pháp)

Chi phí trên giấy chỉ là một phần của bài toán. Với một hệ thống vận hành sản xuất xử lý 10,000 hóa đơn/ngày (dữ liệu tài chính — nghiệp vụ nhạy cảm với sai sót), cần đánh giá thêm các yếu tố kiến trúc sau:

### 3.1. Vendor Lock-in (Sự phụ thuộc nhà cung cấp)

- **Mô hình A (Direct API — DeepSeek)**: gọi thẳng đến nhà cung cấp model gốc. Rủi ro lock-in nằm ở **API schema và hành vi đặc thù của DeepSeek** — nếu muốn đổi sang model khác (OpenAI, Claude...), phải sửa code tích hợp, điều chỉnh prompt engineering vì mỗi model có "tính khí" phản hồi khác nhau.
- **Mô hình B (Aggregator — OpenRouter)**: về lý thuyết **giảm lock-in ở tầng model** vì OpenRouter cung cấp chuẩn API tương thích OpenAI, cho phép đổi qua lại giữa nhiều model (Gemini, Claude, GPT...) chỉ bằng đổi tên `model` trong config — không cần sửa code, đúng tinh thần "chuyển đổi linh hoạt". Tuy nhiên, đây là đánh đổi lock-in **sang chính OpenRouter**: nếu OpenRouter ngừng hoạt động, thay đổi chính sách giá, hoặc giới hạn rate limit, toàn bộ hệ thống bị ảnh hưởng dù bản thân Gemini vẫn hoạt động bình thường ở phía Google.
- **Kết luận nhánh**: B linh hoạt hơn ở tầng lựa chọn model, nhưng tạo ra **một điểm phụ thuộc trung gian (middle-man dependency)** mới mà A không có.

### 3.2. Latency (Độ trễ)

- **Mô hình A**: request đi thẳng đến hạ tầng DeepSeek, **ít hop mạng hơn** → độ trễ thường thấp hơn và **ổn định (predictable)** hơn vì không phụ thuộc lớp trung gian.
- **Mô hình B**: request phải qua thêm **một tầng proxy/routing của OpenRouter** trước khi đến hạ tầng thật của Google Gemini → cộng thêm độ trễ mạng (dù thường không lớn, vài chục–vài trăm ms), và độ trễ có thể **kém ổn định hơn** vì phụ thuộc vào tải của cả OpenRouter lẫn Gemini backend cùng lúc.
- Với hệ thống xử lý hóa đơn theo lô (batch) hàng ngày (không phải real-time chat tương tác), yếu tố latency **ít nghiêm trọng hơn** so với các ứng dụng cần phản hồi tức thời — đây là điểm giảm nhẹ mức độ quan trọng của tiêu chí này trong bối cảnh cụ thể của R-Logistics.

### 3.3. SLA & Độ ổn định (Reliability)

- **Mô hình A**: SLA (Service Level Agreement) được cam kết trực tiếp bởi DeepSeek — nếu có sự cố, trách nhiệm và kênh hỗ trợ **rõ ràng, một đầu mối**.
- **Mô hình B**: SLA thực tế là **tổng hợp của hai lớp** — SLA của OpenRouter (tầng routing) **và** SLA của Google Gemini (tầng model thật). Tỷ lệ lỗi 0.5% nêu trong đề bài chính là minh chứng cho rủi ro tăng thêm điểm lỗi (point of failure) khi thêm một lớp trung gian — downtime hoặc lỗi có thể đến từ tầng OpenRouter dù Gemini vẫn hoạt động bình thường, gây khó khăn khi troubleshoot (không rõ lỗi ở đâu để liên hệ hỗ trợ).
- Với dữ liệu tài chính (hóa đơn), **lỗi trích xuất JSON sai hoặc timeout** có thể ảnh hưởng trực tiếp đến nghiệp vụ kế toán/công nợ → cần cơ chế **retry + validate output JSON schema chặt chẽ** bất kể chọn phương án nào.

### 3.4. Các yếu tố kiến trúc bổ sung đáng cân nhắc

- **Tính linh hoạt thử nghiệm (Experimentation)**: nếu R-Logistics muốn liên tục thử nghiệm/so sánh nhiều model khác nhau (A/B testing chất lượng trích xuất JSON) để tối ưu chi phí/chất lượng theo thời gian, Aggregator (B) có lợi thế rõ rệt vì không cần tích hợp lại API cho từng nhà cung cấp.
- **Bảo mật & tuân thủ dữ liệu (Compliance)**: hóa đơn thường chứa thông tin nhạy cảm (mã số thuế, giá trị giao dịch, thông tin đối tác). Cần kiểm tra chính sách lưu trữ/log dữ liệu của **cả OpenRouter lẫn Google Gemini** (2 bên xử lý dữ liệu thay vì 1 bên) — tăng bề mặt rủi ro về compliance (ví dụ GDPR, hoặc quy định nội bộ doanh nghiệp về dữ liệu tài chính không được đi qua bên thứ ba không cần thiết).
- **Rate limit & khả năng mở rộng (Scalability)**: cần kiểm tra rate limit của OpenRouter có đáp ứng được khối lượng 15M input token/ngày hay không — tầng Aggregator đôi khi áp rate limit thấp hơn so với gọi trực tiếp nhà cung cấp gốc.

---

## 4. Khuyến nghị (góc nhìn Kỹ sư giải pháp)

| Tiêu chí | Ưu thế nghiêng về |
|---|---|
| Chi phí thuần túy (kể cả retry) | **B** |
| Vendor lock-in ở tầng model | **B** (linh hoạt đổi model) |
| Vendor lock-in ở tầng hạ tầng/dịch vụ | **A** (ít phụ thuộc bên thứ 3) |
| Latency & độ ổn định | **A** |
| SLA rõ ràng, 1 đầu mối hỗ trợ | **A** |
| Bảo mật/compliance dữ liệu nhạy cảm | **A** (ít bên xử lý dữ liệu hơn) |

**Đề xuất cho dự án lâu dài**: 

Với đặc thù R-Logistics là hệ thống xử lý **hóa đơn tài chính — dữ liệu nhạy cảm, cần độ chính xác và ổn định cao, chạy theo batch (không cần latency thấp)**, khuyến nghị:

- **Ưu tiên Mô hình A (Direct API) cho luồng xử lý chính (production core)** vì SLA rõ ràng, ít bên trung gian xử lý dữ liệu tài chính, giảm rủi ro compliance — chênh lệch chi phí ~$24–26/tháng là **không đáng kể** so với rủi ro vận hành ở quy mô doanh nghiệp.
- **Có thể dùng Mô hình B (Aggregator) như phương án dự phòng (fallback) hoặc để thử nghiệm/benchmark nhiều model** — tận dụng đúng lợi thế linh hoạt của Aggregator mà không đặt toàn bộ dữ liệu nhạy cảm phụ thuộc vào nó.
- Nếu ưu tiên tối ưu chi phí là mục tiêu chiến lược hàng đầu (ví dụ giai đoạn scale nhanh, khối lượng hóa đơn tăng gấp nhiều lần khiến chênh lệch chi phí trở nên đáng kể), cần đàm phán SLA trực tiếp với OpenRouter và bổ sung cơ chế **retry + circuit breaker + fallback sang Direct API** để bù đắp rủi ro ổn định trước khi chuyển hẳn sang B.
