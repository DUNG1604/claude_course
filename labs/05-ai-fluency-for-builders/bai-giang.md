# Bài giảng: AI Fluency for Builders (khóa 5/8)

> Nguồn: khóa *AI Fluency for builders* (Anthropic + CodePath, 9 bài, ~3 giờ, 1 quiz, có badge).
> Soạn 2026-12-04 từ **transcript video bài 2–9** + trang bài học. Bài 1 (video giới thiệu 4 phút) chưa đọc transcript.
> Quiz: 8 câu, đạt từ 80% → cần **≥ 7/8**. Đề quiz không lưu ở đây.

**Mục lục:** 1. Bức tranh chung · 2. Bài 2: 4D · 3. Bài 3: AI mạnh/yếu · 4. Bài 4: Delegation + toolkit ·
5. Bài 5: Description Chain · 6. Bài 6: 5 lăng kính · 7. Bài 7: UX · 8. Bài 8: Diligence · 9. Bài 9: Tổng kết ·
10. Cần nhớ cho quiz · 11. Nối với những gì đã học · 12. Bài tập + câu kiểm tra

---

## 1. Bức tranh chung
- Builder sở hữu cả chặng từ **vấn đề của khách hàng → sản phẩm đã ship**.
- AI Fluency = làm việc với AI **hiệu quả, hiệu suất, có đạo đức, an toàn**.
- "Giao việc triển khai thường an toàn, giao phán đoán thường không." Phần lớn lỗi AI truy về
  description / discernment / diligence làm sai từ trước.
- Dự án xuyên suốt: **Clinic Wait Time** (app xem thời gian chờ ở phòng khám).
- Bài 1 có bài tập **builder brief**: tài liệu ngữ cảnh dùng lại (đang xây gì cho ai, vai trò, ràng buộc,
  chỗ nào dùng AI / không) để dán vào đầu mỗi phiên làm việc.

## 2. Bài 2: Khung 4D
| D | Ý nghĩa |
|---|---|
| **Delegation** | Việc nào người làm, việc nào AI làm, chia thế nào |
| **Description** | Giao tiếp hiệu quả với AI (không chỉ prompt) |
| **Discernment** | Đánh giá phản biện kết quả *và cả cách AI đi tới nó* |
| **Diligence** | Chịu trách nhiệm: minh bạch, đạo đức, kiểm chứng, vouch cho kết quả |

- **Vòng trong (hằng ngày):** Description ↔ Discernment. Mô tả → đánh giá → chỉnh mô tả.
- **Vòng ngoài (bối cảnh):** Delegation ↔ Diligence. Có nên dùng AI không? Trách nhiệm thế nào?
- Description gồm: đầu ra (format, đối tượng, phong cách), **cách AI tiếp cận** (bước, thứ tự, kiểu suy luận),
  và **vai trò** của AI (người phản biện, người brainstorm, người kiểm sự thật).
- Nghiên cứu của họ: Description là kỹ năng người ta học tự nhiên nhất; **Discernment hiếm nhất**
  (hỏi lại lập luận, kiểm sự thật, tìm bối cảnh còn thiếu). Đó là chỗ còn nhiều đất để tiến bộ.
- 4D **động, không tuần tự**: bạn sẽ đi Delegation → Description → Discernment rồi quay lại giao việc khác đi.

## 3. Bài 3: AI làm được và không làm được gì
- **Generative AI** tạo nội dung mới (khác AI phân loại như lọc spam). LLM = dự đoán và sinh ngôn ngữ, hàng tỷ tham số.
- **3 bước đột phá:** kiến trúc **transformer (2017)**, dữ liệu số khổng lồ, tính toán (GPU/TPU, cluster).
  Kéo theo **scaling laws** và **emergent capabilities** (khả năng tự xuất hiện, như suy luận từng bước).
- **2 pha huấn luyện:** *pretraining* (dự đoán từ kế tiếp → "bộ hoàn thiện văn bản rất giỏi") →
  *fine-tuning* (làm theo chỉ dẫn, hữu ích, tránh nội dung hại; có phản hồi từ người + reinforcement learning).
