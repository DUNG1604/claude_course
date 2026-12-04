# Agent skills (khóa 3) — kiến thức cô đọng

Nguồn: trang khóa Introduction to agent skills + docs `code.claude.com/docs/en/skills` (đọc 2026-12-04).
Chi tiết có thể đổi theo version → khi cần chính xác thì tra lại docs.

## Skill là gì
- Thư mục có `SKILL.md`: YAML frontmatter (bắt đầu dòng 1) + hướng dẫn Markdown. Claude tự dùng khi hợp,
  hoặc gọi `/tên`. `.claude/commands/` là định dạng cũ, docs ưu tiên skill.
- Vị trí: enterprise > personal (`~/.claude/skills/`) > project (`.claude/skills/`); plugin gọi `/plugin:skill`.

## Frontmatter đáng nhớ (tất cả tùy chọn, chỉ khuyến nghị `description`)
- `description`: Claude dựa vào đây để quyết định dùng skill. Đặt use case chính lên đầu, dùng từ khóa
  người dùng thật sự nói. `description` + `when_to_use` bị cắt ở 1.536 ký tự.
- `disable-model-invocation: true`: chỉ người gọi được (hợp việc có tác dụng phụ). `user-invocable: false`: chỉ Claude.
- `allowed-tools`: **duyệt trước** tool (đỡ bị hỏi quyền), KHÔNG giới hạn tool khác. Muốn chặn → `disallowed-tools`.
- `context: fork`: chạy trong subagent riêng, không thấy lịch sử hội thoại. `paths`: chỉ kích hoạt với file khớp glob.

## Progressive disclosure
Khởi động: chỉ nạp `name` + `description`. Kích hoạt: nạp cả `SKILL.md` (giữ < 500 dòng). Khi cần: file phụ
(`reference.md`...); script được **chạy**, không nạp vào context. Độ dài SKILL.md không ảnh hưởng việc khớp skill.

## Skill hay thứ khác?
Skill = quy trình nạp khi cần · CLAUDE.md = luôn đúng, mọi phiên · Subagent = tách context · Hook = bắt buộc,
tất định · MCP = chạm hệ thống ngoài (skill dạy cách dùng tool MCP).

## Gotcha
- Frontmatter hỏng → skill vẫn nạp với **metadata rỗng**: `/tên` chạy được nhưng Claude không tự khớp được.
  Gỡ lỗi: `claude --debug`, `claude plugin validate`, xem skill có trong danh sách không, thử `/tên`.
- Sau compact mỗi skill chỉ nạp lại 5.000 token đầu (tổng 25.000) → để phần quan trọng lên đầu.
- Sửa skill có hiệu lực trong phiên; không thì `/reload-skills`.
- Nhầm hay gặp: `allowed-tools` ≠ giới hạn quyền (2026-12-04 trả lời "phạm vi skill" là chưa chuẩn).
