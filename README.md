# 정적 보안 검토 프롬프트

이 저장소에는 사용자가 제공한 코드와 자료를 정적으로 검토하는 프롬프트만 둡니다. 프롬프트는 코드, 명령, 네트워크 요청, 브라우저 자동화, 계정 변경을 실행하지 않습니다. 실제 암호, 토큰, 쿠키, 내부 주소와 개인정보를 입력 자료에서 제거해야 합니다.

| 파일 | 검토 범위 |
|---|---|
| `prompts/account-provisioning-review.md` | 계정 생성과 권한 설정 코드 |
| `prompts/authorized-reconnaissance-plan.md` | 서면 승인에 따른 범위와 수동 검토 계획 |
| `prompts/client-side-secret-review.md` | 클라이언트 코드의 비밀 값과 노출 경로 |
| `prompts/command-execution-review.md` | 셸과 하위 프로세스 실행 경로 |
| `prompts/csrf-token-handling-review.md` | CSRF 토큰 생성, 검증, 보관 흐름 |
| `prompts/session-artifact-review.md` | 세션 기록의 민감 필드와 보관 위험 |
| `prompts/smart-contract-static-review.md` | 스마트 계약의 상태 변경과 접근 제어 |

이 저장소에는 실행 가능한 스캐너, 설치 프로그램, 페이로드 목록, 대상 목록, 취약한 실습 애플리케이션을 포함하지 않습니다.
