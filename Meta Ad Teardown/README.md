# Meta Ad Teardown

Mổ xẻ **toàn bộ quảng cáo đang chạy trên Meta** (Facebook, Instagram, Messenger,
Threads) của một brand bất kỳ, rồi ra một trang HTML "playbook" trả lời câu hỏi:
*đối thủ đang theo đuổi chiến lược gì?* — không chỉ *họ đang chạy quảng cáo gì*.

Dữ liệu lấy từ [Meta Ad Library](https://www.facebook.com/ads/library/) (công khai,
không cần đăng nhập). Dành cho growth / product / marketing muốn đọc đối thủ.

![Ví dụ: phần chiến lược và vòng đời user trong playbook MoMo](playbook-example.png)

## Kết quả nhận được

Một trang HTML (kèm ảnh creative thật của brand), gồm:

| Phần | Trả lời câu hỏi |
|---|---|
| Nhận định chính + 4 con số | Brand đang dồn quảng cáo vào đâu |
| Chiến lược đọc ra được | 1 câu chiến lược, độ tin cậy, bằng chứng có số |
| Vòng đời user | Kéo mới → dùng lần đầu → thói quen → lòng tin → kéo lại: giai đoạn nào nhiều quảng cáo nhất |
| Timeline campaign | Campaign nào ra mắt ngày nào, chia thành các đợt, ngày cao điểm |
| Đặt cược và bỏ trống | 2–4 chỗ dồn lực nhất; sản phẩm brand có nhưng không quảng cáo (kèm giả thuyết vì sao) |
| So what | Nên học gì, tránh đối đầu ở đâu, khe hở để chen vào |
| Chiêu thức | Kỹ thuật copy/ưu đãi lặp lại, trích copy thật làm bằng chứng |
| Gợi ý push notification | Giả thuyết để A/B test, rút từ chiêu thức của đối thủ |
| Gallery campaign | Ảnh creative, ưu đãi, link về Ad Library |

Ví dụ thật đã chạy (12/2026):
- **MoMo** — 103 quảng cáo, 15 campaign: chạy theo đợt, dồn vào kéo user mới
  bằng hoàn tiền rồi bán chéo thanh toán gói đăng ký app; chỉ 10% quảng cáo dẫn về store.
- **ShopeePay** — 589 quảng cáo, 22 campaign: chạy liên tục bằng quảng cáo động (DCO),
  95% dẫn về store tải app, 44% quảng cáo là tín dụng (vay, trả sau, điểm tín dụng).

## Cài đặt

**Claude Code** (khuyên dùng — skill cần chạy trình duyệt headless trên máy bạn):

```bash
git clone https://github.com/harry1101-caption/pm-skills-haohn.git
mkdir -p ~/.claude/skills
unzip "pm-skills-haohn/Meta Ad Teardown/meta-ad-teardown.skill" -d ~/.claude/skills/
```

**Claude.ai / Claude Desktop:** tải file [`meta-ad-teardown.skill`](meta-ad-teardown.skill)
→ Settings → Capabilities → Skills → Upload skill. Cần bật network egress
(Settings → Capabilities → Code execution and file creation → Allow network egress →
"All domains") để truy cập `facebook.com`. Môi trường sandbox có thể không cài được
Chromium; nếu lỗi, dùng Claude Code.

Lần chạy đầu, Claude tự tạo môi trường Python và cài Playwright + Chromium
(~150 MB) trong thư mục làm việc. Cần Python 3.10+.

## Cách dùng

Chỉ cần nói với Claude:

- *"Teardown quảng cáo Meta của MoMo"*
- *"ShopeePay đang chạy ads gì trên Facebook, phân tích chiến lược giúp tui"*
- *"Cập nhật dữ liệu ads của MoMo"* (chạy lại để có lịch sử: campaign nào mới, campaign nào đã tắt)

Nếu muốn phần "So what" viết riêng cho sản phẩm của bạn, nói thêm sản phẩm của bạn là gì.

Claude sẽ:
1. Tìm page Facebook chính thức của brand (cảnh giác page giả mạo).
2. Thu toàn bộ quảng cáo đang chạy của page đó (thường 1–3 phút).
3. Đọc và gom quảng cáo thành campaign, gắn mục tiêu + giai đoạn vòng đời.
4. Đếm số liệu, viết nhận định chiến lược, rồi render trang HTML.

Toàn bộ dữ liệu nằm trong `./meta-ad-workspace/` (đổi bằng biến môi trường
`META_AD_WORKDIR`). Chạy nhiều brand trong cùng một workspace để so sánh dần.

## Cần cung cấp gì

| Thông tin | Bắt buộc? | Ví dụ |
|---|---|---|
| Tên brand | Có | `MoMo`, `ShopeePay`, `Cake by VPBank` |
| Domain hoặc page ID | Không — Claude tự tìm | `momo.vn`, `138010322921640` |
| Quốc gia | Không, mặc định `VN` | |
| Sản phẩm của bạn | Không — để viết "So what" riêng | |

## Hạn chế cần biết

- **Chỉ thấy quảng cáo đang chạy.** Muốn có lịch sử thì chạy lại định kỳ (tối đa 1 lần/ngày/brand).
- **Chỉ có ngày bắt đầu**, không có giờ, không có ngân sách, reach hay targeting
  (Meta chỉ công bố các thông tin này cho quảng cáo chính trị và quảng cáo ở EU).
  Số lượng quảng cáo ≠ ngân sách.
- **Chỉ là kênh quảng cáo trả tiền.** Kênh này nghiêng về kéo user mới; phần giữ chân
  (push, email, trong app) hầu như không lộ ra ở đây.
- **Nhận định là suy luận** của Claude từ nội dung quảng cáo — nên được người hiểu
  thị trường đọc lại trước khi dùng.
- Quảng cáo động (DCO): Meta tự ghép tiêu đề, nội dung và ảnh nên ảnh có thể không khớp tiêu đề.

## Lưu ý pháp lý

- Điều khoản của Meta không cho phép thu thập dữ liệu tự động khi chưa được cho phép.
  Skill chạy chậm, số lượng nhỏ, **không đăng nhập**, trên chính máy của bạn —
  bạn tự chịu trách nhiệm khi sử dụng.
- Ảnh creative thuộc bản quyền của brand. Playbook dùng để research nội bộ;
  muốn chia sẻ công khai thì render bằng `--no-images`.

## Cấu trúc skill

```
meta-ad-teardown/
├── SKILL.md                    # quy trình cho Claude
├── requirements.txt            # playwright, pillow
├── scripts/
│   ├── collect.py              # thu quảng cáo từ Ad Library (Playwright, headless, không đăng nhập)
│   ├── cluster.py              # gom quảng cáo giống nhau để Claude đọc
│   ├── label.py                # gắn campaign theo rule Claude viết
│   └── render.py               # render playbook HTML
├── references/
│   ├── schema.md               # schema dữ liệu campaign_events
│   └── labels-format.md        # định dạng file rule + nhận định
└── assets/
    └── example_labels_MoMo.json  # ví dụ đầy đủ
```
