# /summarize

유튜브 URL을 입력받아 블로그 포스트용 요약 문서를 만드는 스킬입니다.

## 사용법

```
/summarize https://youtube.com/watch?v=영상ID
```

## 실행 순서

1. **영상 정보 추출**: yt-dlp로 영상 제목, 설명, 길이 등 메타데이터 수집
2. **자막 다운로드**: yt-dlp로 자막 다운로드 (한글/영어 우선)
3. **내용 분석**: `content_analyzer.md` 서브에이전트를 호출하여 핵심 내용 분석
4. **스크린샷 추출**: FFmpeg로 주요 장면 이미지 추출 (4-6개)
5. **블로그 포스트 생성**: 마크다운 형식으로 요약 문서 작성

## 사용 도구

- `yt-dlp`: 유튜브 영상 정보 및 자막 다운로드
- `ffmpeg`: 스크린샷 추출

## 작업 단계별 명령어

### 1. 영상 정보 및 자막 다운로드
```bash
# 영상 정보만 추출 (다운로드 없이)
yt-dlp --skip-download \
  --write-auto-sub --sub-lang ko,en \
  --convert-subs srt \
  --write-info-json \
  -o "output/%(title)s.%(ext)s" \
  "유튜브URL"

# 스크린샷용 저화질 영상 다운로드
yt-dlp -f "worst[height>=360]" \
  --merge-output-format mp4 \
  -o "output/%(title)s.%(ext)s" \
  "유튜브URL"
```

### 2. 자막 파일 분석
- `output/` 폴더에서 `.srt` 파일 확인
- `.info.json` 파일에서 영상 메타데이터 확인

### 3. 서브에이전트 호출
`content_analyzer.md` 에이전트에게 자막 파일을 전달하여:
- 전체 내용 요약 (3-5줄)
- 주요 섹션 구분 (4-6개)
- 각 섹션의 핵심 내용
- 스크린샷 추출 시점

### 4. 스크린샷 추출
```bash
# 특정 시점의 스크린샷 추출
ffmpeg -i "input.mp4" -ss 00:02:30 \
  -vframes 1 -q:v 2 \
  "blog_output/screenshot_1.jpg"
```

### 5. 블로그 포스트 생성
마크다운 형식으로 `blog_output/` 폴더에 저장:

```markdown
# [영상 제목]

**채널**: [채널명]
**길이**: [영상 길이]
**링크**: [YouTube URL]

## 요약

[3-5줄로 영상의 핵심 내용 요약]

## 주요 내용

### 1. [첫 번째 주제]

![스크린샷 1](screenshot_1.jpg)

[해당 섹션의 상세 내용]

### 2. [두 번째 주제]

![스크린샷 2](screenshot_2.jpg)

[해당 섹션의 상세 내용]

...

## 핵심 포인트

- 포인트 1
- 포인트 2
- 포인트 3

## 마치며

[결론 및 최종 의견]

---
*원본 영상*: [YouTube 링크]
```

## 결과물

`blog_output/` 폴더에 저장:
- `summary.md`: 블로그 포스트 마크다운 파일
- `screenshot_1.jpg ~ screenshot_N.jpg`: 주요 장면 이미지
- `metadata.json`: 영상 정보 (제목, 채널, 길이 등)

## 주의사항

- 자막이 없는 영상은 정확한 요약이 어려울 수 있음
- 스크린샷은 중요한 내용이 나오는 시점에서 추출
- 블로그 포스트는 읽기 쉽게 구조화
- 저작권 표시를 위해 원본 링크 필수 포함