- Khi dùng: model **không tra câu trả lời có sẵn**, nó sinh văn bản theo xác suất từ prompt. **Context window** = bộ nhớ làm việc.
- **Mạnh:** đa năng (đổi tác vụ không cần huấn luyện lại), giữ mạch hội thoại, học trong ngữ cảnh, dùng tool (web, file, app).
- **Yếu (mỗi cái truy về cách nó hoạt động):**
  - knowledge cutoff → cần tool như web search
  - hallucination (nói chắc chắn điều sai)
  - vượt context window → thông tin cũ bị bỏ (vào trước ra trước)
  - **không tất định** (cùng câu hỏi, đáp khác; chỉnh bằng `temperature`)
  - suy luận nhiều bước còn yếu (model reasoning/extended thinking đang tốt dần)
  - thiếu quyền truy cập dữ liệu/tool cần thiết
- Hướng khắc phục: RAG, tool use, reasoning. Một số giới hạn sẽ còn. Người mạnh ở phán đoán, sáng tạo, đạo đức; AI mạnh ở tốc độ, quy mô.

## 4. Bài 4: Delegation và builder's toolkit
- Không hỏi "có dùng AI không?" mà hỏi: **"Khách có vấn đề này, chia nhỏ thế nào, AI giữ vai gì?"**
- Hình dung: bạn là trưởng nhóm, AI là đội. Trưởng nhóm giỏi đóng khung vấn đề, đặt mục tiêu, chọn thứ làm trước,
  và biết quyết định nào giữ, quyết định nào giao.
- **Sáu năng lực của toolkit:**

| # | Năng lực | AI ở đâu |
|---|---|---|
| 1 | **Empathy** (người dùng thật sự cần gì) | Yếu: gom dữ liệu được, nhưng không "ngồi cạnh" người dùng để thấy điều họ không nói |
| 2 | **Design** (xây gì, vì sao) | Chỉ đưa lựa chọn; chọn cái nào là việc của bạn |
| 3 | **Architecture** (cấu trúc, các mảnh ghép) | Khá: biết mẫu, nhưng không biết ràng buộc của bạn → làm cùng nhau |
| 4 | **Implementation** (viết code) | **Mạnh nhất**: giao mạnh tay |
| 5 | **Judgment** (có thật sự tốt không, dám đứng tên không) | Yếu: nói được code chạy, không nói được trải nghiệm có đúng không |
| 6 | **Shipping** (đưa tới người dùng, học từ kết quả) | Yếu: viết release note được, không "đọc không khí" lúc người dùng do dự |

- **Quy luật chính:** AI mạnh ở **giữa**, yếu ở **hai đầu**. *Hai đầu là nơi có giá trị của người.*
- Thấy code nhanh thì dễ nhảy thẳng vào xây, coi empathy/design là việc thừa. **Chống lại.**
- **3 chế độ cộng tác:** Automation (AI làm, bạn kiểm) · Augmentation (cùng làm) · Agency (AI tự chủ trong ranh giới bạn đặt).
- **Viết acceptance test TRƯỚC khi có code**: chung một định nghĩa "xong". Test tốt: "người lạ nhìn vào cũng biết đạt/không".
  Tốt: "người dùng smartphone cơ bản xem được thời gian chờ trong 30 giây, không cần tạo tài khoản". Dở: "hệ thống dễ dùng".

## 5. Bài 5: Description Chain
**user voice → product requirement → technical spec → AI instruction** (+ tests; bài 9 ghi đủ chuỗi này).
- **User voice:** lời thật của người dùng, kèm thứ họ không nói ("đã chờ 2 giờ, con ngồi trong xe...").
- **Requirement:** cụ thể, đo được, và mỗi tính từ là một quyết định bạn bảo vệ được
  (mobile-friendly chứ không phải app; *ước lượng* chứ không phải chính xác; mỗi 5 phút chứ không phải real time).
