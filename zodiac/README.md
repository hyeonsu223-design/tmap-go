# /zodiac/ — 2027 정미년 12띠 무료운세

- 공개 URL: https://hyeonsu223-design.github.io/tmap-go/zodiac/
- 리드 채널: https://litt.ly/myeongnijeongbon (명리정본)
- `?utm_source=...&utm_medium=...&utm_campaign=...` 로 들어오면 본문 CTA 링크로 UTM이 그대로 전달됩니다. `?z=rabbit` 처럼 띠 key를 붙이면 해당 띠 결과가 자동으로 열립니다.

## 2026-12-13 배포 메모

원본: 피클 2호기 전달본 `0-zodiac_deploy.html`(365줄). 문구·디자인은 손대지 않고 내부 상대경로 4개만 리틀리 허브로 치환했습니다.

| 위치 | 원래 경로 | 현재 |
|---|---|---|
| `#ctaFree` (무료 맛보기 버튼) | `./free.html` | `https://litt.ly/myeongnijeongbon` |
| `#navHub` (전체 메뉴 허브) | `./index.html` | `https://litt.ly/myeongnijeongbon` |
| `#navFree` (10초 무료 사주) | `./free.html` | `https://litt.ly/myeongnijeongbon` |
| `#navGunghap` (무료 2인 궁합) | `./gunghap.html` | `https://litt.ly/myeongnijeongbon` |

`free.html`, `gunghap.html`이 이 폴더에 추가되면 해당 href를 상대경로로 되돌리면 됩니다(스크립트의 `ctaFree` 재설정 줄 `withUtm(CHANNEL_URLS.littly, ...)` 도 함께).
