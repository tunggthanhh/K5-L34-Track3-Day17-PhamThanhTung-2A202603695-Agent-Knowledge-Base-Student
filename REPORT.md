# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Phạm Thanh Tùng · **MSSV:** 2A202603695 · **Provider:** OpenAI · **Strong:** gpt-4.1 · **Fast:** gpt-4.1-mini

## 0. Đọc repo

Các hệ thống trả lời cùng bộ câu hỏi và dùng chung generator mạnh; benchmark đo từng lượt và tách chi phí judge. `llm.py` dùng bộ đếm usage theo ngữ cảnh, tổng hợp token từ các worker. Mỗi trang có slug, title, section, links, symbols, prev/next và markdown; link và next tạo cạnh graph hoặc giúp agent điều hướng, symbols tạo node/cạnh API. Bộ câu hỏi gồm single-hop, multi-hop, cross-component, aggregation, conflict và unanswerable. Dự đoán ban đầu: flat dễ bỏ sót bằng chứng ở câu nhiều bước hoặc mâu thuẫn.

## 1. Corpus

110 trang: examples 13, about 5, graph-nexus 3, basics 8, best-practices 7, features 12, installing 10, integrations 6, timeline-js 24, timeline-react 21, site 1. Dài nhất theo số ký tự markdown là `graph-nexus-timeline-js-api`, ngắn nhất là `examples-teammessages`. Dedup 5-shingle tìm được 16 trang gần trùng khác section. `Chart.load` xuất hiện ở 12 trang, `Chart.layout` ở 10 trang. Nội dung trùng và bằng chứng nằm rải rác làm top-k dễ chứa nhiều đoạn tương tự, trong khi thông tin bổ sung hoặc trái chiều có thể nằm ở trang khác.

## 2. Chunking và retrieval

So sánh top-6 trên q01–q05: cả fixed lẫn heading đều tìm được ít nhất một trang gold cho cả 5/5 câu. Mẫu này nhỏ và không chứng minh hai cách tương đương trên mọi loại câu. Breadcrumb thêm tên trang và cấp mục vào đoạn, tăng khả năng BM25 khớp ngữ cảnh; tokenizer tách camelCase và tên có dấu chấm để khớp cả tên API đầy đủ lẫn thành phần của nó. Bộ test offline: 20/20 pass. Sau khi sửa lỗi tách chunk tại dòng trống trong code fence, benchmark đã được chạy lại đủ 150 lượt; kết quả cũ được giữ riêng ở máy.

## 3. Agentic

Agent bắt đầu bằng search, dùng model nhanh đánh giá đủ ngữ cảnh và chọn search/open/follow hoặc answer; vòng lặp dừng khi trả lời, hết bước hoặc không thêm bằng chứng. Trung bình agentic dùng 2,1 lời gọi so với 1,0 của flat; token vào/ra tương ứng 1.678/105 so với 1.000/65. Trong trace chạy lại từ cache, q01 và q11 đều chọn answer ở bước 1; q24 thực hiện bốn search, lần cuối không thêm bằng chứng và dừng với sufficient=false. Chạy lại 25 câu không tìm được trace sử dụng follow_links. Với câu hỏi bổ sung “Which pages are linked from the Graph Nexus map mode documentation, and what do those linked pages cover?”, trace sau sửa chuẩn hóa slug là open_page → follow_links → answer (ba bước); hai tool mỗi lần thêm một mục evidence. Trace này chứng minh nhánh tool chạy, không tự chứng minh nội dung trả lời về các trang liên kết là chính xác.

## 4. Wiki

Index đầy đủ gồm 110 trang, 22 chủ đề, 16 trang gần trùng; ghi nhận 130 lời gọi, 208.300 token vào và 47.767 token ra. Lượt index đầy đủ tái sử dụng hai trang chạy thử, nên chi phí ghi nhận 0,3928 USD chưa bao gồm chi phí hai trang đó. Giá token là giá mẫu. Bản wiki tại thời điểm benchmark không nêu rõ mâu thuẫn PDF: trang `graph-nexus-features-pdf-export` nói writer tích hợp, không cần dependency; `graph-nexus-about-security` nói cần PDFKit và có thể dùng SVG-to-PDFKit. Bộ lọc lint đã được sửa sau benchmark vì trước đó đếm nhầm từ “conflicts” thông thường và bỏ sót dòng `CONFLICT:` không có dấu đầu dòng; chưa biên dịch lại wiki sau sửa. Áp dụng bộ lọc mới trực tiếp lên các bài hiện có cho một dòng tại `map-mode.md`: `CONFLICT: [graph-nexus-integrations-third-party-libraries] states \"Nexus has no required third-party runtime dependencies.\"` và nêu tiếp rằng map mode cần Leaflet. Kiểm tra nguồn cho thấy trang dependencies nói không có dependency runtime bắt buộc nói chung, còn trang map mode nói phải load Leaflet khi dùng map; khác phạm vi nên chưa đủ cơ sở kết luận mâu thuẫn thực sự. Đây là một cảnh báo dương tính giả cần người đọc kiểm tra.

## 5. Knowledge graph

