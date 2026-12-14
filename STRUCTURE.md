# STRUCTURE — laenne-sample (라엔느뷰티 LAENNE BEAUTY)

배포: https://laenne-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산) · 레포 Daorl8/laenne-sample(비공개 · 2026-12-14 결정)

## 파일 (이름 버전 없음 · 다시 만들면 같은 이름 덮어쓰기 · 2026-12-14 규칙)
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인) · 「Editorial Minimal」 v0.2 완전 에디토리얼 | ✅ |
| la-hero.webp | 히어로 모델 클로즈업 600×750(img 461184842 · 눈 · 볼 위주) | ✅ |
| la-flower.webp | 화면 폭 사진 띠 1440×1080(619963349 꽃) | ✅ |
| la-room.webp | About 세로 사진 415×820(619641292 · 사람 빼고 관리실) | ✅ |
| la-tex1.webp · la-tex2.webp · la-tex3.webp | 스톡 질감 사진 1400×1488 · 1400×2100 · 1400×1090(Unsplash · 서문 · Care · Price · 교체 전제) · v0.3 | ✅ |
| la-case1~4.webp | 전후 사례 900×900(620998063 · 621686891 · 670155071 · 627305811 카드 그대로 · 화면에선 채도 낮춤) | ✅ |
| la-italiana.woff2 | Italiana ASCII 서브셋 · 영문 제목 · 워드마크 | ✅ |
| la-cormorant-i.woff2 | Cormorant Garamond Italic 400 ASCII 서브셋 · 이탤릭 단어 · 캡션 | ✅ |
| la-pretendard.woff2 | Pretendard 300–600 서브셋(화면 글자 + ASCII 전부) | ✅ |
| og-la.jpg | 공유 이미지 1200×630(클로즈업 + 스톤 판 + 경계에 걸친 LAENNE beauty) | ✅ |
| favicon-la.png | 파비콘 180×180(Italiana L) | ✅ |
| wrangler.toml | name = laenne-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조 (잡지 흐름)
마스트헤드 헤더(sticky · 왼쪽 영문 메뉴 · 가운데 워드마크 · 오른쪽 RESERVATION + 네이버 예약 / 모바일 워드마크 + 버튼 + 한글 섹션 링크 줄) → 히어로(PC 11:9 클로즈업 | 스톤 판 · 위 소개 · 버튼 · 아래 경계에 걸친 「LAENNE beauty」 / 모바일 사진 아래 끝에 제목 걸침) → 서문 펼침면(왼쪽 질감 사진 tex1 · 오른쪽 한 문장) → #care(왼쪽 손 사진 tex2 sticky · 오른쪽 소개 + 목차 10) → 꽃 사진 띠(86vh + 「for your skin.」 겹침 + 캡션) → #results(스톤 · 제목 칸 + 채도 낮춘 4장 한 줄 · 모바일 옆 넘김) → #price(화면 폭 세럼 사진 tex3 + 위로 걸친 메뉴판) → #about(관리실 사진 6:5 + 큰 이탤릭 인용 + 소개) → #reservation(3칸 정보 · 버튼 · 화면 폭 흑백 지도) → 푸터(먹색 · 거대 워드마크) → 모바일 하단 바(네이버 예약 토프 · 카톡 예약 · 전화)

## 토큰
ivory #F5F2EC · paper #FBF9F5 · stone #D8DAD4 · ink #2B2926 · body #47433D · soft #665F56 · taupe #7A6A58 · gold #B39C78(선만) · 모서리 2px
