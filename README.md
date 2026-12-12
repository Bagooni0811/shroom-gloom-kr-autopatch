# Shroom and Gloom 한국어 패치 — 자동 패치 저장소

비공식 유저 한글화 **Shroom and Gloom 한국어 번역 개선판**의 자동 업데이트용 저장소입니다.

- `manifest.json` — 게임 빌드별 한글패치 정보(파일 해시)
- `patches/<게임 빌드>.zip` — 게임 원본에서 한글패치 상태로 바꾸는 **차분 데이터**
  (게임 원본 파일은 들어 있지 않으며, 원본 게임 파일이 있어야만 적용됩니다)

## 사용법
1. 설치기(`ShroomGloomKR-Installer.exe`)로 한 번 설치합니다.
2. 설치기가 Steam 실행 옵션에 자동 패치 프로그램을 등록합니다(Steam이 켜져 있으면 물어본 뒤 잠깐 껐다 켭니다).
   직접 넣으려면 Steam 라이브러리 → Shroom and Gloom 우클릭 → 속성 → 일반 → **실행 옵션**에:
   ```
   "<게임 폴더>\ShroomGloomKR-AutoPatch.exe" %command%
   ```
3. 이후 게임을 켤 때마다 이 저장소를 확인해, 게임 업데이트·번역 수정이 있으면 자동으로 적용한 뒤 게임을 실행합니다.
   - 새 게임 버전용 패치가 아직 없으면 글자가 깨지지 않게 원본으로 되돌려 영어로 실행합니다.
   - 인터넷이 안 되거나 오류가 나도 게임은 그대로 실행됩니다.

## 라이선스·출처
- 번역: CC BY-NC-SA 4.0 — 원 번역 [YU-Kangg/shroom-and-gloom-korean](https://github.com/YU-Kangg/shroom-and-gloom-korean),
  팀 글냥이 데모 패치([oatone-textcat/shroom-and-gloom-demo-korean](https://github.com/oatone-textcat/shroom-and-gloom-demo-korean)) 기반 개선판
- 글꼴: Noto Sans KR — SIL Open Font License 1.1

개발사(Team Lazerbeam)·배급사(Devolver Digital)와 관계없는 비공식 한글화입니다.
