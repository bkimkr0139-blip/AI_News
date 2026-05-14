# AI 기술 뉴스 다이제스트 (n8n 워크플로우)

매일 오전 8시(KST) AI 관련 RSS 8개 소스를 수집해 GPT로 한국어 요약을 생성한 뒤 이메일로 발송하는 n8n 워크플로우입니다.

## 구조

```
Daily 8AM (Schedule Trigger, cron: 0 0 8 * * *)
  └─ Settings (daysBack=3, maxItems=20 조정)
       └─ RSS 8개 (TechCrunch / MIT Tech Review / VentureBeat / AI News /
                   Ars Technica / Wired / Google AI Blog / ZDNet)
            └─ Merge RSS (8 inputs)
                 └─ Merge & Filter (Code: 중복 제거, 기간 필터, 정렬)
                      └─ Summarize (GPT) (gpt-5.4-mini, 한국어 HTML 요약)
                           └─ Send Email (SMTP)
```

## 가져오기 (Import)

1. n8n UI → Workflows → 우상단 점 세 개(⋮) → **Import from File** → `workflow.json` 선택
2. 노드 두 개에 자격 증명을 새로 연결해야 합니다 (아래 참조)
3. `Send Email` 노드의 `From`/`To` 주소를 본인 환경에 맞게 변경
4. 저장 후 **Test workflow** 로 수동 실행 → 정상 동작 확인되면 **Activate** 토글 ON

## 자격 증명 설정

가져온 워크플로우는 자격 증명 ID가 비어있으므로 두 개를 새로 만들어 노드에 연결해야 합니다.

### 1. OpenAI API (Summarize (GPT) 노드)

- n8n → Credentials → **Create Credential** → `OpenAI API` 검색·선택
- **API Key**: https://platform.openai.com/api-keys 에서 발급한 키 (`sk-...` 또는 `sk-proj-...`)
- **Organization ID**: 비워둠 (개인 계정의 경우 비우는 것이 정상. 잘못 넣으면 401 에러)
- 결제 수단이 https://platform.openai.com/settings/organization/billing/overview 에 등록되어 있어야 함 (없으면 401)
- Save 후 워크플로우의 `Summarize (GPT)` 노드 → Credential 드롭다운에서 새로 만든 항목 선택

### 2. Gmail SMTP (Send Email 노드)

Gmail 발송에 SMTP + 앱 비밀번호 방식을 사용합니다.

**앱 비밀번호 발급**:
1. Google 계정 → 보안 → **2단계 인증** 활성화
2. "앱 비밀번호" 메뉴 → 앱 선택 "메일", 기기 "기타(직접 입력)" → 16자리 발급
3. 표시되는 `xxxx xxxx xxxx xxxx` 에서 **공백 제거**하여 16자리만 사용

**n8n 자격 증명 등록**:
- Credentials → Create Credential → `SMTP` 검색·선택
- 입력값:

| 필드 | 값 |
|---|---|
| User | 본인 Gmail 주소 (예: `name@gmail.com`) |
| Password | 앱 비밀번호 16자리 (공백 제거) |
| Host | `smtp.gmail.com` |
| Port | `465` |
| SSL/TLS | ON |

- Save 후 `Send Email` 노드의 Credential 드롭다운에서 선택
- `fromEmail`은 SMTP User 필드의 Gmail 주소와 동일해야 함 (다르면 Gmail이 발신자를 강제 변경하거나 거부)

## 모델 ID 변경

`Summarize (GPT)` 노드는 `gpt-5.4-mini`로 설정되어 있습니다. 본인 OpenAI 계정에서 이 모델을 사용할 수 없는 경우 다른 모델로 변경하세요.

**사용 가능한 모델 확인** (PowerShell):

```powershell
$h = @{ "Authorization" = "Bearer YOUR_KEY" }
(Invoke-RestMethod -Uri "https://api.openai.com/v1/models" -Headers $h).data | Where-Object { $_.id -match "gpt-5|4o|mini" } | Sort-Object id | Select-Object id
```

→ 출력 중 적합한 ID(예: `gpt-4o-mini`, `gpt-5-mini` 등)로 노드 Model 필드 값을 교체

## 동작 파라미터 조정

`Settings` 노드에서 두 값을 조정할 수 있습니다:

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `daysBack` | 3 | 최근 몇 일치 기사를 수집할지 |
| `maxItems` | 20 | 메일에 포함할 최대 기사 수 |

## 실행 시간 변경

`Daily 8AM` 노드의 cron 표현식은 `0 0 8 * * *` (매일 08:00 KST). 시간 변경은 이 식을 수정하거나 노드 UI에서 시각을 직접 설정. 워크플로우 `settings.timezone` 은 `Asia/Seoul` 고정.

## 주의: onError 설정

`Summarize (GPT)` 와 `Send Email` 노드에는 `onError: continueRegularOutput` 이 설정되어 있어 **노드 실패 시에도 워크플로우는 success로 표시**됩니다. 발송된 이메일 본문에 `(요약 생성 실패)` 가 들어오면 OpenAI 호출 실패를 의심하고 실행 기록의 해당 노드 출력을 확인하세요.

운영 안정화 후 두 노드의 `onError` 옵션을 제거하면 실패가 즉시 빨갛게 표시됩니다.

## 자격 증명 보안

이 저장소에는 **API 키나 비밀번호가 포함되어 있지 않습니다**. n8n 자격 증명은 인스턴스 자체에 암호화되어 저장되므로 여기서는 비어있는 참조만 갖습니다. 새 환경에서 import한 후 위 가이드에 따라 자격 증명을 다시 만들어 연결하세요.