Graph đầy đủ có 1.283 node và 4.753 cạnh: 110 Page, 266 Symbol, 203 Feature, 226 Value; 434 MENTIONS, 318 CONFIGURED_BY, 310 REQUIRES, 1.467 MENTIONED_IN và 866 RELATED. Index ghi nhận 110 lời gọi, 138.211 token vào và 82.984 token ra. Đếm lại 1.226 đối tượng triple trong cache: 32 (2,61%) có relation ngoài ontology và 14 (1,14%) có evidence không đạt sau khi loại relation sai; số này không bao gồm các loại lỗi cấu trúc khác và hai nhóm được xét tuần tự. Ba triple hữu ích để tra cứu là map mode REQUIRES Leaflet, PDF export REQUIRES PDFKit (theo trang security) và PDF export IGNORES gradients (theo trang PDF export). Một triple sai lọt qua là PDF export REQUIRES SVG-to-PDFKit: câu nguồn nói thư viện này là tùy chọn, nhưng bộ lọc chỉ kiểm tra evidence xuất hiện, không kiểm tra quan hệ có phản ánh đúng ngữ nghĩa.

## 6. GraphRAG

GraphRAG tạo seed bằng nhãn thực thể và BM25, mở rộng cạnh hai chiều tới hai hop, chặn mở rộng qua hub và chuyển cạnh cùng passage thành context. Với q11, graph có gold-page recall 1,0 nhưng câu trả lời vẫn chọn PDFKit, không nêu mâu thuẫn; flat cũng recall 1,0 và mắc cùng lỗi. Sáu passage graph gồm trang security, PDF export, Rollup, architecture, Timeline React export và third-party libraries; top-6 flat cũng bao gồm security, PDF export, architecture và third-party libraries, ngoài ra có trang chủ và chart export. Với hub cut-off, subgraph có 268 node và 585 cạnh; bỏ cut-off tăng lên 621 node và 1.763 cạnh. Thử generator với subgraph không cut-off vẫn cho câu trả lời chọn PDFKit mà không nêu mâu thuẫn, nên mở rộng lớn hơn không cải thiện q11 trong lần thử này.

## 7. Benchmark và giới hạn

| Hệ thống | Accuracy | Gold-page recall | Độ trễ (s) | LLM calls | Token vào / ra | USD/câu* | Lỗi |
|---|---:|---:|---:|---:|---:|---:|---:|
| closed_book | 32% | 0% | 2,27 | 1,0 | 52 / 68 | 0,0008 | 0 |
| flat | 94% | 93% | 1,31 | 1,0 | 1.000 / 65 | 0,0027 | 0 |
| agentic | 96% | 92% | 2,81 | 2,1 | 1.678 / 105 | 0,0022 | 0 |
| wiki | 80% | 96% | 1,24 | 1,0 | 2.062 / 62 | 0,0047 | 0 |
| graph | 82% | 70% | 1,89 | 1,0 | 2.519 / 71 | 0,0057 | 0 |
| hybrid | 94% | 96% | 1,46 | 1,0 | 2.725 / 71 | 0,0062 | 0 |

*Chi phí ước tính theo giá mẫu cấu hình lúc chạy, không phải hóa đơn. Lượt judge không tính vào chi phí/câu. Chi tiết 25 câu trong `out/benchmark.md`.

Agentic đứng đầu single-hop (100%); flat, agentic và hybrid cùng đạt 100% trên multi-hop và cross-component. Tất cả chỉ đạt 0,5 ở câu conflict q11; q06 là ví dụ flat/agentic/hybrid đạt 1 trong khi graph đạt 0. Recall không đủ giải thích accuracy: q11 cho thấy có đủ trang gold nhưng generator vẫn bỏ qua mâu thuẫn.

Theo giá mẫu và bảng làm tròn, wiki (0,0047 USD/câu) và graph (0,0057) đều đắt hơn flat (0,0027), nên không hòa vốn nhờ tiết kiệm chi phí mỗi câu trong phép đo này; còn có chi phí index ban đầu. Đây không phải kết luận giá thực tế. Bootstrap ghép cặp 1.000 mẫu, seed 17, so agentic trừ flat trên 25 câu cho khoảng phân vị xấp xỉ [0; 0,06]; khoảng chạm 0 nên chưa đủ bằng chứng chênh lệch ổn định.

Đối chiếu thủ công năm câu flat với đáp án tham chiếu: q01 đúng (1), q07 thiếu betweenness (0,5), q11 không nêu mâu thuẫn (0,5), q24 và q25 từ chối phù hợp (1 mỗi câu); cả 5 đánh giá đồng ý với judge. Đây là kiểm tra của trợ lý, không phải đánh giá độc lập của người học. Judge cùng model với generator có thể thiên vị phong cách hoặc câu trả lời dài. Chỉ có 25 câu, một lần chạy và số câu mỗi nhóm nhỏ; không nên coi chênh lệch vài điểm phần trăm là kết luận tổng quát.

## 8. Khuyến nghị

Trên corpus này, flat là lựa chọn khởi đầu: đạt 94% với độ trễ và chi phí ước tính thấp hơn graph/hybrid. Agentic nhỉnh hơn về accuracy nhưng tốn thêm bước và thời gian; có thể thử cho câu nhiều phần. Trước khi áp dụng thực tế cần bổ sung câu kiểm thử mâu thuẫn, đánh giá độc lập và đo lại chi phí bằng giá thực tế.
