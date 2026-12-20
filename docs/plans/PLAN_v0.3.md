# PLAN v0.3 — 완료 알림 · 동영상 입력 · MP3 출력

> 작성: 2026-12-13 (세션 마무리 시점, 구현 착수 전)
> 상태: **계획 확정 · 구현 미착수**
> 선행: v0.2.0(`3e5fd6e`) · 리팩터링 R1~R5(PR #2, `refactor/layers-2026-12`)
> 근거 조사: `docs/research/COMPETITORS_2026-12.md` §3 Top 8

## 0. 착수 기록 (write-ahead)

- **변경 1줄**: v0.3 범위 3종 — ① 큐 완료 알림 + Dock 진행률 ② 동영상(mp4/mov/mkv 등) 입력 ③ MP3 출력 + 원본 메타데이터 유지 — 를 앱·엔진·설정에 추가한다.
- **영향 ① 참조 지점**: `App/AppModel.swift`(`addFiles`·`pump`·`handle`·`finishSessionIfNeeded`), `App/Models.swift`(`AudioTypes`), `Views/{QueueView,SettingsSheet,TrimSheet,PreviewView}.swift`, `Engine/{EngineLocator,EngineProcess}.swift`, `engine/run.py`(`resolve_inputs`·`process_file`·`convert_audio`).
- **영향 ② 정본 위치**: 입력 확장자·포맷 계약은 `engine/run.py`, 설정 모델은 `App/Settings.swift`, 문자열은 `Resources/{en,ko}.lproj/Localizable.strings`(현재 142키 일치), 파일명 규칙은 `{track} ({label})` 불변.
- **영향 ③ 예외 조항**: 앱 샌드박스 계속 미사용(개인용·직접 배포). 알림 권한 거부 시 조용히 skip(크래시 금지). 동영상은 **오디오 트랙만** 사용하며 트림·파형용 오디오는 캐시에 추출한다. WAV 메타데이터 기록은 이번 범위에서 제외.
- **[NEXT]**: 새 세션에서 이 문서 §8 순서대로 F1(알림+Dock)부터 구현.

## 1. 범위

### 포함 (사용자 선택 1+2+3)

| # | 기능 | 사용자 가치 | 난이도 |
|---:|---|---|---|
| F1 | 큐 종료 알림 + Dock 진행률 | 긴 분리를 다른 일 하며 기다릴 수 있음 | 작음 |
| F2 | 동영상 입력(mp4/mov/mkv/m4v/webm) | 영상에서 바로 보컬/반주 추출 | 중간 |
| F3 | MP3 출력(320k) + 원본 태그 유지 | 공유·휴대용, 라이브러리 정리 유지 | 작음~중간 |

### 제외 (문서에만 보존)

- 스템 믹스 내보내기, 6스템(기타·피아노), 모델 선택·앙상블, 최근 작업 이력, 파형 확대/구간 반복 저장.
- 실시간 DJ 분리, 클라우드/계정, 스트리밍, MIDI/DAW 연동.
- WAV 메타데이터(INFO chunk), 커버 아트 자동 삽입(태그만), Intel 지원, Developer ID/공증(M4 보류).

## 2. F1 — 완료 알림 + Dock 진행률

### 동작

1. 큐가 돌기 시작하면 Dock 타일 배지에 전체 진행률 `NN%` 표시.
   - 전체 진행률 = `(완료 job 수 + 현재 job pct/100) / 전체 job 수` (취소·실패도 완료로 계산).
2. 큐가 끝나면(`finishSessionIfNeeded`) 배지를 잠시 `✓`(실패/취소 0) 또는 `!`(하나라도 실패)로 바꾸고 3초 후 제거.
3. 알림: 앱이 **비활성**일 때만 로컬 알림 1건.
   - 성공: `보컬 분리 완료 · 3개 파일` / 실패: `1개 완료 · 2개 실패`.
   - 클릭 시 앱 활성화 + 완료 화면(`screen = .done`).
4. 설정 `완료 알림` 토글(기본 on) — 꺼져 있으면 알림·배지 모두 생략(배지는 진행률만 유지해도 무방, 구현은 토글 하나로 통일).

### 구현

- 새 파일 `App/CompletionNotifier.swift`
  - `UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound])` — 첫 큐 시작 시 1회 lazy 요청. 거부/오류는 `os_log`만.
  - `notifyFinished(summary:)` — `UNMutableNotificationContent`, `timeInterval` trigger 없이 즉시 전달.
  - `NSApp.dockTile.badgeLabel` 설정·해제. AppDelegate/AppModel과 분리해 테스트 가능하게.
  - 알림 delegate로 클릭 수신 → `NotificationCenter` 커스텀 노티 → `AppModel`이 `.done` 화면 전환.
- `AppModel`: `notifier` 보유, `handle(event)`의 progress에서 `progressFraction` 계산, `finishSessionIfNeeded`에서 `notifyFinished`.
- `Settings.swift`/`SettingsStore`: `notifyOnFinish: Bool = true` 추가(설정 v2에 키 추가, 기본값으로 디코딩 실패 방지 — `decodeIfPresent`).
- `SettingsSheet`: 출력 그룹 아래 `settings.notify` 토글.
- `Localizable.strings`: `settings.notify`, `notify.done.title`, `notify.done.body`, `notify.failed.body` 등 4~5키 en/ko 동시 추가.
- Info.plist: 추가 키 불필요(비샌드박스). `NSUserNotificationAlertStyle`은 legacy라 사용하지 않음.

### 검증

- 빌드 후 `~/Applications/VocalCut.app` 실행 → 3초 톤 2개 큐 → 다른 앱으로 포커스 이동 → 종료 알림·배지 확인(사용자 실기).
- 권한 거부 상태에서 큐 완료 → 크래시 없이 `os_log`만 남는지 확인(시스템 설정에서 알림 끔).

## 3. F2 — 동영상 입력

### 동작

- 드롭·폴더 재귀·`파일 선택` 패널이 `mp4/mov/mkv/m4v/webm`을 받는다.
- 큐에는 파일명·길이·해상도 대신 기존과 같은 오디오 정보(길이) 표시. 오디오 트랙이 없으면 추가 시 오류 알림.
- 엔진은 **첫 오디오 스트림만** 추출해 기존 분리 파이프라인에 넣는다. 출력 이름은 원본 파일명 유지(`영상.mp4` → `영상 (보컬).mp3`).
- 트림·파형·원곡 미리듣기는 추출된 오디오 캐시를 사용한다.

### 엔진 (`engine/run.py`)

- `VIDEO_EXTS = {".mp4", ".mov", ".m4v", ".mkv", ".webm"}` 추가, `resolve_inputs`가 오디오+동영상 모두 수용. 폴더 재귀도 동일.
- `extract_video_audio(src, workdir)`:
  - `ffmpeg -nostdin -hide_banner -loglevel error -y -i src -map 0:a:0 -vn -ac 2 -ar 44100 -c:a pcm_s24le workdir/source.wav`
  - 스트림 없음/실패 → `RuntimeError("no audio track: ...")` → NDJSON `error` 이벤트.
  - 진행률: `emit(type="progress", stage="extracting", pct=0/100, eta=None)` (기존 `trimming`과 동일 패턴).
- `process_file`: `src_effective = extract_video_audio(...)` 후 `trim_source(src_effective, ...)` → demucs. `--start/--end`는 추출본 기준. 출력 경로·라벨은 원본 `src` 기준 유지.
- `--dry-run`: 동영상도 plan에 포함하고 추출은 하지 않는다.
- ffmpeg는 번들 `Resources/engine/bin/ffmpeg`가 PATH 최우선(기존 로직) — Homebrew 없는 맥에서도 동작.

### 앱

- `AudioTypes`(Models.swift)를 `isSupported(_:)`로 확장: 오디오 확장자 + `VIDEO_EXTS`. 기존 `isAudio` 호출부(`addFiles`) 교체. 엔진과 확장자 목록이 어긋나지 않게 주석으로 상호 참조.
- `AppModel.addFiles`: `isSupported` 사용. 동영상 job은 `probe` 실패 시 ffprobe 기반 `MediaProbe`로 duration 채움.
- 새 파일 `App/MediaSupport.swift`
  - `MediaProbe.duration(of:)` — 번들 ffprobe `-v error -show_entries format=duration -of default=nw=1:nk=1`. 오디오는 기존 `AVAudioFile` 우선, 실패 시 ffprobe fallback.
  - `MediaAudio.extractIfNeeded(url) async throws -> URL` — 동영상이면 번들 ffmpeg로 `~/Library/Caches/VocalCut/previews/{sha1(path+mtime+size)}.m4a`(AAC 256k) 추출. 이미 있으면 즉시 반환. 동시 요청은 actor로 직렬화.
  - ffmpeg/ffprobe 경로는 `EngineLocator`가 노출(번들 `Resources/engine/bin` → venv vendor → PATH 순).
- `TrimSheet`/`PreviewView`(원곡 재생): `job.url` 대신 `await MediaAudio.extractIfNeeded(...)` 결과를 사용. 추출 중에는 기존 로딩 표시 재사용, 실패 시 알림.
- `NSOpenPanel.allowedContentTypes`: `[.audio, .movie, .mpeg4Movie, .quickTimeMovie, .folder]`(가능한 범위에서). 드롭 `dropDestination`은 URL을 그대로 받으므로 확장자 검사만 확장.
- 파형: `WaveformCache`는 `AVURLAsset`+`AVAssetReader`라 동영상에서도 오디오 트랙을 읽을 수 있음 → 추출본 URL을 넘기는 쪽으로 통일(코덱 호환 문제 회피).

### 검증

- `ffmpeg -f lavfi -i sine=frequency=440:duration=3 -f lavfi -i color=... -shortest test.mp4`로 3초 mp4 생성 → `engine/.venv/bin/python engine/run.py test.mp4 --stems vocals --format wav --dry-run` 및 실제 fast 분리 → 출력 1개, 길이 3.0s.
- mkv(ffmpeg로 리먹스) 1건, 오디오 트랙 없는 mp4 1건(오류 이벤트 확인).
- 앱: 동영상 드롭 → 큐 길이 표시 → 자르기 시트 파형·재생 → 분리 → 미리듣기 원곡 A/B.

## 4. F3 — MP3 출력 + 메타데이터

### 동작

- 설정 출력 포맷에 `MP3` 추가. 비트레이트는 **320 kbps CBR** 고정(깊이·샘플레이트 옵션 비활성, 기존 AAC와 동일 취급).
- 원본에 title/artist/album/album_artist/date/genre/track/comment가 있으면 출력 파일에 복사.
- 파일명 규칙 불변: `원본 (보컬).mp3`.

### 엔진

- `FORMATS["mp3"] = {"ext": ".mp3", "container": "-", "data": "-", "codec": "libmp3lame", "bitrate": "320k"}` 형태로 확장하고 `convert_audio`에서 분기:
  - mp3: `ffmpeg -nostdin -hide_banner -loglevel error -y -i _out.wav -c:a libmp3lame -b:a 320k -id3v2_version 3 -write_id3v1 1 dst`
  - 기존 wav/flac/alac/aac: `afconvert` 유지.
- `copy_metadata(src, dst_tmp)` 단계(모든 포맷 공통, 실패는 경고 후 계속):
  - `ffmpeg -i converted -i src -map 0:a -map_metadata 1 -c copy out.tmp` → 성공 시 교체.
  - m4a/alac/aac는 `-c copy`가 컨테이너 호환되면 그대로, 실패하면 태그만 별도 기록하지 않고 건너뛴다(음질·재생 우선).
  - WAV는 제외(§1).
- `--dry-run` 출력 경로 확장자 `.mp3` 반영.
- `FORMATS` 기반 `output_path`·`unique_output_path`는 수정 없이 동작.

### 앱

- `AudioFormat`에 `case mp3` 추가: `fileExtension "mp3"`, `hasDepth false`.
- `SettingsSheet` 포맷 Picker는 `AudioFormat.allCases`를 쓰므로 자동 노출. 샘플레이트는 MP3에서 `.source`만 허용(320k CBR은 44.1/48kHz 소스 유지).
- `EngineRequest`는 `format.rawValue`를 그대로 넘기므로 인자 추가 불필요. `Settings` 기본값은 기존 유지(wav).
- `Localizable.strings`: `format.mp3` 1키 추가(표시는 `label`이 대문자라 키 없이도 가능하지만 en/ko 일관성 유지).

### 검증

- 태그가 있는 mp3 입력(ffmpeg로 title/artist/album 지정) → `--format mp3` fast 분리 → `ffprobe -show_format`로 `format_name=mp3`, `bit_rate≈320k`, 태그 3종 일치 확인.
- 출력 재생 길이 = 입력 길이(±0.05s), `unique_output_path` 충돌 시 ` (2).mp3`.
- 앱: 설정 MP3 선택 → 분리 → Finder에서 파일 확인(사용자).

## 5. 변경 파일 예상

| 영역 | 파일 | 내용 |
|---|---|---|
| 엔진 | `engine/run.py` | VIDEO_EXTS·추출 단계·MP3·태그 복사 |
| 앱 | `App/CompletionNotifier.swift` (신규) | 알림·Dock 배지 |
| 앱 | `App/MediaSupport.swift` (신규) | ffprobe 길이·ffmpeg 오디오 추출 캐시 |
| 앱 | `App/AppModel.swift` | notifier 연결, 지원 확장자, 진행률 계산, 완료 요약 |
| 앱 | `App/Models.swift` | `AudioTypes.isSupported` |
| 앱 | `App/Settings.swift`, `App/SettingsStore.swift` | MP3, `notifyOnFinish` |
| 앱 | `Engine/EngineLocator.swift` | ffmpeg/ffprobe 경로 노출 |
| 뷰 | `Views/SettingsSheet.swift` | 알림 토글·MP3 표시 |
| 뷰 | `Views/TrimSheet.swift`, `Views/PreviewView.swift` | 동영상용 추출 오디오 사용 |
| 리소스 | `Resources/{en,ko}.lproj/Localizable.strings` | 신규 키 en/ko 동시 |
| 문서 | `docs/CHANGELOG.md`, `README.md`, `docs/ARCHITECTURE.md` | v0.3 항목·지원 형식 |

## 6. 호환성·위험

- **알림 권한**: ad-hoc 서명 앱도 로컬 알림은 동작하지만, 시스템 설정에서 거부되면 아무 것도 표시되지 않는다. 앱은 실패를 무시하고 진행.
- **Dock 배지**: 진행률 문자열은 1~100% 범위로 clamp. 큐 종료 후 반드시 `nil`로 해제(잔상 방지).
- **동영상 코덱**: mkv의 AC-3/DTS 등은 번들 ffmpeg가 디코드. 8K/긴 영상은 추출 시간이 길어지므로 `stage="extracting"` 진행 표시.
- **캐시 증가**: `~/Library/Caches/VocalCut/previews/`는 mtime 키라 재분리 시 새 파일. 30일 지난 캐시 정리 함수는 후속(문서에 TODO).
- **태그 복사**: 원본에 없는 태그를 만들지 않는다. `-map_metadata 1`은 global+stream 태그를 복사하므로, 출력 컨테이너가 거부하는 태그는 ffmpeg가 경고 후 무시.
- **문자열**: en/ko 키 수·포맷 지정자 교차 검사(현재 142키) 유지. 새 키는 양쪽 동시 추가.
- **파일명**: 동영상도 `{track} ({label})` 규칙 그대로 — 확장자만 출력 포맷을 따른다.

## 7. 릴리스

- 브랜치: `feature/v0.3`(PR #2 머지 후 `main`에서 분기).
- 완료 후 `docs/CHANGELOG.md`에 v0.3.0 항목, `README` 지원 형식 갱신.
- 태그는 사용자 확인 후. 배포는 GitHub Releases 직접만(스토어 금지).

## 8. 구현 순서 (다음 세션)

1. `main` 최신화 → PR #2 머지 여부 확인(미머지면 리뷰 후 머지或 v0.3 브랜치를 그 위에 분기).
2. **F1**: `CompletionNotifier` → AppModel 연결 → 설정 토글/문자열 → 빌드.
3. **F2 엔진**: 추출 단계 + 확장자 → CLI 스모크(mp4/mkv/무음성).
4. **F2 앱**: `MediaSupport` → `AudioTypes`/패널 → 트림·미리듣기 연결 → 빌드.
5. **F3**: MP3 포맷·태그 복사 → CLI 태그 스모크 → 설정 UI → 빌드.
6. 전체: `scripts/install.sh Debug`, `bash -n scripts/*.sh`, `py_compile`, en/ko 키 검사, `codesign --verify --strict`.
7. 커밋·PR(사용자 확인 후), SESSION/CHANGELOG 갱신.

## 9. 완료 정의 (DoD)

- 세 기능 모두 빌드·CLI 스모크 통과, 앱은 `~/Applications/VocalCut.app`에 설치됨.
- 알림/Dock·동영상·MP3는 **사용자 실기 확인 항목**으로 남기고 절차를 1줄로 제공.
- 실패 시 크래시 없이 큐에 오류 표시, 기존 오디오 입력·WAV/FLAC/ALAC/AAC 출력 회귀 없음.
