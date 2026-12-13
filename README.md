# font-repo — 상업용 무료 폰트 데이터셋 API

상업 콘텐츠(영상·이미지·웹툰·웹)에 쓸 수 있는 무료 폰트의 메타데이터와 공식 링크를 JSON으로 제공합니다.
폰트 파일 자체는 포함하지 않으며, 각 폰트의 공식 배포처 링크만 제공합니다.

## API 주소

- 전체 데이터셋: https://raw.githubusercontent.com/galaga0128/font-repo/main/fonts.json

## 구성 (fonts.json v0.3.3)

- `fonts` — Google Fonts 한글 38종. 라이선스는 google/fonts 저장소의 OFL.txt(SHA256 근거 포함)로 검증됨.
- `public_data_fonts` — 공공데이터포털 한국저작권위원회 무료폰트 목록(328행)에서 공식 배포처 라이선스를 검증한 252패밀리. (김정철 서체 3종은 공유마당 OFL 표기와 배포처 공지의 수정 금지 조건이 충돌해, 서울시 서체 19행은 공식 페이지 제1유형 표기와 소개 글 제4유형 표기가 상충해 보류 제외)
- `noonnu_fonts` — 눈누 무료 폰트 목록에서 제작사·배포처 공식 페이지로 라이선스를 검증한 666패밀리(2026-12-09 전수 검증 1,045종 중 검증 완료분). `public_data_fonts`와 합치지 않고 출처를 분리 유지한다. 산돌구름 재게시 원문은 제작사 직접 확인이 아니므로 근거로 인정하지 않는다.
- 모든 항목에는 안정 식별자 `font_id`가 있다 (Google: `g-<family 슬러그>`, 공공데이터: `pd-<저작물일련번호>`, 눈누: `nn-<일련번호>`). 과거에 공유된 선택 정보는 `font_id`로 최신 데이터와 대조한다.
- `held_fonts` — 라이선스 근거 충돌로 보류된 폰트(김정철 서체 3종·서울시 서체 19행)의 ID·사유·근거. 적용 대상이 아니다.
- `held_noonnu_fonts` — 눈누 검증분 중 라이선스 근거 충돌로 보류된 33패밀리의 ID·사유·근거. 적용 대상이 아니다.
- 이 레포는 폰트 파일을 미러링하지 않는다. 사용자 프로젝트에서 자체 호스팅·번들할 때는 해당 배포본의 라이선스와 고지 조건을 따른다.
  - `verdict`: verified_ofl / verified_kogl1(공공누리 제1유형) / verified_kogl3(제3유형, 변경 금지) / verified_custom_commercial(제작사 자체 라이선스)
  - `evidence_tier`: publisher_official(제작자 공식 페이지 직접 확인) / gongu_secondary(공유마당·공공누리 공식 목록 표기 확인) / google_fonts_dataset
  - `evidence_url`: 라이선스 근거 공식 페이지
  - `terms_summary`: 공식 페이지에 명시된 이용 조건 요약
- `candidates` — Google API에 아직 없는 후보 13종 (42dot Sans, 바탕·돋움·굴림·궁서 계열, D2Coding ligature·GalmuriMono 7/9/11). Fontsource 목록과 겹치는 기존 검증분(D2Coding·Galmuri·Kakao·LINE Seed·SUIT)은 `noonnu_fonts` 항목의 `fontsource_family`로 연결한다. 공개 목록에 포함되지 않음.

## AI에서 사용하는 방법

폰트 미리보기 페이지에서 고른 폰트의 "AI용 가이드"를 복사해 AI에게 주면, 데이터셋 조회 → 사용 전 공식 페이지 재확인 → 공식 배포처에서 파일 수신 → 적용까지 한 흐름으로 처리할 수 있습니다.

Codex·Claude Code 등에서 아래처럼 요청하면 됩니다.

```
https://raw.githubusercontent.com/galaga0128/font-repo/main/fonts.json 에서
상업 콘텐츠에 쓸 수 있는 한글 폰트 목록을 가져와서, 용도에 맞는 폰트를 골라줘.
각 폰트의 라이선스(license_name, verdict)와 evidence_url의 공식 조건을 확인하고,
폰트 파일은 공식 링크에서 받도록 안내해줘.
```

## 주의

- 이 데이터셋은 라이선스 검증 기록이며, 실제 사용 전에는 각 폰트의 `evidence_url`에서 최신 조건을 다시 확인하세요.
- 공공누리 제1·3유형은 출처표시가 필요합니다. 제3유형은 변경이 금지됩니다.
- `verified_custom_commercial`은 OFL이 아닌 제작사 자체 라이선스입니다. `terms_summary`의 추가 조건(유료 판매 금지 등)을 확인하세요.
- 폰트 파일의 재배포·미러링은 하지 않습니다.

## 변경 이력

- 2026-12-04: 기존 `font-db-client`와 `font-selection-to-implementation` 스킬을 종료했습니다. 이제 폰트 미리보기 사이트에서 폰트 선택 정보를 복사해 AI에 그대로 전달하면 별도 스킬 설치 없이 사용할 수 있습니다. 이전에 설치한 로컬 복사본은 자동 삭제되지 않으니 필요하면 직접 제거하세요.
