> 작성일: 2026-12-05 | 수정일: 2026-12-05 | 상태: Proposed

관련: [ADR‐013: 이미지 변환은 Cloudflare가 원본에서 한다](https://github.com/Moadong/moadong/wiki/ADR%E2%80%90013:-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B3%80%ED%99%98%EC%9D%80-Cloudflare%EA%B0%80-%EC%9B%90%EB%B3%B8%EC%97%90%EC%84%9C-%ED%95%9C%EB%8B%A4) · [ADR‐011: 이미지 변환은 자체 서버가 아니라 Cloudflare가 한다](https://github.com/Moadong/moadong/wiki/ADR%E2%80%90011:-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B3%80%ED%99%98%EC%9D%80-%EC%9E%90%EC%B2%B4-%EC%84%9C%EB%B2%84%EA%B0%80-%EC%95%84%EB%8B%88%EB%9D%BC-Cloudflare%EA%B0%80-%ED%95%9C%EB%8B%A4) · #2489 · #2491 · #2496

> 요약
> - 문제: `cdnImage()`는 용도마다 크기 하나만 요청합니다. 모달 본 이미지는 데스크톱 기준(`width=1840,height=1840`)이라 폰도 같은 파일을 받습니다. 가로 사진은 폰에 맞는 크기로 받으면 용량이 약 40% 줄어드는데 지금은 그만큼 더 받고, 9:16에 가까운 세로 사진은 반대로 폭이 약 1033px로 잘려 폰에 필요한 1074~1224px보다 작습니다.
> - 결정: 모달 본 이미지만 `<picture>`로 감싸고, 폰(`max-width: 500px`)에는 높이 제한 없이 `width=1180`을, 그 밖에는 지금의 1840 박스를 줍니다. `srcset`에 폭 표기(`1180w`)는 쓰지 않습니다. `fallbackToOriginal()`은 같은 `<picture>`의 `<source>`도 원본으로 바꿉니다. 다른 용도(그리드·커버·로고·썸네일)는 지금처럼 용도별 한 장입니다.
> - 근거: 기기별 크기 차이가 큰 곳은 모달뿐입니다. `srcset` 폭 표기 방식은 원본이 작을 때 이미지가 작게 그려져 CSS를 바꿔야 하고, 그러면 둥근 모서리가 사라집니다. `<picture>` + `media`는 지금 CSS를 그대로 둡니다. 적용 여부는 모달 열기 이벤트(#2491)와 DPR(#2496) 데이터를 본 뒤 정합니다.

## 왜 이 결정이 필요했나요?

### `cdnImage()`는 용도별로 나누지만 기기별로는 나누지 않습니다

`CDN_IMAGE_SIZES`는 용도마다 "그 칸이 가장 크게 그려지는 화면 × DPR"로 크기 하나를 정합니다. 그리드·로고·썸네일은 기기마다 칸 크기가 비슷해서 이걸로 충분합니다(그리드는 폰 495px, 태블릿 464px, 데스크톱 372px가 필요하고 480px 한 장이 이에 거의 맞습니다). 프론트에는 `srcset`·`<picture>`·`sizes=`가 한 곳도 없습니다.

모달은 다릅니다. 데스크톱은 최대 1200px 모달(좌우 여백 60px를 빼면 최대 1080px 칸)에 그려지고, 폰은 화면 폭에서 좌우 여백 16px를 뺀 칸에 그려집니다. #2489에서 모달을 2400에서 1840으로 줄일 때도 데스크톱 화면 분포로 정했고, 폰은 "1,200화소 안팎이라 영향이 없어요"로 봤습니다. 부족하지 않다는 뜻이었고, 더 받는 양은 따지지 않았습니다. #2489 기준으로 방문자의 80% 이상이 모바일입니다.

### 폰에서 실제로 그려지는 크기

프로덕션 모달을 아이폰 환경(DPR 3)으로 열어 이미지 요소 크기를 쟀습니다. 9:16 세로 사진까지 전부 높이가 아니라 폭에 걸렸습니다.

| 기기 | 이미지 표시 폭 | 필요한 기기 화소 폭 |
|---|---|---|
| 390px 폰 | 358px | 1074px |
| 440px Pro Max | 408px | 1224px |

### 가로 사진은 더 받고, 긴 세로 사진은 덜 받습니다

활동사진 216장 중 헤더로 크기를 읽은 195장은 가로 148장(76%), 세로 33장, 정사각형 14장입니다.

| 사진 | 지금 1840 박스로 폰이 받는 것 | 폰에 필요한 것 |
|---|---|---|
| 가로 7장(무작위) | 합계 1,346KB, 중앙값 232KB | 1200 폭이면 합계 805KB(−40%), 중앙값 122KB |
| 9:16에 가까운 세로(실측 2912×5184) | 폭 1033px(박스의 높이 1840에 걸림) | 폭 1074~1224px |
| 3:4·2:3 세로 | 폭 1226~1380px | 폭 1074~1224px |

박스(`width=N,height=N`)는 긴 변을 N으로 묶어서, 세로로 긴 사진일수록 폭이 좁아집니다. 폰은 폭에 맞춰 그리므로 폰용 크기는 높이 없이 폭만 지정해야 합니다.

<br />

## 어떤 결정을 내렸나요?

**모달 본 이미지만 `<picture>`로 화면 폭에 따라 두 벌로 나눕니다.**

```html
<picture>
  <source media="(max-width: 500px)"
          srcset="https://cdn.moadong.com/cdn-cgi/image/format=auto,width=1180,fit=scale-down,onerror=redirect/{key}">
  <img src="https://cdn.moadong.com/cdn-cgi/image/format=auto,width=1840,height=1840,fit=scale-down,onerror=redirect/{key}">
</picture>
```

- 기준 폭 500px는 모달이 전체 화면으로 바뀌는 `BREAKPOINT.mobile`과 같습니다.
- 폰용은 `width=1180`만 지정합니다. 390px 폰(1074px)은 넉넉하고, Pro Max(1224px)에는 96%입니다. 1200으로 하면 9:16에 가까운 사진(실측 2912×5184)이 1200×2136으로 AVIF 면적 한도(2,560,000px)를 넘어 WebP로 나갑니다(실측 608KB). 1180이면 1180×2101로 한도 안입니다.
- `<source>`의 `srcset`에는 URL 하나만 쓰고 폭 표기(`1180w`)나 밀도 표기(`3x`)를 붙이지 않습니다. 이유는 아래 대안에 있습니다.
- `<img>`는 지금 URL 그대로입니다. 501px 이상(태블릿·데스크톱)과 `<picture>`를 모르는 환경이 받습니다.
- `fallbackToOriginal()`은 `<img>`의 `src`와 함께 같은 `<picture>` 안 `<source>`의 `srcset`도 원본 URL로 바꿉니다.
- 그리드·커버·로고·썸네일은 바꾸지 않습니다.

**다른 대안들:**

- ❌ `srcset` 폭 표기 + `sizes`(`…1180w, …1840w`): 브라우저가 칸 폭 × DPR로 직접 고르는 표준 방식입니다. 그런데 `fit=scale-down`이라 원본이 단계보다 작으면 실제 파일 폭이 적어 둔 폭보다 작고, 브라우저는 적어 둔 폭으로 이미지의 기본 크기를 계산합니다. 지금 CSS(`width: auto; max-width: 100%`)에서는 960px 원본이 칸 358px가 아니라 291px로 그려졌습니다. 피하려면 이미지를 `width/height: 100%` + `object-fit: contain`으로 바꿔야 하는데, 그러면 `border-radius: 8px`가 사진이 아니라 칸 모서리에 걸려 사진 모서리가 각집니다. 원본 크기를 API로 받아 작은 단계를 빼는 방법도 있지만 백엔드 응답을 바꿔야 합니다. 활동사진에는 1180px보다 작은 원본(960·902·568px 등)이 섞여 있습니다.
- ❌ Cloudflare `width=auto`: URL 하나로 Cloudflare가 Client Hints(`sec-ch-viewport-width`, `sec-ch-dpr`)를 보고 320·768·960·1200 중 하나를 고릅니다. Client Hints는 표준이 아니라 MDN에서 Experimental로 표시되는 기능이고, Chrome 계열만 보내며 Safari·iOS Safari·Firefox는 구현하지 않았습니다. 그래서 아이폰은 User-Agent 폴백으로 768px를 받습니다. 폰 모달에는 부족하고, 상한 1200은 데스크톱 모달에도 부족합니다. 기준이 칸이 아니라 화면 크기라 작은 칸에도 맞지 않습니다. 힌트를 받으려면 `Delegate-CH` 같은 사이트 옵트인도 필요합니다. `dpr` 옵션은 최대 2입니다.
- ❌ 모든 용도에 `srcset`: 그리드·로고·썸네일은 기기별 필요 크기가 비슷해 얻는 바이트가 거의 없고, 칸마다 `sizes`를 써서 레이아웃이 바뀔 때마다 같이 고쳐야 합니다.
- ❌ 폴백은 `onerror=redirect`만 믿기: 변환 오류와 월 한도 초과는 Cloudflare가 원본으로 307을 보내 해결되지만, 존에서 변환이 꺼지면 이 옵션도 동작하지 않습니다. 지금은 `<img>` 하나라 `fallbackToOriginal()`이 막지만, `<picture>`에서는 조건에 맞는 `<source>`가 `<img src>`보다 우선이라 `src`만 바꾸면 깨진 URL을 다시 받습니다(실측). 폴백을 안 고치면 지금 막혀 있는 경우가 다시 열립니다.
- ⏸ 그대로 두기: 고장은 아닙니다. 폰이 더 받고 긴 세로 사진이 조금 덜 선명할 뿐입니다. 폰에서 모달을 얼마나 여는지 모르는 지금은 이 선택지와 비교할 근거가 부족해서, 상태를 Proposed로 둡니다.

<br />

## 어떤 효과가 있나요?

**장점:**

- 폰에서 가로 사진(76%) 한 장의 모달 용량이 약 40% 줄어듭니다(1200 폭 실측, 1180은 조금 더 작습니다).
- 9:16 세로 사진이 폰에서 필요한 폭만큼 선명해집니다.
- 모달 CSS와 둥근 모서리는 그대로입니다.
- 바뀌는 곳은 `PhotoModal`의 본 이미지 한 곳과 `fallbackToOriginal()`입니다.

**단점/트레이드오프:**

- 폰용 변형이 하나 늘어 월 변환 한도를 더 씁니다. 활동사진 216장이 전부 폰에서 한 번씩 열려도 늘어나는 양은 월 216건(한도 5,000의 약 4%)입니다. ADR‐013이 추정한 기존 사용량(활동사진 약 300장 기준 월 1,000건 안팎)에 더해도 한도의 4분의 1 정도입니다.
- 세로 사진은 용량이 거의 그대로입니다. 8장 합계 2,387KB → 2,416KB(+1%)이고, 9:16은 16~39% 커지는 대신 해상도가 맞춰집니다.
- 브라우저가 DPR까지 따지지 않습니다. DPR 2인 폰도 1180을 받고, 이미 캐시에 있는 큰 파일을 재사용하지도 않습니다.
- 501~700px(태블릿)은 지금처럼 1840 박스를 받습니다.
- 폴백 함수가 "부모가 `<picture>`일 수 있다"는 DOM 구조를 알게 됩니다.
- 폰과 데스크톱 URL이 달라서, 같은 사진을 두 환경에서 처음 열 때 각각 첫 변환(1~2초)을 거칩니다.

**다시 볼 조건:**

- `Club Photo Opened`(#2491)가 폰에서 거의 없으면 적용하지 않습니다. 이 결정의 효과는 폰에서 모달을 여는 횟수에 비례합니다.
- `device_pixel_ratio`(#2496)에서 모달을 여는 폰의 DPR이 대부분 2 이하면 폰 폭을 낮춥니다(칸 358px × 2 = 716px, Pro Max 408px × 2 = 816px).
- 원본 크기를 API로 받게 되면 `srcset` 폭 표기 방식을 다시 봅니다. 그때는 단계를 원본보다 크게 적지 않을 수 있습니다.
- 모달 디자인에서 둥근 모서리가 빠지면 `srcset` 폭 표기 방식의 걸림돌이 사라집니다.
- Safari가 `Sec-CH-DPR`·`Sec-CH-Viewport-Width`를 지원하면 Cloudflare `width=auto`를 다시 비교합니다. 지금 이 대안을 기각한 핵심 근거가 아이폰이 힌트를 보내지 않는다는 점입니다.

<br />

## 적용 순서

1. `Club Photo Opened`와 `device_pixel_ratio`를 2~3주 모읍니다(둘 다 2026-12-03~04 배포).
2. 폰의 모달 열기 비중과 DPR 분포로 적용 여부와 폰 폭(1180)을 확정합니다.
3. `cdnImage()`가 폰용 폭 지정 변형을 만들 수 있게 하고, `PhotoModal` 본 이미지를 `<picture>`로 바꿉니다. `fallbackToOriginal()` 수정과 테스트(`<img src>`만 바꾸면 실패하고 `<source>`까지 바꾸면 통과)를 같은 PR에 넣습니다.
4. 1180px보다 작은 원본 사진으로 폰·데스크톱 화면을 직접 확인합니다.

<br />

## 측정 조건과 한계

- 측정일은 2026-12-04입니다. 사진은 공개 API 기준 동아리 69곳의 활동사진 216장이고, 숨김 동아리는 빠졌을 수 있습니다. 크기는 파일 앞 64바이트를 받아 헤더에서 읽었고, JPEG 16장·빈 응답 4장·HTML 응답 1장(깨진 URL로 보입니다)은 읽지 못했습니다.
- 용량은 프로덕션 Cloudflare 변환을 Chrome과 같은 `Accept` 헤더로 받아 쟀습니다. 가로 7장은 무작위, 세로 8장은 원본 폭 1200px 이상인 사진입니다. 측정으로 새 변환을 약 30건 썼습니다.
- 폰 표시 크기는 헤드리스 Chromium에 아이폰 화면(390×844, 440×956, DPR 3)과 User-Agent를 준 에뮬레이션입니다. 실제 기기·앱 웹뷰에서는 재지 않았습니다.
- `srcset` 폭 표기 문제, `<picture>` 동작, 폴백 동작은 Chromium에서 로컬 이미지로 재현했습니다. Safari에서는 재현하지 않았지만, 셋 다 HTML 명세에 정해진 동작입니다.
- DPR 분포는 아직 모릅니다. 위 필요 폭은 DPR 3을 가정한 값입니다.
- `width=auto`가 힌트의 DPR까지 곱해 단계를 고르는지는 Cloudflare 문서에서 찾지 못했습니다. 아이폰이 힌트를 보내지 않는다는 점만으로 결론은 같습니다.

<br />

## 참고 자료

- [MDN: Responsive images (`srcset`, `sizes`, `<picture>`)](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
- [Cloudflare Images: Make responsive images (`width=auto`)](https://developers.cloudflare.com/images/optimization/make-responsive-images/)
- [Cloudflare Images: Features (`dpr`)](https://developers.cloudflare.com/images/optimization/features/)
- MDN 헤더 레퍼런스(아래쪽에 브라우저 호환성 표): [`Sec-CH-DPR`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-CH-DPR) · [`Sec-CH-Viewport-Width`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-CH-Viewport-Width) · [`Accept-CH`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept-CH)
- [MDN: HTTP Client hints 가이드](https://developer.mozilla.org/ko/docs/Web/HTTP/Guides/Client_hints)
