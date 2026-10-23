<!-- project: github.com/ggoowlgns/brain -->
# Image 서버 public 채널 (images.yonilum.com)

> 2026-10-23 결정. HTML 아티팩트 공유용 private/public 이원 채널 구성. private는 Basic Auth 유지, public은 인증 없이 외부 공유 전용.

## 구성

| 채널 | URL | 원격 경로 | 인증 | 보존 기한 |
|---|---|---|---|---|
| private | `https://images.yonilum.com/u/<slug>/` | `/var/www/openclaw-html` | Basic Auth (openclaw) | 기존 정책 |
| public | `https://images.yonilum.com/p/<slug>/` | `/var/www/openclaw-html-public` | 없음 | 무제한 |

- 서버: `deploy@192.168.45.170` (SSH key `~/.ssh/openclaw_html_upload`), nginx `/etc/nginx/nginx.conf`의 `images.yonilum.com` server 블록에 `/u/`, `/p/` location共存
- nginx 변경/root 작업은 deploy 계정 sudo 불가 → 사용자가 직접 실행 (2026-10-23 서버 작업 완료)

## 워크플로우 (2026-10-23 사용자 결정)

1. HTML 문서 요청 → 기본은 **private `/u/`**에 업로드, 로그인 필요한 링크 제공
2. private에서 검증 후 결과가 괜찮으면 사용자가 **"public으로 옮겨줘"라고 명시적 요청**
3. 그때만 동일 slug로 **public `/p/`**에 재적재 후 인증 없는 링크 제공
4. public 적재 전 민감정보/내부 시스템 정보 없는지 최종 확인

## 도구

- 스크립트: `~/.openclaw/workspace/skills/html-preview-upload/scripts/upload_html_preview.sh`
  - private: `upload_html_preview.sh <path> <slug>`
  - public: `upload_html_preview.sh --public <path> <slug>` (원격 루트/베이스 URL 자동 전환)
- 검증: public은 `curl -I`로 200 확인, private은 401이 정상
- 테스트 페이지: `https://images.yonilum.com/p/20261023-2150-public-test-a1b2c3/` (200 OK 확인 완료)
