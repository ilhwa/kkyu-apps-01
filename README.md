# 용돈기입장 · 플래너 (안드로이드 웹앱 / PWA)

서버나 DB 없이 돌아가는 정적 사이트 2개입니다. 기록은 각 기기의 브라우저 저장소(localStorage, 플래너 사진은 IndexedDB)에만 저장됩니다.

```
pwa/
  index.html          두 앱으로 가는 첫 화면
  allowance/          용돈기입장 (manifest, sw.js, 아이콘, 폰트)
  planner/            플래너 (+ vendor/html2canvas.min.js, 사진 저장용)
```

## 올리기 (둘 중 하나)
- **GitHub Pages**: 새 저장소에 `pwa/` 안의 파일을 그대로 올림 → Settings → Pages → Branch `main` / `/(root)` → `https://<아이디>.github.io/<저장소>/`
- **Netlify Drop**: https://app.netlify.com/drop 에 `pwa` 폴더를 끌어다 놓기 (로그인해서 올려야 사이트가 계속 유지됨)

HTTPS 주소여야 홈 화면 설치와 오프라인이 동작합니다(두 곳 모두 기본 HTTPS).

## 폰에 설치 (갤럭시 + 크롬)
1. 크롬으로 `…/allowance/` 열기 → ⋮ 메뉴 → **홈 화면에 추가**(또는 **앱 설치**)
2. `…/planner/` 도 똑같이

## 알아둘 점
- 기록은 그 폰 안에만 있어요. 크롬 데이터 삭제·앱 삭제 시 사라지니, 각 앱 아래 **💾 백업** 에서 JSON을 내려받아 두세요. 다른 기기에서는 **백업 불러오기**로 옮깁니다.
- 플래너 사진은 다운로드 폴더(갤러리 > Download)에 저장되고, 앱 안 "저장한 플래너"에도 남습니다. 사진은 백업 JSON에 포함되지 않습니다.
- 코드를 고친 뒤 다시 올리면, 앱을 한 번 열 때 새 버전을 받아옵니다(네트워크 우선 캐시).
