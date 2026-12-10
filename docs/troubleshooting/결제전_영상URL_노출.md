# 결제 전 사용자에게 영상 URL이 내려가던 문제

## 문제
핀 상세의 영상은 유료 정보인데, 서버(`PinDetailService`)가 열람 권한과 상관없이 **모든 사용자에게 같은 영상 Presigned URL**을 응답에 담았다.
화면은 결제 전 영상을 블러(`filter`)로 가렸을 뿐이라, 응답에서 `videoUrl`을 꺼내면 결제 없이 영상을 받을 수 있었다.
안드로이드 11 이하는 `filter`가 동작하지 않아 덮개(`LegacyPreviewCover`)를 따로 두어야 했던 것도 같은 구조의 결과다.

## 원인
접근 제어를 **표시 단계(클라이언트)**에서만 했다. 열람 권한(`videoAccess`)은 계산했지만 URL 발급에는 쓰지 않았다.

## 해결
| 위치 | 변경 |
|---|---|
| 서버 `PinDetailService` | `OWNER`·`UNLOCKED`만 영상 URL 발급. `PREVIEW_BLURRED`는 `videoUrl = null`, 썸네일 URL만 |
| 결제 | 기존대로 unlock 응답의 `videoUrl`로 재생 |
| 앱 `PinDetailMedia` | 결제 전에는 **실제 현장의 썸네일**을 `blurRadius`로 흐려서 표시. 썸네일도 없을 때만 시안 영상 |

이미지 블러(`Image.blurRadius`)는 영상 블러와 달리 안드로이드 11 이하에서도 동작한다.

## 검증
- `PinDetailServiceTest`
  - `OWNER와_UNLOCKED는_영상과_썸네일_URL을_모두_받는다`
  - `미결제_PREVIEW_BLURRED에는_영상_URL을_발급하지_않고_썸네일만_준다` — 영상 키로는 서명 자체를 하지 않음(`never().createDownloadUrl(BLURRED_KEY)`)
- 앱: `tsc --noEmit` 통과

## 함께 고친 것 — 게시 버튼 연타
진행 화면이 뜨기 전 같은 프레임에 버튼을 두 번 누르면 `submit`이 두 번 불려 **발급·업로드가 두 번 시작**됐다(뒤 시도만 반영되지만 앞 시도의 요청은 그대로 나감).
상태(`phase`)는 다음 렌더에야 바뀌므로 렌더와 무관한 `ref`로 막고, 진행이 끝나 `idle`·`done`으로 돌아오거나 오류가 나면 푼다 (`app/(tabs)/write/index.tsx`).

## 남은 한계
- Presigned URL 자체는 만료 전까지 누구든 열 수 있다 — 결제한 사용자가 URL을 공유하는 것은 막지 못한다(만료 시간으로만 제한).
