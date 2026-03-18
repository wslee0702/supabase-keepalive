# Supabase Keepalive

Supabase free tier 프로젝트를 자동으로 활성 상태로 유지합니다.
GitHub Actions가 **5일마다** 각 프로젝트에 ping을 보내 7일 비활성 pause를 방지합니다.

## 설정 방법

### 1. GitHub Secrets 등록

레포 → **Settings → Secrets and variables → Actions → New repository secret**

| Secret 이름 | 값 |
|---|---|
| `SUPABASE_SUDOKU_URL` | `https://vldzkmghvhxtjghqqrkh.supabase.co` |
| `SUPABASE_SUDOKU_KEY` | Supabase 프로젝트의 `anon` public key |

### 2. 새 프로젝트 추가

`keepalive.yml`에서 주석 처리된 블록을 복사한 뒤:
- Secret 2개 추가: `SUPABASE_<이름>_URL`, `SUPABASE_<이름>_KEY`
- `<테이블명>` 부분을 해당 프로젝트의 실제 테이블명으로 교체

### 3. 수동 실행 / 결과 확인

레포 → **Actions → Supabase Keepalive → Run workflow**

실패 시 GitHub에서 이메일 알림이 자동 발송됩니다.

## 스케줄

`0 9 */5 * *` = 매 5일 오전 9시 UTC (한국 오후 6시)
