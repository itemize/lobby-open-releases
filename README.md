# lobby-open-releases

"로비 열기" 앱의 **릴리스 전용** 저장소입니다. 소스 코드는 들어 있지 않고, 설치용 APK와 버전 정보만 올립니다.

- `version.json` — 앱이 실행될 때 확인하는 최신 버전 정보(버전코드·버전명·APK 주소·변경점).
- APK는 각 **Release**의 첨부파일로 올립니다.

## 새 버전 배포 방법

1. 새 APK를 빌드한다(`versionCode`를 직전보다 크게).
2. 그 버전으로 Release를 만들고 APK를 첨부한다. 예: 태그 `v1.0`, 파일 `lobby-open-1.0.apk`.
3. `version.json`의 `versionCode`/`versionName`/`url`/`notes`를 그 Release에 맞게 고쳐 커밋한다.

앱은 다음 실행 때 `version.json`을 보고 새 버전이면 설치를 안내한다(사이드로드라 시스템 설치 화면에서 사용자가 한 번 확인).