- **Technical spec:** đủ để kỹ sư (hoặc AI) bắt đầu, nhưng vẫn để ngỏ stack, xử lý lỗi, khi API sập.
- **AI instruction:** cụ thể, có ràng buộc, edge case, hình dạng dữ liệu, **bài test phải qua**: thứ AI tự kiểm chứng được.
- **Test cũng là description**, mạnh nhất vì không thể hiểu sai.
- **Khi chuỗi đứt** ("code chạy mà sản phẩm vẫn dở") = **description failure**, thường ở *thượng nguồn* của prompt.
  Truy vết: lỗi hiểu người dùng? lỗi requirement? lỗi spec? hay lỗi prompt?
- Test pass + người dùng không hài lòng = test mô tả sai ý định → bạn biết chính xác phải quay lại mắt xích nào.

## 6. Bài 6: Năm lăng kính của Discernment
"Code chạy" không còn là chuẩn. Từ dễ kiểm đến cần phán đoán:

| # | Lăng kính (video / mục tiêu bài) | Câu hỏi | Ví dụ / việc làm |
|---|---|---|---|
| 1 | Functional integrity / correctness | Có đúng không? | Unit, integration, regression, edge case, end-to-end. Test chạy được mới là lưới an toàn |
| 2 | Production readiness / quality | Chạy tốt không? | Tải, hiệu năng, độ tin cậy. Bảo AI tự stress test; hỏi "code giả định gì về production?" |
| 3 | Problem fit / fit | Đúng thứ cần làm không? | Giải bài toán *được nói* hay bài toán *thật*? (hỏi giờ chờ vs cần bác sĩ nhi trong 20 phút) |
| 4 | Experience quality / experience | Trải nghiệm tốt không? | AI có pattern, không có gu |
| 5 | Responsible impact / responsibility | Có trách nhiệm không? | Thiên kiến trong dữ liệu, quyền riêng tư; bảo AI "gọi tên thiên kiến" lúc xây |

- Hầu hết trường kỹ thuật dừng ở lăng kính 1–2; builder cần cả 5. **Vấn đề lớn nhất hiếm khi ở lăng kính 1.**
- **Bảo AI viết test cùng một lượt với code**, đặt checkpoint đều đặn.
- Điểm mù dự đoán được của AI: concurrency, bảo mật, thứ chỉ hỏng khi mở rộng.
- Khi AI làm chưa đủ tốt: tự sửa hay mô tả lại tốt hơn? Không cái nào sai, nhưng thói quen cho thấy bạn đang rèn Discernment hay chỉ đang "xây".

## 7. Bài 7: Discernment cho UX
- Triển khai nhanh hơn → **thiết kế và trải nghiệm là khác biệt**. Không cần thành designer; cần nhận ra, spec được, lặp tới.
- **4 nguyên tắc:** (1) **Clarity**: khớp mental model người dùng; (2) **Hierarchy + progressive disclosure**:
  dễ quét, đừng nhồi; (3) **Accessibility là mức tối thiểu**: screen reader, độ tương phản, bàn phím;
  *yêu cầu AI rõ ràng mỗi lần và viết test kiểm*; (4) **Feedback/responsiveness**: loading, xác nhận, lỗi nói bằng ngôn ngữ người.
- "Làm cho đẹp" = lời ước. **Spec tốt:** "thời gian chờ ở chữ to nhất, một màu chỉ trạng thái, hiện giờ cập nhật cuối".
- Lời phê "trông rối" ≠ chỉ dẫn cho AI. **Học cách dịch gu của mình thành thứ thực thi được.**

## 8. Bài 8: Diligence (người dùng AI có trách nhiệm)
- Năm yếu tố: minh bạch khi dùng AI, **sở hữu kết quả**, **kiểm chứng trước khi ship**, cân nhắc tác động tới người khác, tôn trọng chính sách/quyền riêng tư/chuẩn nghề nghiệp.
- Bạn có thể là chủ của **code mình không viết** → Diligence là cách bắt kịp code của chính mình.
- **3 thói quen:**
  1. Đưa quyết định bị giấu ra ngoài: hỏi AI "đã giả định và đánh đổi gì?", "rủi ro bảo mật?", "người dùng có xem được file người khác không?"
  2. Ghi trong mô tả PR rằng AI viết phần lớn, như **thông tin** chứ không phải lời xin lỗi. AI lỗi khác người:
     API deprecated dùng rất tự tin, code sạch cục bộ nhưng lệch codebase, bịa hành vi cho trường hợp chưa nêu.
  3. Hiểu code. Có thể nhờ AI giải thích; đó là một bước riêng.
