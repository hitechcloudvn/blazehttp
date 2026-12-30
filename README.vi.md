<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="BlazeHTTP: Đo xem WAF chặn tấn công tốt đến đâu và chặn nhầm khách thường bao nhiêu"></p>

# BlazeHTTP

[English](README.md) · **Tiếng Việt**

BlazeHTTP phát lại một thư viện yêu cầu HTTP thật vào website đứng sau tường lửa ứng dụng web. Mỗi mẫu được ghi nhãn bình thường hoặc độc hại, nên công cụ tính được tỷ lệ phát hiện, tỷ lệ chặn nhầm, độ chính xác và thời gian phản hồi trung bình. Có bản dòng lệnh và bản cửa sổ, đều viết bằng Go.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/blazehttp-vi.pptx), [PDF](docs/presentation/blazehttp-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Một lượt chạy cho biết gì: Thư viện mẫu; Tỷ lệ phát hiện; Chặn nhầm; Thời gian phản hồi; Bản cửa sổ; Chỉnh được"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Kiểm tra → Gửi mẫu → Đối chiếu → Báo cáo"></p>

## Các chỉ số kiểm thử

|  Chỉ số   | Mô tả  | Cách tính  |
|  ----  | ----  | ----  |
| Tỷ lệ phát hiện  | Phản ánh mức độ đầy đủ của khả năng phát hiện của WAF; nếu không phát hiện được mẫu nào thì gọi là "bỏ sót". | Số mẫu tấn công bị chặn  |
| Tỷ lệ dương tính giả  | Phản ánh sự can thiệp vào lưu lượng bình thường; kết quả không đáng tin bị coi là "dương tính giả". | Số mẫu bình thường bị chặn  |
| Độ chính xác  | Chỉ số độ chính xác kết hợp tỷ lệ phát hiện và tỷ lệ dương tính giả, tránh tập trung quá mức vào bỏ sót hoặc dương tính giả. |  |
| Thời gian phát hiện  | Phản ánh hiệu năng của WAF; thời gian tiêu tốn càng lớn nghĩa là hiệu năng càng kém. |  |

## Ví dụ mẫu

```bash
# Mẫu bình thường: testcases/00/02/5ebf56a710da27b73a9ad59219f0.white
GET /rc-virtual-list@3.5.2/lib/hooks/useHeights.js HTTP/1.1
Host: npm.staticblitz.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36
Accept: */*
Origin: https://stackblitz.com
Sec-Fetch-Site: cross-site
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://stackblitz.com/
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9,en-US;q=0.8,en;q=0.7

# Mẫu độc hại: testcases/8a/36/0bbc7685860c526e33f3cbd83f9c.black
GET /vulnerabilities/sqli_blind/?id=1%27+or+%27%27%3D%27&Submit=Submit HTTP/1.1
Host: dvwa.example
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Referer: http://dvwa.example/vulnerabilities/sqli_blind/?id=1%27+and+%27%27%3D%27&Submit=Submit
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9,en-US;q=0.8,en;q=0.7
Connection: close
```

## Hiệu quả kiểm thử

### [CloudFlare](https://www.cloudflare.com/) vs [ModSecurity](https://github.com/owasp-modsecurity/ModSecurity) vs [HiTechCloud vCWAF](https://hitechwaf.vn)

| Chỉ số | CloudFlare, bản miễn phí | ModSecurity, PARANOIA Level 1 | ModSecurity,  PARANOIA Level 4 | HiTechCloud vCWAF, bản miễn phí, chế độ Balance | HiTechCloud vCWAF, bản miễn phí, chế độ Strict |
| --- | --- | --- | --- | --- | --- |
| Tổng số mẫu | 33669 | 33669 | 33669 | 33669 | 33669 |
| Thành công | 33350 | 33669 | 33669 | 33669 | 33669 |
| Lỗi | 319 | 0 | 0 | 0 | 0 |
| **Tỷ lệ phát hiện (càng cao càng tốt)** | 10.70% (Tổng mẫu độc hại: 570, Chặn đúng: 61, Bỏ sót: 509) | 69.74% (Tổng mẫu độc hại: 575, Chặn đúng: 401, Bỏ sót: 174) | **94.61%** (Tổng mẫu độc hại: 575, Chặn đúng: 544, Bỏ sót: 31) | 71.65% (Tổng mẫu độc hại: 575, Chặn đúng: 412, Bỏ sót: 163) | 76.17% (Tổng mẫu độc hại: 575, Chặn đúng: 438, Bỏ sót: 137) |
| **Tỷ lệ dương tính giả (càng thấp càng tốt)** | 0.07% (Tổng mẫu bình thường: 32780, Qua đúng: 32757, Dương tính giả: 23) | 17.58% (Tổng mẫu bình thường: 33094, Qua đúng: 27275, Dương tính giả: 5819) | 52.46% (Tổng mẫu bình thường: 33094, Qua đúng: 15732, Dương tính giả: 17362) | **0.07%** (Tổng mẫu bình thường: 33094, Qua đúng: 33071, Dương tính giả: 23) | 0.22% (Tổng mẫu bình thường: 33094, Qua đúng: 33021, Dương tính giả: 73) |
| **Độ chính xác (càng cao càng tốt)** | 98.40% (Chặn đúng + Qua đúng) / Tổng số mẫu | 82.20% (Chặn đúng + Qua đúng) / Tổng số mẫu | 48.34% (Chặn đúng + Qua đúng) / Tổng số mẫu | **99.45%** (Chặn đúng + Qua đúng) / Tổng số mẫu | 99.38% (Chặn đúng + Qua đúng) / Tổng số mẫu |
| Thời gian trung bình | 288.96 mili giây | 31.15 mili giây | 28.89 mili giây | 70.05 mili giây | 64.34 mili giây |

## Cài đặt và sử dụng

### Docker

```bash
# kéo image mới nhất từ DockerHub
docker pull hitechcloudvn/blazehttp:latest
# chạy kiểm thử
docker run --rm --net=host hitechcloudvn/blazehttp:latest /app/blazehttp -t <URL>
```

Các bản dựng biên dịch sẵn từ GitHub CI đã được đăng lên Releases để tải trực tiếp phiên bản mới nhất [tại đây](https://github.com/hitechcloudvn/blazehttp/releases).

**Dòng lệnh**

**GUI** (macOS & Windows)

> Nếu gặp lỗi như **untrusted** hoặc **moved to trash** trên macOS, chạy lệnh sau trước khi mở lại:
> ``` bash
> sudo xattr -d com.apple.quarantine blazehttp_1.0.0_darwin_arm64.app
> ```

## Biên dịch cục bộ

Dự án chỉ phụ thuộc vào ngôn ngữ lập trình Go; vì vậy môi trường của bạn cần có Go, tải tại [đây](https://go.dev/dl/).

### Phiên bản dòng lệnh

```bash
# Clone mã nguồn
git clone https://github.com/hitechcloudvn/blazehttp.git && cd blazehttp
# Biên dịch cục bộ
bash build.sh # Sau khi chạy, tìm 'blazehttp' trong thư mục 'build'
# Chạy
./build/blazehttp -t https://example.org
```

### Phiên bản GUI

GUI được xây dựng bằng [fyne](https://github.com/fyne-io/fyne).

```bash
# Clone mã nguồn
git clone https://github.com/hitechcloudvn/blazehttp.git && cd blazehttp
# Chạy cục bộ
go run gui/main.go
```

> Nếu cần đóng gói cục bộ, xem [tài liệu đóng gói](https://docs.fyne.io/started/packaging) của fyne
> Để đóng gói đa nền tảng, xem [fyne-cross](https://docs.fyne.io/started/cross-compiling)

## Đóng góp

Chúng tôi hoan nghênh mọi đóng góp, dù là thêm mẫu mới, tính năng, sửa lỗi, tối ưu hiệu năng hay bất kỳ điều gì khác. Trân trọng và cảm ơn mọi nỗ lực của bạn

## Star

Nếu bạn thấy hữu ích, đừng ngần ngại tặng một Star

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
