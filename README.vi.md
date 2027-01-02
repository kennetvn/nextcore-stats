# NextCore

[English](README.md)

NextCore là bộ phần mềm được xây và vận hành cùng AI agent: nền tảng đặt phòng đang chạy thật, trình duyệt nhiều profile điều phối đội agent viết mã trên nhiều máy, extension trình duyệt, và các công cụ mở sinh ra từ quá trình đó.

## Sản phẩm

| Sản phẩm | Là gì | Liên kết |
|---|---|---|
| **HomestayNextCore** | Đặt chỗ ở đã kiểm duyệt tại Đà Lạt, Phan Thiết, Nha Trang: xem ngày còn phòng, nhắn thẳng chủ nhà | [homestaynextcore.org](https://homestaynextcore.org) |
| **NextCore Browser** | Profile trình duyệt tách biệt (dữ liệu Chromium, proxy hoặc VPN, vân tay riêng) cùng đội AI agent và công cụ cho developer, chạy trên Windows, macOS, Linux. Thương mại, mã đóng | [Tải về](https://github.com/kennetvn/nextcore-browser-releases/releases/latest) · [Tài liệu](https://docs.nextcoreops.com) |
| **NextCore Agent** | CRM hội thoại tự chạy trên máy của bạn: web chat, Agent trả lời theo luật, bảng sản phẩm và tài liệu, không chắc thì gọi người | [agent.nextcoreops.com](https://agent.nextcoreops.com) · [Mã nguồn](https://github.com/kennetvn/nextcore-agent-public) |
| **NextCore Capture** | Chụp và quay màn hình bằng một phím tắt; không tài khoản, không thu thập dữ liệu. MIT | [Mã nguồn](https://github.com/kennetvn/nextcore-capture) |
| **nextcore-skills** | Skill và bộ kiểm không phụ thuộc cho AI agent viết mã (marketplace plugin Claude Code), rút ra từ sản phẩm thật | [Mã nguồn](https://github.com/kennetvn/nextcore-skills) |

Trang chủ: [nextcoreops.com](https://nextcoreops.com)

## Trong NextCore Browser

- **NEXTCORE TERMINAL**: tab Claude Code, Codex, Gemini CLI, Antigravity của mọi máy trên một màn hình.
- **NextCore Command**: giao issue GitHub cho agent, khoá tệp, nghiệm thu bằng bằng chứng (commit, CI, số đo).
- **NextCore Kernel**: bộ quyết định vận hành, ví dụ chọn model theo rủi ro của việc.
- **NextCore E2E** và **NEXTCORE DESIGN**: đo trang web trên profile đã đăng nhập; vẽ giao diện trước khi viết mã.
- **Local API, CDP, MCP** trên `127.0.0.1` cho Playwright, Puppeteer và agent.

## Quy mô mã nguồn

CI đếm mỗi ngày một lần trên các tệp git theo dõi: ứng dụng web, extension và NextCore Browser.

<p align="center"><img src="quy-mo.vi.svg" alt="Quy mô mã NextCore: tệp, dòng và ước tính COCOMO" width="820"></p>

- Chỉ đếm dòng không trống. Bỏ kế hoạch, đầu ra build, bundle nén và tệp trên 1,5 MB.
- COCOMO là ước tính bậc độ lớn công làm lại, không phải định giá.
- Số thô: [quy-mo.json](quy-mo.json).

Repo này do CI ghi đè, không giữ lịch sử.
