# Đọc bằng chứng của phiên `-p` không giám sát

## "Xanh" không có nghĩa là đúng
- `is_error: false` + `subtype: "success"` = phiên **chạy xong**, không lỗi hạ tầng. KHÔNG có nghĩa test đã chạy.
- `result` là Claude tự tóm tắt = **tuyên bố**. Bằng chứng nằm ở `permission_denials` + transcript.
- Ví dụ thật 2026-12-03: 3 lệnh `python3 -m unittest` đều bị từ chối quyền → test chưa chạy lần nào,
  nhưng JSON vẫn `success`.

## Checklist 3 câu
1. Lệnh kiểm chứng có được chạy không, hay bị từ chối quyền?
2. Exit code là gì?
3. Claude có sửa test để cho qua không? (`git diff` file test)

## Công cụ đọc
| Muốn | Dùng |
|---|---|
| Tổng quan | `claude -p "..." --output-format json > out.json` → `result`, `session_id`, `permission_denials` |
| Hỏi lại phiên | `claude -p --resume <session_id> "liệt kê lệnh đã chạy và exit code"` |
| Từng tool call | `claude --resume <id>` rồi `Ctrl+O` |
| Bản người đọc | `/export file.txt` |
| File gốc | `~/.claude/projects/<project>/<session-id>.jsonl` |

## Gotcha
- Phiên `-p` **không hiện trong `/resume` picker** → phải lưu `session_id`.
- Transcript tự xóa sau 30 ngày (`cleanupPeriodDays`); `--no-session-persistence` thì không có gì để đọc.
- `.jsonl`: mỗi dòng 1 JSON. Lệnh Claude chạy = `assistant` có `tool_use`; output = `user` có `tool_result`.
  Có nhiều loại bản ghi nội bộ (`atis-latch`, `data-flow-records`...) → **định dạng đổi theo version**,
  không viết script parse lâu dài; tự động hóa thì dùng JSON của `-p` hoặc `transcript_path` của hook.
- Lệnh ghép (`cd x && python ...`) khó khớp allowlist hơn lệnh đơn. Muốn `-p` tự chạy test thì
  thêm `python3 -m unittest` vào allowlist `.claude/settings.json`.