- **Thực hành kỹ thuật cũ vẫn đúng, thậm chí hơn** (ship nhanh nhưng hiểu ít hơn): **test** · **observability**
  (log, error tracking, dashboard: biết từ dữ liệu của mình, không phải từ email người dùng) · **feature flag**.
- Trang bài học: "bạn sở hữu **kết quả**, không phải output"; "AI viết" không giải thích hay bào chữa gì.
  Từ vựng ship (migration, versioning, rate limit, feature flag) mà AI **không tự nhắc** nếu không hỏi. "Access is a design decision."
- Checklist trước khi ship: hiểu code chưa · test còn pass và edge case · ai bị bỏ rơi · có thể bị hiểu sai/dùng sai
  · làm sao biết nó chạy sau launch.
- **"Ship it, fix it, or stop it": khóa học không đưa tiêu chí cụ thể**; tinh thần là bằng chứng quyết định (xem bài 9).

## 9. Bài 9: Tổng kết
- Chọn một việc thật đang chờ và làm cả 4D trong tuần này (feature trì hoãn, feedback chưa tổng hợp, spec chưa viết, vùng code không test).
- Giao cho AI: implementation, scaffolding, boilerplate, bản nháp đầu của spec. Giữ: phán đoán, hiểu người dùng, quyết định "đúng thứ chưa".
- Đối xử với AI như **cộng tác viên junior có brief rõ**, kèm tiêu chí chấp nhận.
- **Prototype thoải mái, ship có chọn lọc.** Dám **veto** thứ mình đã làm khi bằng chứng cho thấy không hiệu quả (sunk effort là thứ khó bỏ nhất).
  Việc của builder không phải bảo vệ phần mềm mà là phục vụ người dùng.

## 10. Cần nhớ cho quiz
1. 4D + vòng trong (Desc ↔ Disc) / vòng ngoài (Deleg ↔ Dilig).
2. Sáu năng lực toolkit; **mạnh ở giữa, yếu ở hai đầu**.
3. Ba chế độ: Automation / Augmentation / Agency.
4. Acceptance test **trước** code, cụ thể đo được.
5. Description Chain; 4 loại lỗi khi truy vết; test = description.
6. Năm lăng kính, điểm mù (concurrency, bảo mật, quy mô, accessibility, thiên kiến).
7. Diligence: sở hữu kết quả, minh bạch, test + observability + feature flag.
8. Generative AI: transformer/dữ liệu/tính toán; pretraining → fine-tuning; giới hạn.

## 11. Nối với những gì đã học
- Delegation ↔ khi nào giao subagent; Implementation giao mạnh, judgment giữ lại.
- Description ↔ `description` của skill/subagent; prompt giao việc phải tự đủ thông tin.
- Discernment ↔ đọc `permission_denials` + transcript thay vì tin `result` ([notes/doc-bang-chung-phien-p.md](../../memory/notes/doc-bang-chung-phien-p.md)).
- Diligence ↔ Stop hook chốt test, reviewer, "nếu không kiểm chứng được thì đừng ship".

## 12. Bài tập + câu kiểm tra
**Bài tập (10 phút):** chọn một việc thật bạn đã làm với Claude trong repo (vd plugin `hoc-tap`), viết 4 dòng:
Delegation (giao gì, giữ gì) · Description (mô tả thế nào, thiếu gì) · Discernment (kiểm bằng cách nào) · Diligence (đã chịu trách nhiệm ra sao).

- **Q1:** Kể tên 4D; D nào vòng trong, D nào vòng ngoài?
- **Q2:** Claude làm code chạy được nhưng người dùng thử xong vẫn khó chịu. Đó là lỗi gì và bạn truy ngược thế nào?
- **Q3:** Vì sao `permission_denials` rỗng trong phiên `-p` vẫn chưa đủ để ship? Nêu **2 trong 5 lăng kính** và việc làm cụ thể.
- **Q4:** Vì sao AI mạnh ở Implementation mà yếu ở Empathy và Judgment? Cho ví dụ từ dự án Clinic.
