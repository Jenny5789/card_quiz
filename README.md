<div align="center">

# Card Quiz

Provider·상태관리·CRUD를 적용한 **Flutter 플래시카드 앱**

`Flutter` · `Dart` · `Provider` · `SharedPreferences`

<img src="assets/images/screenshots/screenshots1.png" alt="홈 화면" width="88%" />

</div>

---

## 1. 프로젝트 개요

- **배경:** 단어를 외우고 틀린 카드를 복습할 수 있도록 Flutter로 플래시카드 앱 구현
- **목표:** 단어장·카드 CRUD, 학습 모드, 오답 복습, 오늘의 통계를 하나의 앱에서 제공
- **기간:** 2026.06.09 – 2026.06.10
- **규모:** 화면 8개 / 테마 색상 3종 / 학습 방향 3종

| 영역 | 기술 | 사용 이유 |
| --- | --- | --- |
| UI | Flutter | 크로스플랫폼 위젯, 웹·데스크톱·모바일 단일 코드베이스 |
| 언어 | Dart | Flutter 공식 언어, 강타입·null-safety |
| 상태관리 | Provider (ChangeNotifier) | 테마·글자 크기를 여러 화면에서 공유 |
| 저장 | SharedPreferences | 서버 없이 로컬 JSON 직렬화 저장 |

---

## 2. 주요 화면

| 홈 화면 | 단어장 목록 |
| --- | --- |
| <img src="assets/images/screenshots/screenshots1.png" width="100%" alt="홈 화면"> | <img src="assets/images/screenshots/screenshots2.png" width="100%" alt="단어장 목록"> |
| ① 오늘의 통계 · 최근 학습 단어장 | ② 단어장 추가·수정·삭제 |

| 학습 화면 | 학습 결과 |
| --- | --- |
| <img src="assets/images/screenshots/screenshots4.png" width="100%" alt="학습 화면"> | <img src="assets/images/screenshots/screenshots6.png" width="100%" alt="학습 결과"> |
| ③ 카드 뒤집기 · 맞춤/틀림 체크 | ④ 정답률 · 틀린 카드 목록 · 오답 복습 |

---

## 3. 주요 기능

### 3-1. 단어장·카드 관리
- 단어장·카드 추가, 수정, 삭제, 드래그 순서 변경, 검색
- 앞면 비어 있으면 저장 차단

### 3-2. 학습 모드
- 카드 탭으로 앞뒤 뒤집기, 맞춤·틀림 체크
- 학습 방향: 앞→뒤 / 뒤→앞 / 랜덤

### 3-3. 학습 결과·오답 복습
- 정답률과 틀린 카드 목록 표시
- 틀린 카드만 모아 재학습

### 3-4. 오늘의 학습 통계
- 홈 화면에 맞춤·틀림·정답률·최근 학습 단어장 표시

### 3-5. 설정
- 테마 색상 3종(제주 밭·제주 바다·한라 노을), 글자 크기, 학습 방향 기본값
- `ChangeNotifier` + Provider로 앱 전체에 즉시 반영

### 3-6. 온보딩
- 첫 실행 시 앱 사용법 안내, 샘플 단어장 2개 자동 생성

---

## 4. 문제 해결 경험

### 1) 설정 변경이 다른 화면에 반영 안 됨

- **문제:** 설정 화면에서 테마·글자 크기를 바꿔도 이미 열린 화면에 적용되지 않음
- **원인 분석:** 각 화면이 독립된 상태를 가져 변경 사실을 모름
- **해결:** `AppSettings`를 `ChangeNotifier`로 구현하고 `Provider`로 최상위에 주입, 화면에서 `watch`로 구독
- **결과:** 설정 변경 즉시 모든 화면에 반영

### 2) 뒤→앞 학습 시 원본 카드 변경

- **문제:** 학습 방향을 뒤→앞으로 설정하면 원본 카드의 앞뒤가 바뀌는 버그
- **원인 분석:** 카드 객체를 직접 참조해 `front`·`back`을 교환
- **해결:** 학습 시작 시 카드 복사본을 생성해 앞뒤만 교환, 원본 덱은 그대로 유지
- **결과:** 원본 데이터 보존, 학습 방향 전환 후에도 단어장 정상 표시

### 3) 오답 복습용 임시 덱 관리

- **문제:** 오답 복습을 누르면 원본 덱이 틀린 카드만으로 교체됨
- **원인 분석:** 결과 화면에서 원본 덱 객체에 직접 필터 결과를 덮어씀
- **해결:** 틀린 카드 리스트로 임시 `Deck` 객체를 생성해 학습 화면에 전달, 저장하지 않음
- **결과:** 원본 덱 유지, 오답 복습 후에도 단어장 정상 조회

---

## 5. 한계와 개선 방향

- **로컬 저장 전용:** SharedPreferences는 브라우저·기기별로 분리, 클라우드 동기화 미지원
- **단일 사용자:** 단어장 공유·협업 기능 없음
- **가져오기 없음:** CSV·텍스트 파일에서 카드 일괄 임포트 미구현

---

<details>
<summary><b>실행 방법과 파일 구조</b></summary>

<br />

Flutter SDK (Dart 3.12 이상).

```bash
flutter pub get
flutter run -d chrome
```

```
card_quiz/
├── lib/
│   ├── main.dart              # 진입점, Provider 등록
│   ├── models/                # Deck, CardItem, 오늘 통계 데이터 클래스
│   ├── screens/               # 홈, 단어장, 카드, 학습, 결과, 설정, 온보딩 화면
│   ├── services/              # 저장(storage_service), 설정 상태(app_settings)
│   └── theme/                 # 테마 색상
├── assets/images/             # 앱 아이콘, README 스크린샷
└── pubspec.yaml               # 의존성 목록
```

</details>

---

## 6. 프로젝트를 통해 얻은 경험

- **상태관리 설계:** `ChangeNotifier` + `Provider`로 여러 화면에서 전역 설정을 공유하도록 구성
- **불변성 유지:** 학습·오답 복습 시 원본 데이터를 보존하고 복사본으로만 조작하는 방식 적용
- **직렬화:** 중첩 객체(`Deck` → `CardItem` 리스트)를 JSON으로 변환·복원하는 `toJson`/`fromJson` 구현
