# Subagents (khóa 4) — kiến thức cô đọng

Nguồn: trang khóa Introduction to subagents + docs `code.claude.com/docs/en/sub-agents` (đọc 2026-12-04;
docs bị cắt giữa chừng nên một phần lấy từ bản tóm tắt → tra lại khi cần chính xác).

## Là gì, khi nào dùng
- Trợ lý chạy trong **context riêng** (system prompt, tool, quyền riêng), chỉ trả về **bản tóm tắt**.
- Nên giao: việc đọc nhiều output, ít cần quay lại (đọc 40 file tìm chỗ gọi hàm); việc độc lập chạy song song;
  ý kiến thứ hai với context sạch. KHÔNG giao: việc nhỏ (tốn thêm chi phí/độ trễ), việc cần qua lại nhiều lượt với người dùng.
- Subagent thường **không thấy hội thoại** → prompt giao việc phải tự đủ (file, lỗi, kỳ vọng), đừng viết "chỗ vừa bàn".
- Có sẵn: Explore (chỉ đọc, tìm codebase), Plan (chỉ đọc, lúc plan mode), general-purpose (đủ tool).

## File & frontmatter
- Markdown, **thân file = system prompt**. Chỉ `name` + `description` bắt buộc; tên trường camelCase, trường lạ bị bỏ qua không báo lỗi.
- `tools` (allowlist; bỏ = nhận hết) / `disallowedTools`, `model` (`inherit`...), `maxTurns`, `isolation: worktree`,
  `skills`, `memory`, `hooks`. `description` giữ ngắn (chi tiết để trong system prompt).
- Nơi lưu, ưu tiên cao → thấp: managed settings > `--agents` > `.claude/agents/` (dự án) > `~/.claude/agents/` (cá nhân) > plugin.
  **Ngược skill** (skill: personal thắng project). Plugin bỏ qua `hooks`, `mcpServers`, `permissionMode`
  (suy luận: vì đều nâng quyền/chạy code) → cần hook thì đặt file trong `.claude/agents/`.

## Thiết kế tốt
Một subagent một nhiệm vụ · đầu ra có cấu trúc cố định · dặn **báo trở ngại** thay vì bịa · tool tối thiểu.

## Gotcha
- Bỏ Edit/Write nhưng còn **Bash** vẫn sửa được file → chặn thật: bỏ Bash / `disallowedTools` / hook.
- Mỗi lần gọi là instance mới (muốn tiếp tục phải resume). Subagent lồng tối đa 3 tầng mặc định.
- Gọi: nói tự nhiên, @-mention, hoặc `claude --agent <tên>` (cả phiên chạy như agent đó).
