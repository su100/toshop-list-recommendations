# toshop-list-recommendations

[토마토 장바구니](https://github.com/su100/toshop-list) 앱의 상세 화면 상품 추천 데이터.

## 서빙 URL

```
https://cdn.jsdelivr.net/gh/su100/toshop-list-recommendations@main/recommendations.json
```

jsDelivr CDN 이 전 세계 edge 에서 캐시. GitHub Pages 불필요.

## 홈 계절 추천 관리

홈의 `추천 항목`에서 사용자 이력과 무관하게 노출할 항목은 `home-recommendations.json`으로 관리한다. 상품 제휴 추천 데이터(`recommendations.json`)와는 별개다.

- 파일: [`home-recommendations.json`](./home-recommendations.json)
- 반영: GitHub에서 파일 편집 → commit → 앱이 최대 5분 안에 새 설정을 조회
- 즉시 반영: 아래 URL을 브라우저에서 열어 CDN 캐시를 purge
  ```
  https://purge.jsdelivr.net/gh/su100/toshop-list-recommendations@main/home-recommendations.json
  ```

```jsonc
{
  "version": 1,
  "updatedAt": "YYYY-MM-DD",
  "seasonalItems": [
    {
      "id": "christmas-prep-2026", // 영문·숫자·하이픈을 권장하며 항목별로 고유해야 함
      "name": "크리스마스 준비",      // 앱 버튼에 표시할 이름
      "startsOn": "2026-12-01",       // 포함, 기기 로컬 날짜 기준
      "endsOn": "2026-12-25"          // 포함
    }
  ]
}
```

- 기간은 `YYYY-MM-DD`로 입력하며, 시작일이 종료일보다 늦으면 앱에서 해당 항목을 무시한다.
- 여러 항목을 동시에 노출할 수 있다. 종료된 항목은 삭제하지 않아도 자동으로 숨겨지며, 다음 시즌에는 새 날짜로 수정하거나 새 항목을 추가한다.
- 잘못된 형식·네트워크 오류가 나면 계절 추천만 숨긴다. 개인 추천과 목록 데이터에는 영향이 없다.

## 수정 흐름

1. `recommendations.json` 편집
2. commit + push
3. 즉시 반영 필요하면 purge 요청:
   ```
   https://purge.jsdelivr.net/gh/su100/toshop-list-recommendations@main/recommendations.json
   ```
   브라우저로 열면 purge 완료 메시지. 안 하면 최대 12시간 캐시 유지.

## 스키마

```jsonc
{
  "version": 1,                                      // 스키마 버전. 깨짐 방지용
  "updatedAt": "YYYY-MM-DD",                         // 참조용
  "notice": "쿠팡 파트너스 활동의 일환으로...",       // 상세 화면 상단에 노출될 고지 문구
  "items": {
    "<항목명 완전일치 키>": [
      {
        "title": "상품 이름",                        // 쿠팡 링크 태그의 img alt 그대로
        "image": "https://img5c.coupangcdn.com/...", // 쿠팡 링크 태그의 img src
        "link": "https://link.coupang.com/a/XXX",    // 쿠팡 링크 태그의 a href
        "imageWidth": 120,                           // 선택 — 비율 유지용. 쿠팡이 알려주는 값 그대로
        "imageHeight": 240                           // 선택
      }
    ]
  }
}
```

### 상품 데이터 추출 흐름

쿠팡 파트너스에서 상품 선택 → 링크 태그 코드 예시:

```html
<a href="https://link.coupang.com/a/hBmkURHmoe"
   target="_blank"
   referrerpolicy="unsafe-url">
  <img src="https://img5c.coupangcdn.com/image/affiliate/banner/XXX@2x.jpg"
       alt="세타필 모이스춰라이징 로션, 591ml, 1개"
       width="120" height="240">
</a>
```

여기서 네 값만 추출해 JSON 에 입력:

| HTML 속성 | JSON 필드 |
|---|---|
| `a href` | `link` |
| `img src` | `image` |
| `img alt` | `title` |
| `img width`/`height` | `imageWidth`/`imageHeight` (선택) |

가격은 변동 심해서 **의도적으로 저장 안 함**. 앱에서도 가격 미노출. 사용자가 쿠팡 사이트에서 최신 가격 확인하도록.

### 자동 추가 — 브라우저 UI (권장)

로컬 서버 띄우고 브라우저에서 품목명 + HTML 입력:

```bash
node scripts/serve.mjs
# → http://localhost:3131 접속
```

- 상단 폼에 **품목명** + **쿠팡 HTML** 붙여넣기 → "추가 / 교체" 클릭
- 하단에 현재 등록된 품목·개수 리스트 자동 표시
- 성공/에러 메시지 즉시 노출
- `updatedAt` 자동 갱신, 같은 `link` 는 교체 (중복 방지)
- 다크/라이트 모드 대응

### 자동 추가 — CLI

터미널 선호하면 CLI 도 가능:

```bash
# 품목명 인자 + HTML stdin
node scripts/add-product.mjs "샴푸" <<'EOF'
<a href="..." ...><img src="..." alt="..." width="120" height="240"></a>
EOF

# 클립보드 바로:
pbpaste | node scripts/add-product.mjs "샴푸"
```

### 반영 순서 (UI/CLI 공통)

양쪽 다 JSON 만 수정하고 git 작업은 안 함. 리뷰 후 수동으로:

```bash
git add . && git commit -m "🛒 상품 추가" && git push
```

즉시 CDN 반영 필요하면 브라우저로 purge URL 열기:
```
https://purge.jsdelivr.net/gh/su100/toshop-list-recommendations@main/recommendations.json
```

### 매핑 규칙 (앱 측)

- 사용자가 입력한 항목명 ↔ `items` 의 키 **완전 일치** 비교
- 매칭 안 되면 추천 섹션 자체 숨김 (고지 밴드도 숨김)
- 공백·대소문자 처리는 앱에서 trim + lowercase 정규화

### 운영 규칙

- `notice` 문구는 **공정위 표시광고법·쿠팡 파트너스 정책** 상 필수. 삭제 금지
- 상품당 2~5개 노출 권장 (너무 많으면 선택 피로, 2열 그리드 UI 라 짝수 권장)
- 품절·링크 만료 발견 시 즉시 교체 or 제거
- 자주 사용되는 품목 위주로 유지 (매핑 안 되면 자연스럽게 "추천 없음")

### 앱 측 UI (참고)

```
상세 화면 (스크롤)
┌──────────────────────────┐
│ 품목명 · 메모 · 체크 등     │
├──────────────────────────┤
│ ⓘ 쿠팡 파트너스 활동의 ... │ ← notice 밴드
├──────────────────────────┤
│ ┌─────┐ ┌─────┐          │
│ │ img │ │ img │  (광고)   │ ← 2열 그리드 카드
│ │title│ │title│          │
│ └─────┘ └─────┘          │
└──────────────────────────┘
```

카드 탭 시 `Linking.openURL(link)` 로 쿠팡 앱 (설치되어 있으면) 또는 브라우저가 열림.

## 로드맵

- v1: 수동 매핑 (지금 단계)
- v2: 백엔드 전환 — 맥미니 + 쿠팡 파트너스 API 자동 검색. CDN URL 교체만으로 앱 코드 변경 없이 전환 가능.
