<div align="center">

[English](README.md) · [ไทย](README.th.md) · **한국어**

# AsiaQR Studio <img src="bloo/bloo-wave.png" alt="Bloo, the AsiaQR mascot" height="48">

**LINE, 프롬프트페이, Wi-Fi, 구글 지도, 구글 리뷰용 예쁜 QR 코드를 무료로 — 광고 없음, 가입 없음, 만료 없음.**

### 👉 [지금 써보기 (무료, 가입 불필요)](https://balzocbear.github.io/asiaqr-studio/)

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![No ads](https://img.shields.io/badge/ads-none-brightgreen)
![100% in browser](https://img.shields.io/badge/runs-100%25%20in%20browser-orange)
[![GitHub stars](https://img.shields.io/github/stars/balzocbear/asiaqr-studio?style=flat&logo=github)](https://github.com/balzocbear/asiaqr-studio/stargazers)

![AsiaQR Studio](og-1280.png)

![AsiaQR Studio](preview.png)

![사용 모습](demo.gif)

</div>

## 💡 왜 만들었나요

무료 QR 생성 사이트는 대부분 광고투성이입니다. 유료이거나 회원가입을 요구하는 곳도 많고, 며칠 뒤 **QR이 작동하지 않게 되는** 곳도 있습니다. 구독하지 않으면 말이죠.

AsiaQR Studio는 진짜 무료 대안입니다.

- 광고 없음, 가입 없음, 체험 기간 없음
- 정적 QR이라 영원히 작동합니다
- 아시아를 위해 만들었습니다. LINE, 프롬프트페이, 그리고 작은 가게가 실제로 쓰는 기능들
- 일러스트 테마 144종으로 메뉴판, 간판, 테이블 카드에서도 예쁘게

![테마](themes.png)

## ✨ 만들 수 있는 QR

| 종류 | 기능 | 활용 예 |
|---|---|---|
| **LINE** | LINE ID(개인 또는 `@official`)를 입력하거나 기존 LINE QR 스크린샷을 넣으세요. | 바 카운터 카드. 손님이 스캔해서 가게를 LINE 친구로 추가. |
| **프롬프트페이** | 전화번호, 주민번호/사업자번호, 전자지갑 ID. 금액(THB)은 선택. | 길거리 노점 QR. 손님이 몇 초 만에 결제. |
| **Wi-Fi** | 네트워크 이름, 비밀번호, 보안 방식, 숨김 네트워크. | 바나 카페 테이블 카드. Wi-Fi와 메뉴를 한 번에. |
| **구글 지도** | 공유 링크를 붙여넣거나 가게 이름과 도시를 입력. | 배달 봉투 스티커. 스캔하면 지도에서 가게가 열려요. |
| **구글 리뷰** | "리뷰 요청" 링크 또는 Place ID를 붙여넣기. | 계산대 QR. "맛있게 드셨나요? 리뷰를 남겨주세요." |

모든 종류에서 가능한 것:

- 11개 카테고리의 **테마 144종** (만화·애니, 동물, 나라, 귀여움, 사이버, 게임, 음식, 자동차, 스포츠, 여행, 축제, 클래식)
- **태국의 오늘의 행운 색**(일요일 빨강, 월요일 노랑, 화요일 분홍…)을 누르면 QR이 그 색으로 바뀌고, 스캔도 그대로 잘 돼요.
- 색상, 그라데이션, 점 모양, 모서리 모양 변경
- 가운데에 로고나 사진 넣기 (선택 사항. 기본은 깔끔한 QR)
- **"스캔 가능 ✓" 배지**: 다운로드 전에 QR을 자동으로 다시 읽어 확인합니다
- **HD PNG** 다운로드 (2048 px)
- **English, ไทย, 한국어, Français** 지원

## 🚀 사용 방법

1. **종류를 고르세요.** LINE, 프롬프트페이, Wi-Fi, 구글 지도, 구글 리뷰
2. **정보를 입력**하고 테마를 고르세요.
3. **HD PNG를 다운로드**해서 인쇄하거나 올리세요.

## 🔒 개인정보

- **아무것도 업로드되지 않습니다.** 모든 작업이 브라우저 안에서 이루어지고, 중간 서버가 없습니다.
- **추적도 계정도 없습니다.**
- **정적 QR입니다.** 데이터가 QR 안에 직접 들어 있어서 만료되지 않고, 저희 서비스에 의존하지 않습니다.

## ❓ 자주 묻는 질문

**정말 무료인가요?**
네. 광고도 제한도 없습니다.

**QR이 만료되나요?**
아니요. 정적 QR이라 한 번 받으면 안의 링크나 정보가 유효한 한 계속 작동합니다.

**해외 은행 앱으로 프롬프트페이 QR을 스캔할 수 있나요?**
아니요. 프롬프트페이는 **태국 은행 앱에서만** 작동합니다 (태국 전자지갑 포함). 프롬프트페이 자체의 방식입니다.

**제 사업에 써도 되나요?**
네. MIT 라이선스입니다. 가게든 고객 작업이든 자유롭게 쓰세요.

**설치해야 하나요?**
아니요. 링크를 열면 바로 사용할 수 있어요.

## 🛠️ 직접 실행하기

`index.html` 파일 하나와 `bg/` 폴더가 전부입니다. 브라우저에서 `index.html`을 열거나, GitHub Pages, Netlify 같은 정적 호스팅에 폴더를 올리세요.

## 🤝 기여하기

테마와 번역은 언제나 환영입니다. 처음 시작하기 좋은 이슈:

- **언어 추가** (일본어, 베트남어, 인도네시아어…)
- **테마 추가** (`bg/` 폴더에 새 배경 이미지)

버그를 발견하면 Issue로 알려주세요. 작은 풀 리퀘스트도 좋아요.

## ⭐ 도움이 되셨다면 스타를 눌러주세요

클릭 한 번이 다른 작은 가게들이 이 도구를 찾는 데 큰 도움이 됩니다. 감사합니다!

## 크레딧

파타야의 **Bear**가 만들었습니다 🐻

- [qr-code-styling](https://github.com/kozakdenys/qr-code-styling) (MIT)
- [jsQR](https://github.com/cozmo/jsQR) (Apache-2.0)
- 테마 배경은 AI로 생성했습니다.

## 면책 조항

AsiaQR Studio는 독립 프로젝트입니다. LINE / LY Corporation, 프롬프트페이 / 태국 중앙은행 / NITMX, Google과 제휴, 승인, 후원 관계가 없습니다. 모든 이름과 상표는 각 소유자의 것입니다.

## 라이선스

[MIT](LICENSE)
