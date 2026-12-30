<p align="center"><img src="images/banner-en.png" alt="BlazeHTTP"></p>

# BlazeHTTP: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Measure how well a WAF blocks attacks, and how often it blocks normal traffic.

Download: [PowerPoint](blazehttp-en.pptx) · [PDF](blazehttp-en.pdf)

## Numbers instead of impressions

| Before | With this project |
| --- | --- |
| A WAF is judged by a few hand-made attack requests | More than 33,000 labelled samples run in one go |
| Only blocked attacks are counted | Normal requests blocked by mistake are counted too |
| Results are hard to compare between products | The same samples and the same four metrics each time |

## What you get from a run

<img src="images/features-en.png" alt="Sample library; Detection rate; False positives; Response time; Desktop version; Tunable">

## How a test runs

<img src="images/flow-en.png" alt="Check → Send → Compare → Report">

## In the repository

| Part | What it does |
| --- | --- |
| testcases/ | Samples: .white is a normal request, .black is an attack |
| Command line version | Flags -t, -c, -g, -timeout, -H and -rps |
| gui/ | Desktop version for macOS and Windows |
| build.sh | Builds the binary into build/ |

## First measurement

1. Put a test site behind the WAF you want to measure
2. Build the tool or pull the Docker image
3. Run it with -t and the address of the test site
4. Compare the four metrics after each rule change

```bash
git clone https://github.com/hitechcloudvn/blazehttp.git
cd blazehttp && bash build.sh

# only test a site you are allowed to test
./build/blazehttp -t https://waf-test.example.com

# or with Docker
docker run --rm --net=host hitechcloudvn/blazehttp:latest \
  /app/blazehttp -t https://waf-test.example.com
```

## Use it with care

- **It sends real attacks.** Run it only against systems you own or have permission to test
- **A WAF must answer.** The tool stops at the start if the target does not block a test request
- **Few malicious samples.** Attack samples are about 2% of the library, read detection rate and false positives together

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](blazehttp-en.pdf)
