# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Trần Trọng Đức Tài · **MSSV:** 2A202603732 · **Provider / model:** `LLM_PROVIDER=openai` (Gemini endpoint), `MODEL_STRONG=gemini-3.5-flash-lite`, `MODEL_FAST=gemini-3.5-flash-lite`

## 0. Đọc repo (mục 0.1)

1. **Benchmark công bằng & cộng token thread song song:** Mọi hệ thống (`flat`, `agentic`, `wiki`, `graph`, `hybrid`) đều gọi chung hàm `llm.chat()` (và dùng chung `flat_rag.generate()` với `ANSWER_SYSTEM`), dùng cùng model và cùng cơ chế cache (`out/cache/llm_cache.jsonl` vẫn cộng lại `sec` gốc khi cache hit) — chỉ khác nhau ở **ngữ cảnh** đưa vào LLM. Trong `kb/llm.py`, mỗi thread lưu usage riêng trong `threading.local()` (`_local.usage`); khi chạy song song qua `imap()`, usage của từng thread con được reset và cộng dồn vào `parent` (`_merge(parent, child)`) dưới `_lock`.
2. **Metadata của một trang trong `data/raw/`:** Gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (và `slug`, `markdown`). Trong đó: `links` và `next` được dùng ở **Part 3** (`tool_follow_links` trong `agentic_rag.py`) và **Part 5** (tạo cạnh `NEXT`, `LINKS_TO` trong `graph_build.py`); `symbols` dùng ở **Part 5** (tạo node `Symbol`, `Object` và cạnh `MENTIONS`, `MEMBER_OF`).
3. **Các loại câu hỏi trong `questions.json`:** Gồm `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán Flat RAG sẽ thua ở các câu `multi_hop`, `cross_component`, `conflict` và `aggregation` vì chỉ lấy top-k đoạn rời rạc một lần, dễ thiếu mảnh thông tin ở trang thứ hai hoặc bỏ qua mâu thuẫn giữa các trang.

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |
| **Tổng** | **110** |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41,246 ký tự) / `examples-teammessages` (105 ký tự) · Số cặp gần trùng: **19** cặp cùng tên giữa `timeline-js` và `timeline-react` · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10 trang), `Chart.foreground` (8 trang).

**Nhận xét:** Corpus có nhiều trang gần như trùng lặp giữa `timeline-js` và `timeline-react` (19 cặp), khiến top-k chunk dễ bị chiếm chỗ bởi các biến thể giống nhau thay vì thông tin bổ sung. Ngoài ra, độ dài trang chênh lệch rất lớn (105 đến 41,246 ký tự) và các symbol API cốt lõi như `Chart.load`, `Chart.layout` xuất hiện rải rác trên nhiều trang, làm *chunk-level retrieval* dễ bỏ sót ngữ cảnh liên trang hoặc chọn nhầm đoạn không đầy đủ.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` | `graph-nexus-integrations-webgl` | True | True |
| `q02` | `graph-nexus-integrations-webgl` | True | True |
| `q03` | `graph-nexus-basics-layout-basics` | True | True |
| `q04` | `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | True | True |
| `q05` | `graph-nexus-features-self-links` | True | True |
| `q06` | `graph-nexus-features-self-links`, `graph-nexus-features-graph-centrality` | True | True |

Trên 6 câu `single_hop` đầu tiên (`q01`–`q06`), cả `fixed` và `heading` đều đưa được ít nhất một trang gold vào top-6 (6/6) vì câu hỏi chứa thẳng tên API hoặc tính năng đặc trưng. **Breadcrumb** (`Title > H2 > H3`) giúp BM25 bằng cách gắn lại ngữ cảnh tiêu đề vào mọi chunk con (nhất là các mục ngắn như `Dependencies` chỉ có vài từ), tránh mất thông tin khi cắt khỏi trang gốc. **Tokenizer** tách `dotted.names` và `camelCase` (ví dụ `GraphNexus.webGLSupport` → `graph`, `nexus`, `web`, `gl`, `support`) giúp truy vấn ngôn ngữ tự nhiên ("WebGL support") khớp chính xác với tên hàm SDK.

## 3. Agentic loop

| Câu | Tổng LLM calls (`judge` + `generate`) | Số bước ước lượng | Kết quả / Dừng vì |
|---|---:|---:|---|
| `q01` (`single_hop`) | 2 (1 judge + 1 generate) | 1 | Đủ ngữ cảnh ngay bước 1 (`score=1.0`, 3 trang) |
| `q07` (`aggregation`) | 4 (3 judge + 1 generate) | 3 | Thu thập thêm ngữ cảnh từ 5 trang (`score=1.0`, vượt `flat` 0.5) |
| `q24` (`unanswerable`) | 5 (4 judge + 1 generate) | 4 | Chạy hết `max_steps=4` trên 11 trang, không đủ bằng chứng nên từ chối đúng (`score=1.0`) |

- Trong `out/benchmark.md`, `agentic` đạt **98% accuracy** (cao nhất trong 6 hệ thống) và **92% gold-page recall**, trung bình **2.2 lời gọi LLM/câu** (so với `1.0` của `flat`), độ trễ trung bình **7.42s** (so với `2.72s` của `flat`).
- **So sánh token và chi phí với `flat`:** `agentic` dùng trung bình **2,039 token vào / 100 token ra** (gần gấp đôi `flat` với **1,057 / 65**), nhưng chi phí/câu tính được là **\$0.0025** so với **\$0.0028** của `flat` do các bước `judge` trung gian dùng `MODEL_FAST` (rẻ hơn `MODEL_STRONG` trong bảng giá cấu hình).
- Trên 2 câu `unanswerable` (`q24`, `q25`), cả `flat` và `agentic` đều đạt **1.0** (từ chối đúng); trên `q11` (`conflict`), `agentic` dừng ở **0.5** vì chỉ trích xuất các trang `third-party-libraries` / `about-security` mà chưa đối chiếu với `graph-nexus-features-pdf-export`.

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được (trích nguyên văn từ `data/wiki/_lint.md`):**
  > `CONFLICT: Nexus exports charts to PDF in vector quality with chart.export() without needing any dependencies [graph-nexus-features-pdf-export] vs PDF export uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries].`
  *(Và cặp tương tự giữa `[graph-nexus-features-pdf-export]` với `[graph-nexus-about-security]`: một bên khẳng định không cần thư viện ngoài, bên kia yêu cầu `PDFKit` và `SVG-to-PDFKit` — khớp đúng với mâu thuẫn trên trang gốc).*
- **Tổng hợp lint:** Biên dịch **22 chủ đề** từ **110 trang**, loại **16 trang gần trùng** (ví dụ `graph-nexus-timeline-react-accessibility` → `graph-nexus-timeline-js-accessibility`), phát hiện **16 dòng `CONFLICT:`**.
- **Chi phí index wiki (`out/index_costs.json`):** **22 lời gọi** compile (cộng bước `page_notes`), **45,624 token vào / 22,623 token ra**, thời gian LLM **606.7s**, chi phí **\$0.3175**.

## 5. Knowledge graph

Tổng cộng **632 node** và **2,401 cạnh** (`out/index_costs.json`), gồm **330 triple** từ lớp LLM (`out/triples.jsonl`):

| Loại node / quan hệ | Số lượng | Lớp / Ghi chú |
|---|---:|---|
| Node `Symbol` / `Page` / `Section` / `Object` | 266 / 110 / 11 / 11 | Deterministic |
| Node `Option` / `Feature` / `Method` / `Value` / `Library` / `Component` / `Event` / `Mode` | 81 / 52 / 26 / 23 / 18 / 17 / 13 / 4 | LLM |
| Cạnh `MENTIONS` / `LINKS_TO` / `MEMBER_OF` / `IN_SECTION` / `NEXT` | 434 / 347 / 256 / 110 / 95 | Deterministic |
| Cạnh `CONFIGURED_BY` / `PART_OF` / `REQUIRES` / `DEFAULT_IS` / `ALTERNATIVE_TO` / `INCOMPATIBLE_WITH` / `REPLACED_BY` / `IGNORES` | 127 / 78 / 61 / 35 / 9 / 9 / 6 / 5 | LLM (330 cạnh) |
| Cạnh `MENTIONED_IN` / `RELATED` | 475 / 354 | Derived |

- **Ví dụ triple hữu ích (`out/triples.jsonl`):**
  1. `aggregateLinks -[CONFIGURED_BY]-> aggregateBy` (`examples-aggregatedlinks`)
  2. `chart.foreground -[PART_OF]-> Advanced node styles` (`examples-advancednodestyles`)
  3. `chart.setProperties -[PART_OF]-> Advanced node styles` (`examples-advancednodestyles`)
- **Triple nhiễu lọt qua bộ lọc & vì sao lọt:** `chart.foreground -[PART_OF]-> Advanced node styles` (`examples-advancednodestyles`) — câu trích dẫn `"Key functions: chart.foreground, chart.getItem, chart.on, chart.setProperties."` có thật nguyên văn trên trang nên qua được `evidence_ok()`, và `PART_OF` / `Feature` hợp lệ theo ontology, nhưng thực chất `Advanced node styles` chỉ là tên trang ví dụ chứ không phải một module/feature SDK thực sự.

## 6. GraphRAG

- **Phân tích `q11` (mâu thuẫn PDF export):** Các trang lọt vào subgraph của `graph` gồm `graph-nexus`, `graph-nexus-features-pdf-export`, `graph-nexus-features-chart-export`, `graph-nexus-timeline-js-export`, `graph-nexus-about-security`, `examples` (đã chạm được **cả hai phía** mâu thuẫn là `pdf-export` và `about-security`, nhưng câu trả lời vẫn thiên về một phía nên đạt `0.5`). Trong khi đó `flat` top-6 lấy `graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`, `graph-nexus-basics-architecture`, `graph-nexus`, `graph-nexus-features-chart-export`, `graph-nexus-features-pdf-export` (cũng đạt `0.5`).
- **Vai trò hub cut-off (`HUB_DEGREE = 40`):** Chặn không cho BFS đi xuyên qua các node siêu kết nối (như các trang tổng quan hoặc symbol phổ biến `Chart.load` xuất hiện ở 12 trang), tránh bùng nổ subgraph sang toàn bộ đồ thị và giữ ngữ cảnh tập trung trong ngân sách `MAX_FACTS = 40`, `MAX_PAGES = 6`.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 28% | 0% | 3.10 | 1.0 | 41 / 73 | 0.0008 | 0 |
| flat | 96% | 93% | 2.72 | 1.0 | 1057 / 65 | 0.0028 | 0 |
| agentic | 98% | 92% | 7.42 | 2.2 | 2039 / 100 | 0.0025 | 0 |
| wiki | 68% | 100% | 2.94 | 1.0 | 2151 / 46 | 0.0048 | 0 |
| graph | 64% | 72% | 4.60 | 1.0 | 2782 / 41 | 0.0060 | 0 |
| hybrid | 88% | 98% | 2.55 | 1.0 | 2993 / 58 | 0.0066 | 0 |

1. **Hệ thống thắng ở từng loại câu:**
   - `agentic` đạt cao nhất tổng thể (**98%**) và thắng tuyệt đối ở `aggregation` (**100%**), `cross_component` (**100%**), `multi_hop` (**100%**), `single_hop` (**100%**), `unanswerable` (**100%**), chỉ mất 0.5 điểm ở `q11` (`conflict`).
   - `flat` theo sát nút (**96%**), đạt **100%** ở `single_hop`, `multi_hop`, `cross_component`, `unanswerable`, chỉ hụt ở `q07` (`aggregation`, 0.5) và `q11` (`conflict`, 0.5).
   - `wiki` là hệ thống **duy nhất đạt 100% ở `conflict` (`q11` = 1.0)** nhờ bước biên dịch trước có mục đối chiếu mâu thuẫn chéo (`CONFLICT:`).
2. **Recall có giải thích được accuracy không?** Không hoàn toàn. Ví dụ rõ nhất là `wiki`: đạt **100% gold-page recall** nhưng accuracy chỉ **68%** (thua xa `flat` 96% và `agentic` 98%), vì quá trình tóm tắt thành 22 trang chủ đề đã làm rơi các chi tiết nhỏ ở `q03`, `q04`, `q09`, `q14`, `q19` (đều bị `0.0`). Tương tự ở `q11`, `flat`, `graph`, `hybrid` đều đưa được cả trang mâu thuẫn vào ngữ cảnh nhưng generator vẫn chọn một phía (`0.5`).
3. **Điểm hoà vốn của wiki / graph:** **Không bao giờ hoà vốn** xét riêng theo chi phí token mỗi câu hỏi: `wiki` tốn **\$0.0048/câu** và `graph` tốn **\$0.0060/câu**, đều **đắt hơn** `flat` (**\$0.0028/câu**) do ngữ cảnh đưa vào dài hơn (2,151 và 2,782 token vào so với 1,057 của `flat`), cộng thêm chi phí index ban đầu **\$0.3175** (`wiki`) và **\$0.5031** (`graph`).
4. **Kiểm tra tay 5 câu của `flat` (`q01`, `q07`, `q11`, `q14`, `q24`):** Đồng ý với judge **5/5**: `q01` (1.0 — đúng `GraphNexus.webGLSupport()`), `q07` (0.5 — nêu đúng PageRank/EigenCentrality nhưng thiếu betweenness centrality), `q11` (0.5 — chỉ chọn phía PDFKit), `q14` (1.0 — đúng React giống plain JS), `q24` (1.0 — từ chối đúng). **Thiên lệch tiềm ẩn:** Dùng cùng một model (`gemini-3.5-flash-lite`) làm cả generator và judge có thể gây *self-enhancement bias* (ưu ái văn phong/cấu trúc của chính mình) hoặc thiên vị câu trả lời dài hơn.

**Giới hạn của kết quả:** Cỡ mẫu nhỏ (25 câu, đặc biệt `conflict` n=1, `aggregation` n=2), chạy 1 lần, giá token `PRICE_*` trong `.env` là giá tham chiếu mặc định, và judge dùng cùng model với generator.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **`flat` (heading chunking + BM25 + tokenizer tách `camelCase`) làm mặc định, kết hợp `agentic` cho câu hỏi phức tạp và chạy định kỳ `wiki` lint để phát hiện mâu thuẫn tài liệu**, vì trong thực nghiệm trên 25 câu hỏi, `flat` đạt tới **96% accuracy** với độ trễ chỉ **2.72s** và chi phí **\$0.0028/câu** (không tốn phí index), `agentic` đẩy lên **98%** khi cần tổng hợp nhiều bước, còn `wiki` tuy accuracy tổng thể thấp hơn (**68%**) lại là công cụ duy nhất phát hiện được **100%** mâu thuẫn tài liệu (`q11` = 1.0) mà đầu tư graph tốn **\$0.5031** index nhưng chỉ đạt **64%**."*
