# 미래 뉴스행 따라 하기

Gemini, Google AI Studio, Claude로 **지속가능한 발전 수업 동기유발용 30초 '미래 뉴스' 모션그래픽 영상**을 만드는 교사 연수용 따라 하기 페이지입니다.

- 사전 자료 폴더와 Gemini · AI Studio · Claude 바로 가기
- 40분 진행표와 단계별 노선도(G1~G4, A1~A3, C1~C2)
- 복사 단추가 달린 프롬프트, 화면 캡처 안내
- 휴대폰 · 태블릿 · 노트북 · 큰 모니터에 맞춘 화면

만든 사람: 명진초등학교 교사 손우재

페이지 주소: https://ssoonson.github.io/miraenews/

## 파일 구성

```
index.html      페이지 본문 (이 파일 하나로 동작)
img/            화면 캡처 이미지 8장
favicon.svg     브라우저 탭 아이콘
og-image.png    카카오톡 · 메신저 링크 미리보기 이미지
.nojekyll       GitHub Pages가 파일을 그대로 올리도록 하는 빈 파일
```

## GitHub Pages로 올리기

1. GitHub에서 **New repository**를 만들고 **Public**으로 설정합니다.
2. 저장소 화면에서 **Add file → Upload files**를 눌러 이 폴더 안의 파일과 `img` 폴더를 모두 끌어다 놓고 **Commit changes**를 누릅니다.
   - `.nojekyll`은 숨김 파일이라 탐색기에 안 보일 수 있습니다. 빠져도 페이지는 동작합니다.
3. **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 고르고 **Save**를 누릅니다.
4. 1~2분 뒤 `https://<아이디>.github.io/<저장소 이름>/` 주소로 페이지가 열립니다.

## 올린 뒤 확인할 것

- **사전 자료 폴더 공유 설정**: Google Drive 폴더의 공유를 **링크가 있는 모든 사용자 · 뷰어**로 해 두어야 선생님들이 열 수 있습니다.
- **링크 미리보기**: 카카오톡 등에서 미리보기 이미지가 보이게 하려면 `index.html`의
  `<meta property="og:image" content="og-image.png">`를 전체 주소로 바꿔 주세요.
  예: `content="https://<아이디>.github.io/<저장소 이름>/og-image.png"`

## 내용 고치기

- 사전 자료 링크: `index.html`에서 `drive.google.com`을 검색해 주소를 바꿉니다.
- 기본 예시(학년, 주제, 영상 내용): `index.html` 아래쪽 스크립트의 `DEF` 값과 위쪽 입력 칸의 `value`를 함께 바꿉니다.
- 화면 캡처: `img` 폴더의 같은 이름 파일을 새 이미지로 바꾸면 됩니다.

선생님이 페이지에서 체크하거나 입력한 내용(준비 체크, 내 수업에 맞추기, 도착 표시)은 각자의 브라우저에만 저장되고 서버로 전송되지 않습니다.
