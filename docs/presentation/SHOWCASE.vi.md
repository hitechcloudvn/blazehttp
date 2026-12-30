<p align="center"><img src="images/banner-vi.png" alt="BlazeHTTP"></p>

# Showcase: BlazeHTTP

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Đo xem WAF chặn tấn công tốt đến đâu và chặn nhầm khách thường bao nhiêu.

Tải về: [PowerPoint](blazehttp-vi.pptx) · [PDF](blazehttp-vi.pdf)

## Có số liệu thay cho cảm tính

| Trước đây | Với dự án này |
| --- | --- |
| Đánh giá WAF bằng vài yêu cầu tấn công tự gõ | Hơn 33.000 mẫu có nhãn chạy trong một lượt |
| Chỉ đếm số tấn công bị chặn | Đếm cả yêu cầu bình thường bị chặn nhầm |
| Khó so sánh giữa các sản phẩm | Luôn cùng bộ mẫu và cùng bốn chỉ số |

## Một lượt chạy cho biết gì

<img src="images/features-vi.png" alt="Thư viện mẫu; Tỷ lệ phát hiện; Chặn nhầm; Thời gian phản hồi; Bản cửa sổ; Chỉnh được">

## Các bước của một lượt đo

<img src="images/flow-vi.png" alt="Kiểm tra → Gửi mẫu → Đối chiếu → Báo cáo">

## Trong repo có gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| testcases/ | Bộ mẫu: .white là yêu cầu bình thường, .black là tấn công |
| Bản dòng lệnh | Các cờ -t, -c, -g, -timeout, -H và -rps |
| gui/ | Bản cửa sổ cho macOS và Windows |
| build.sh | Biên dịch tệp chạy vào build/ |

## Lần đo đầu tiên

1. Đặt một website thử phía sau WAF cần đo
2. Biên dịch công cụ hoặc kéo image Docker
3. Chạy với -t và địa chỉ website thử
4. So bốn chỉ số sau mỗi lần đổi luật

```bash
git clone https://github.com/hitechcloudvn/blazehttp.git
cd blazehttp && bash build.sh

# only test a site you are allowed to test
./build/blazehttp -t https://waf-test.example.com

# or with Docker
docker run --rm --net=host hitechcloudvn/blazehttp:latest \
  /app/blazehttp -t https://waf-test.example.com
```

## Dùng cẩn thận

- **Công cụ gửi tấn công thật.** Chỉ chạy với hệ thống của bạn hoặc được phép kiểm thử
- **Mục tiêu phải có WAF.** Công cụ dừng ngay từ đầu nếu yêu cầu thử không bị chặn
- **Ít mẫu độc hại.** Mẫu tấn công chỉ khoảng 2% thư viện, nên đọc tỷ lệ phát hiện cùng tỷ lệ chặn nhầm

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](blazehttp-vi.pdf)
