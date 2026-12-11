# 운동기록 앱 — 다운로드 홈페이지 만들기 가이드 (데스크탑 + 안드로이드(출시예정) + 아이폰(웹앱))

AI에게 오늘 한 운동을 말하거나 러닝 앱·클라이밍·헬스 앱 기록 사진을 올리면, 정해진 형식으로 폰 안의 DB에 기록하고 대시보드를 자동으로 만들어 주는 안드로이드 앱입니다.

앱 이름: **Caldron AI**

---

## 해결하려는 문제

러닝·클라이밍·헬스를 같이 하면 기록이 앱마다 흩어집니다. 한곳에 모으려면 매번 숫자를 표나 메모에 옮겨 적어야 하고, 그러다 보면 기록을 포기하게 됩니다.
Caldron AI는 말 한 줄이나 기록 화면 사진 한 장으로 기록을 같은 형식으로 정리하고, 종목별 추세와 주간 미션까지 자동으로 보여 줍니다.

**써 보기**: https://username2313124.github.io/workout-app/app/ (설치·로그인 없이 바로 사용)

---

## 실행 방법

### 1) 바로 써 보기
위 주소를 브라우저(시크릿 창도 가능)로 열고 채팅창에 `오늘 5km 34분 뛰었어`를 입력합니다. 저장 확인 → 대시보드 탭에서 차트를 확인합니다.

### 2) 내 컴퓨터에서 웹앱 실행
```bash
git clone https://github.com/username2313124/caldron-ai.git
cd caldron-ai
python3 -m http.server 8080 -d www   # 또는 npx serve www
```
`http://localhost:8080` 을 엽니다. 기본 설정은 공개 AI 서버를 쓰므로 비밀값 없이 바로 동작합니다.

### 3) 내 Supabase 서버로 운영 (선택)
1. [Supabase](https://supabase.com) 에서 프로젝트를 만들고 **Authentication → Sign In / Providers** 에서 Anonymous 사용 ON, Email 의 Confirm email OFF.
2. **SQL Editor** 에서 `supabase/schema.sql` 을 실행합니다 (사용량 한도, 호출 기록, 동기화·동의 테이블과 보안 정책).
3. AI 함수 배포와 비밀값 설정 ([Supabase CLI](https://supabase.com/docs/guides/cli) 필요):
   ```bash
   cp .env.example .env          # GEMINI_API_KEY 등 값 채우기 (Google AI Studio 키)
   supabase login
   supabase link --project-ref <내 프로젝트 ID>
   supabase secrets set --env-file .env
   supabase functions deploy ai
   ```
4. `www/js/config.js` 의 `SUPABASE_URL` 과 `SUPABASE_KEY`(Publishable 키)를 내 프로젝트 값으로 바꿉니다. 이 두 값은 앱에 들어가도 되는 공개 값입니다.

### 4) 안드로이드 APK 빌드 (선택)
Node 22, JDK 21, Android SDK 가 필요합니다.
```bash
npm install
npx cap add android
npm run android:apk    # android/app/build/outputs/apk/debug/app-debug.apk
```
GitHub Actions(`.github/workflows/build.yml`)는 `app*.zip` 을 올리면 압축을 풀어 APK 빌드 → Releases 업로드 → GitHub Pages 배포까지 자동으로 합니다. 같은 서명으로 업데이트하려면 저장소 Secrets 에 `DEBUG_KEYSTORE_B64` 를 넣습니다 (없으면 매번 새 키로 서명).

### 비밀값 관리
- Gemini API 키는 Supabase Secrets 에만 둡니다. 저장소·앱 코드에는 없습니다.
- `.env`, 서명 키(`*.keystore`, `*.jks`)는 `.gitignore` 로 제외합니다.

---

## 설치

| 플랫폼 | 방법 | 상태 |
|---|---|---|
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9P68C75Z2QTP) | 출시 |
| 안드로이드 | 홈페이지에서 APK 다운로드 | 베타 · Google Play 출시 예정 |
| 아이폰 | 홈페이지 → Safari에서 **홈 화면에 추가** (웹앱) | 베타 |

---

## 주요 기능

- **말로 기록**: "오늘 야외에서 5km 34분 뛰었어"처럼 편하게 말하면 AI가 날짜·종목·시간·결과로 정리합니다.
- **사진으로 기록**: 러닝·클라이밍·헬스 앱의 기록 화면을 올리면 거리, 페이스, 완등 수 등을 읽어 옵니다.
- **확인 후 저장**: 처음 보는 종목은 새로 추가할지 묻고, 저장 전에 내용을 한 번 더 보여 줍니다.
- **자동 대시보드**: 기간·종목별로 기록이 쌓이면 추세 차트가 자동으로 만들어집니다.
- **백업**: 기록을 CSV로 내보내고 불러올 수 있습니다 (엑셀·파워BI 호환).

---

## 이용 안내

- 기본 AI 기능은 무료이며, 하루 이용 횟수에 제한이 있습니다.
- 무료 AI 기능은 Google Gemini 무료 등급으로 제공됩니다. 입력한 내용은 AI 학습 및 서비스 개선에 활용될 수 있으니, 얼굴·실명·연락처 등 개인을 식별할 수 있는 정보는 입력하지 마세요.
- 기록은 기본적으로 사용 중인 기기에만 저장됩니다. 앱을 삭제하거나 기기를 바꾸기 전에 CSV로 백업해 주세요.
- 자세한 내용은 앱 안의 개인정보 처리방침을 참고해 주세요.

---

## 앞으로

- Google Play 정식 출시
- 로그인으로 여러 기기(PC·휴대폰)에서 기록 이어 쓰기 (서버 저장 동의 후)
- 주간 미션·뱃지 기기 간 동기화

---

## 라이선스

[MIT](LICENSE)
