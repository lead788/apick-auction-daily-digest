# apick-auction-daily-digest

지역·종류·기일 조건으로 경매 물건을 검색해 감정가·최저가·유찰 횟수 표를 만들고 유찰이 많은 물건을 표시합니다.

[![license: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) ![node](https://img.shields.io/badge/node-18%2B-339933) [![APICK](https://img.shields.io/badge/API-apick.app-0a7cff)](https://apick.app)

자동화 툴 · [에이픽(APICK)](https://apick.app) REST API 를 API 키로 호출하는 Node.js 명령줄 도구입니다.

## 하는 일

- 법원·종류·시도·기일·가격 조건 검색
- 감정가·최저가·유찰 횟수·매각기일 표
- 유찰 2회 이상 물건 플래그

## 설치

```bash
git clone https://github.com/lead788/apick-auction-daily-digest.git
cd apick-auction-daily-digest
cp .env.example .env   # APICK_API_KEY 를 채웁니다
node bin/auction-daily-digest.mjs --help
```

Node.js 18 이상이면 됩니다. 별도 패키지 설치(`npm install`)가 필요 없습니다.

API 키는 [apick.app](https://apick.app) 가입 후 마이페이지에서 발급합니다. 키는 환경변수 `APICK_API_KEY`(또는 현재 폴더의 `.env`)로만 받으며, 명령줄 인자로는 받지 않습니다.

## 사용법

```bash
node bin/auction-daily-digest.mjs --sido 서울특별시 --kind 아파트
```

**입력** — 입력 파일이 없습니다. 옵션만으로 실행합니다.

**옵션**

| 옵션 | 설명 | 기본값 |
| --- | --- | --- |
| `--court` | 법원 이름 앞부분 | - |
| `--kind` | 물건 종류(아파트·토지 등) | - |
| `--sido` | 시·도 | - |
| `--sigungu` | 시·군·구 | - |
| `--from` | 매각기일 시작 YYYY-MM-DD | - |
| `--to` | 매각기일 끝 YYYY-MM-DD | - |
| `--min` | 최저가 하한(원) | - |
| `--max` | 최저가 상한(원) | - |
| `--page` | 쪽 번호 | `1` |
| `--out <파일>` | 결과 저장. 확장자(csv·json·md·html)로 형식 결정 | 표준 출력 |
| `--format <형식>` | csv · json · md · html | `md` |
| `--dry-run` | 호출하지 않고 요청 계획만 출력 | - |
| `--yes` | 10회 초과 호출 확인 | - |
| `--limit <N>` | 앞의 N건만 처리 | 전체 |
| `--delay <ms>` | 호출 사이 대기 | `0` |

## 결과 예시

아래는 모의 응답으로 만든 예시입니다(값은 가상입니다).

| 사건번호 | 물건 | 법원 | 소재지 | 종류 | 감정가 | 최저가 | 유찰 | 매각기일 | 플래그 | 처리상태 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025타경12345 | 1 | 예시지방법원 | 서울특별시 관악구 봉천동 1675-8 | 아파트 | 450,000,000 | 288,000,000 | 2 | 2026-12-22 | 유찰 2회 이상 | 완료 |
| 2025타경22222 | 1 | 예시지방법원 | 서울특별시 서초구 방배동 12-3 | 다세대 | 300,000,000 | 300,000,000 | 0 | 2026-12-24 |  | 완료 |

결과 열: `사건번호`, `물건`, `법원`, `소재지`, `종류`, `감정가`, `최저가`, `유찰`, `매각기일`, `플래그`, `처리상태`

플래그 규칙: `유찰 2회 이상`

## 호출하는 API

`POST /rest/court_auction_search`

호출마다 에이픽 포인트가 차감될 수 있습니다. 실제 사용량은 응답의 사용 포인트(요약 줄에 표시)로 확인하세요. 10회를 넘는 호출은 `--yes` 없이는 실행되지 않으므로, 먼저 `--dry-run` 으로 호출 횟수를 확인하세요. 요청 제한(429)·일시 점검(503) 응답만 자동으로 다시 시도하며, 그 외 실패는 다시 시도하지 않습니다(중복 과금 방지).

## 테스트

```bash
node --test
```

시험은 모의 응답만 사용하므로 API 키·네트워크·포인트가 필요 없습니다.

## 보안

- API 키를 코드·명령줄·로그에 남기지 마세요. `.env` 는 `.gitignore` 에 포함되어 있습니다.
- CSV 로 저장할 때 `=`, `+`, `-`, `@` 로 시작하는 값은 스프레드시트 수식 주입을 막기 위해 앞에 작은따옴표를 붙입니다.
- 개인정보가 담긴 입력·결과 파일은 보관 기간과 접근 권한을 직접 관리하세요.

## 문의

[apick.app](https://apick.app) 또는 helloworld@codeline.kr

## 라이선스

[MIT](LICENSE)
