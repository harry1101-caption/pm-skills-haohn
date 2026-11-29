# App Review Analyzer

Crawl review Google Play + Apple Store cho bất kỳ app nào, tự động phân loại
theo issue category, xuất ra 1 file Excel + 1 dashboard HTML. Chạy 1 lần
(không lặp lại theo lịch).

## Cài đặt

**Claude.ai / Claude Desktop:** tải file [`app-review-analyzer.skill`](app-review-analyzer.skill)
→ Settings → Capabilities → Skills → Upload skill.

**Claude Code:**

```bash
git clone https://github.com/harry1101-caption/pm-skills-haohn.git
mkdir -p ~/.claude/skills
unzip "pm-skills-haohn/Analyze App Reviews/app-review-analyzer.skill" -d ~/.claude/skills/
```

Sau đó chỉ cần nói: *"Phân tích review app com.example.app (Apple ID 123456789), đặt tên MyApp"*.

## Trước khi chạy: bật quyền truy cập mạng cho Claude

Skill cần crawl dữ liệu từ `play.google.com` và `itunes.apple.com`, nên phải bật
network egress cho Claude trước:

**Settings → Capabilities → Code execution and file creation → Allow network
egress → Domain allowlist → chọn "All domains"**

Nếu để mặc định "Package managers only" thì bước crawl sẽ bị chặn (lỗi kiểu
403 / không kết nối được). Nếu bạn dùng tài khoản Team/Enterprise, phần này
có thể do admin tổ chức cấu hình — cần xin quyền nếu bạn không tự đổi được.

## Cần cung cấp gì

| Thông tin | Bắt buộc? | Ví dụ |
|---|---|---|
| `app_id` (package name Google Play) | Có | `com.example.app` (lấy từ URL Play Store: `...id=THIS_PART`) |
| `apple_id` (ID số Apple Store) | Có | `123456789` (lấy từ URL App Store: `.../id123456789`) |
| `app_name` | Có | Dùng để đặt tên file |
| `country` / `language` | Không, mặc định `vn`/`vi` | |
| Số lượng crawl | Không, mặc định 1000/trang x 5 trang (Apple luôn giới hạn ~500 review) | |
| Taxonomy riêng | Không, có sẵn bộ mặc định | |
| Chế độ phân loại | Không, mặc định Standard Mode | |

Chỉ cần đưa app_id / apple_id / app_name, các phần còn lại Claude sẽ hỏi
hoặc tự dùng mặc định.

## 2 chế độ phân loại

**Standard Mode (mặc định, không cần setup gì)**
Claude tự đọc và phân loại từng review ngay trong hội thoại. Không cần API
key. Với số lượng review lớn sẽ chạy nhiều batch (Claude báo tiến độ), chậm
hơn nhưng không tốn phí.

**Fast Mode (tuỳ chọn, cần API key của bạn)**
Phân loại qua Anthropic API với 8 luồng song song → nhanh hơn nhiều với số
lượng review lớn. Cách bật:

1. Tự set key ở máy/môi trường của bạn (KHÔNG paste key vào chat), chọn 1
   trong 2 cách:
   ```bash
   export ANTHROPIC_API_KEY=sk-ant-...
   ```
   hoặc tạo file `.env` trong thư mục làm việc:
   ```
   ANTHROPIC_API_KEY=sk-ant-...
   ```
2. Báo Claude là muốn dùng Fast Mode cho lần chạy này.

Nếu chưa set key, script sẽ báo lỗi rõ ràng và Claude sẽ tự chuyển về
Standard Mode.

## Tuỳ chỉnh category (taxonomy)

Mặc định có sẵn bộ category chung: Bugs/Crashes, Performance/Speed,
Login/Account/KYC, Payment/Transaction Failure, Pricing/Fees, UX/UI,
Customer Support, Feature Request, Account Suspension/Lock, Other.

Muốn đổi category riêng cho sản phẩm của bạn: chỉ cần mô tả cho Claude,
Claude sẽ viết file taxonomy mới (tiếng Việt hay tiếng Anh đều được).

## Lưu ý

- Chạy 1 lần, không tích luỹ dữ liệu qua các lần chạy sau.
- Apple chỉ cho lấy tối đa ~500 review gần nhất, không có reply của dev.
- Cần môi trường có internet ra ngoài để crawl được 2 store.
- Fast Mode sẽ tốn phí API tính vào tài khoản chủ của key.
