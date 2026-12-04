# PROGRESS — Mình đang ở đâu?

> File này là trạng thái HIỆN TẠI. Claude đọc nó đầu mỗi phiên. Ghi đè khi cập nhật.

**Cập nhật lần cuối:** 2026-12-04 (máy Mac)

## Hồ sơ người học
- Vai trò: Developer, hướng tới **AI Engineer (ứng dụng)**
- Mục tiêu: làm chủ Claude từ cơ bản → nâng cao; xây được app/agent dùng LLM ở mức production
- Ngôn ngữ lập trình chính: **Python** (chuẩn hệ sinh thái AI) — labs dùng SDK `anthropic` cho Python
- Thời gian học: học ở công ty + về nhà học tiếp (đồng bộ qua git); phiên 2026-12-03 trên máy Mac
- Thích Claude viết file cấu hình/skill, mình hiểu + kiểm chứng. Hay bỏ qua quiz tự luận và phần "tự ghi".
  Hay quên `/save-progress` cuối phiên (10-09 phải ghi bù).
  Hay nói "sửa/làm/trả lời cho tôi" → mentor viết hộ, người học đọc hiểu; cần ép tự trả lời câu hỏi kiểm tra.

## Vị trí hiện tại
- **Giai đoạn:** 1 — Claude Code. Khóa 1/8 ✅ (2026-10-06, quiz 5/5).
- **Khóa 2/8 Claude Code in Action ✅ ĐÃ ĐÓNG (2026-12-03, Course quiz 7/8 = 88%)** —
  lab [labs/02-claude-code-in-action/](../labs/02-claude-code-in-action/README.md).
  - Còn nợ (tùy chọn): phần bỏ qua ở M2 (audit CLAUDE.md, auto mode) và M3 (headless/CI/routine/`@claude`);
    phần "tự ghi" M1/M4; chưa biết câu quiz nào sai.
- **Khóa 3/8 Introduction to agent skills ✅ (2026-12-04, bản cô đọng ~25p)** — [notes/agent-skills.md](notes/agent-skills.md).
  Kiểm tra nhanh ~2,5/3; bài tập người học báo xong nhưng chưa nêu kết quả.
- **Khóa 4/8 Introduction to subagents ✅ (2026-12-04, bản cô đọng)** — [notes/subagents.md](notes/subagents.md). Kiểm tra ~2,7/3.
  → Xong cả 4 khóa Giai đoạn 1 Claude Code.
- **Khóa 5/8 AI Fluency for Builders ✅ (người học báo xong 2026-12-04)** — bài giảng
  [labs/05-ai-fluency-for-builders/bai-giang.md](../labs/05-ai-fluency-for-builders/bai-giang.md). Tự kiểm tra Q1–Q4 chỉ ~1/4
  (Q2 hiểu ngược: lỗi description nằm *thượng nguồn* prompt); chưa ghi điểm Course quiz (cần ≥ 7/8).
- **Khóa 6/8: Building with the Claude API** (khóa lõi) — bước kế tiếp, **cần API credits + key trước**.
- Nhịp học mới: người học muốn **mỗi khóa 20–25 phút**, chỉ kiến thức cô đọng + vài câu kiểm tra.
- Git: file phiên 2026-12-04 chưa commit.
- `.env` vẫn là key mẫu — cần trước khóa API (khóa 6), chưa gấp.

## Bước tiếp theo (làm ngay phiên sau)
1. Commit + push phiên 2026-12-04. Rồi nạp API credits + đặt spend limit + dán key vào `.env`, bắt đầu **khóa 6**.
2. (Tùy chọn) ôn 3 câu mở bên dưới; kiểm chứng `/hoc-tap:kiem-tra-memory` qua Claude (`--plugin-dir` + `Ctrl+O`).
3. Trước khóa "Building with the Claude API": nạp API credits ở Console + đặt spend limit, dán key vào `.env`.

## Quyết định đã chốt
- 2026-09-30: Ngôn ngữ = Python. Nguồn học = khóa chọn lọc của Anthropic Academy (thứ tự trong
  ROADMAP.md) + lab tự làm trong `labs/`.
- Tài khoản: có **subscription Claude**, chưa có API credits.
- 2026-10-06: Mentor được viết hộ phần cấu hình, nhưng luôn giải thích từng dòng và để người học tự kiểm chứng.

## Câu hỏi đang mở / điều còn mơ hồ (ôn lại bằng quiz)
- Checkpoint chỉ chụp file sửa qua tool Edit/Write → `rm` qua Bash không khôi phục được. Nhớ *vì sao*.
- Quy tắc bị quên sau compact → cách sửa: CLAUDE.md / `/compact <trọng tâm>` / hook nếu bắt buộc. Chưa nêu được.
- Vì sao Stop hook lần 2 cho dừng dù test vẫn đỏ? (`stop_hook_active`) — chưa tự trả lời.
- Auto mode: classifier chặn hành động nguy hiểm, không kiểm logic code → cần lớp kiểm chứng nào? Chưa tự trả lời.
- 4D (Delegation/Description/Discernment/Diligence), vòng trong vs ngoài, 5 lăng kính: chưa thuộc (Q1/Q2 khóa 5 sai).
- Hay nghĩ "chat = chỉ model". Thực ra claude.ai cũng có harness; khác biệt là agent tự lặp trên môi trường của mình.
