- [FFmpeg 완전정복](https://iegcnfuv.gensparkspace.com/)

## FFmpeg란?

**FFmpeg**는 비디오, 오디오, 이미지를 변환, 녹화, 스트리밍할 수 있는 강력한 멀티미디어 도구입니다.

### 주요 기능
- 🎥 비디오 형식 변환 (MP4, AVI, MKV 등)
- 🎵 오디오 추출 및 변환
- ✂️ 미디어 파일 자르기/합치기
- 🔄 해상도 변경 및 필터 적용
- 📺 실시간 스트리밍

---

## 기본 명령어 구조

```bash
ffmpeg [전역옵션] [입력파일옵션] -i 입력파일 [출력파일옵션] 출력파일
```

### 명령어 구성 요소

| 구성 요소 | 설명 | 예시 |
|---------|------|-----|
| **전역 옵션** | 전체 프로세스에 영향 | `-y` (덮어쓰기), `-n` (덮어쓰기 금지) |
| **입력 옵션** | 입력 파일 읽기 방식 설정 | `-ss` (시작 시간), `-t` (지속 시간) |
| **`-i`** | 입력 파일 지정 | `-i input.mp4` |
| **출력 옵션** | 인코딩 및 출력 설정 | `-c:v libx264`, `-b:v 1M` |
| **출력 파일** | 결과물 파일명 | `output.mp4` |

### 기본 예제

```bash
# 간단한 형식 변환
ffmpeg -i input.avi output.mp4

# 기존 파일 자동 덮어쓰기
ffmpeg -y -i input.avi output.mp4
```

---

## FFmpeg 처리 과정

### 전체 데이터 흐름

```mermaid
graph LR
    A[입력 파일] --> B[Demuxer<br/>역다중화]
    B --> C[Decoder<br/>디코딩]
    C --> D[Filter<br/>필터 처리]
    D --> E[Encoder<br/>인코딩]
    E --> F[Muxer<br/>다중화]
    F --> G[출력 파일]
    
    style A fill:#e1f5ff
    style G fill:#ffe1e1
    style D fill:#fff4e1
```

### 각 단계 설명

```mermaid
graph TD
    A[📁 입력 파일<br/>예: video.mkv] --> B[🔓 Demuxer]
    B --> C1[📹 비디오 스트림]
    B --> C2[🎵 오디오 스트림]
    B --> C3[💬 자막 스트림]
    
    C1 --> D1[🔄 비디오 디코더]
    C2 --> D2[🔄 오디오 디코더]
    
    D1 --> E1[🎨 비디오 필터<br/>크기조정, 자르기 등]
    D2 --> E2[🎚️ 오디오 필터<br/>볼륨, 리샘플 등]
    
    E1 --> F1[📦 비디오 인코더<br/>H.264, H.265 등]
    E2 --> F2[📦 오디오 인코더<br/>AAC, MP3 등]
    
    F1 --> G[🔒 Muxer]
    F2 --> G
    C3 --> G
    
    G --> H[📁 출력 파일<br/>예: output.mp4]
    
    style A fill:#cce5ff
    style H fill:#ffcccc
    style E1 fill:#ffffcc
    style E2 fill:#ffffcc
```

### 처리 모드 비교

| 모드 | 설명 | 장점 | 단점 | 사용 예 |
|-----|------|-----|-----|--------|
| **Streamcopy<br/>(스트림복사)** | 재인코딩 없이 복사만 | ⚡ 매우 빠름<br/>🎯 품질 손실 없음 | ❌ 필터 적용 불가<br/>❌ 일부 형식 변환 제한 | 컨테이너만 변경<br/>`-c copy` |
| **Transcoding<br/>(트랜스코딩)** | 디코딩 후 재인코딩 | ✅ 필터 적용 가능<br/>✅ 모든 형식 변환 가능 | 🐌 느림<br/>📉 품질 손실 가능 | 해상도 변경<br/>`-c:v libx264` |

---

## 주요 옵션 설명

### 1. 일반 옵션

| 옵션 | 설명 | 예시 |
|-----|------|-----|
| `-i` | 입력 파일 지정 | `-i video.mp4` |
| `-y` | 확인 없이 덮어쓰기 | `-y` |
| `-n` | 파일이 있으면 중단 | `-n` |
| `-t` | 지속 시간 지정 | `-t 30` (30초) |
| `-ss` | 시작 위치 지정 | `-ss 00:01:30` |
| `-to` | 종료 위치 지정 | `-to 00:05:00` |

### 2. 비디오 옵션

| 옵션 | 설명 | 예시 |
|-----|------|-----|
| `-c:v` | 비디오 코덱 지정 | `-c:v libx264` (H.264)<br/>`-c:v libx265` (H.265)<br/>`-c:v copy` (복사) |
| `-b:v` | 비디오 비트레이트 | `-b:v 1M` (1 Mbps)<br/>`-b:v 5000k` (5 Mbps) |
| `-r` | 프레임 레이트 | `-r 30` (30fps)<br/>`-r 60` (60fps) |
| `-s` | 해상도 변경 | `-s 1920x1080` (Full HD)<br/>`-s 1280x720` (HD) |
| `-vf` | 비디오 필터 | `-vf scale=1280:720` |
| `-aspect` | 화면 비율 | `-aspect 16:9` |
| `-vn` | 비디오 제거 | `-vn` |

### 3. 오디오 옵션

| 옵션 | 설명 | 예시 |
|-----|------|-----|
| `-c:a` | 오디오 코덱 지정 | `-c:a aac` (AAC)<br/>`-c:a libmp3lame` (MP3)<br/>`-c:a copy` (복사) |
| `-b:a` | 오디오 비트레이트 | `-b:a 192k` (192 kbps)<br/>`-b:a 320k` (320 kbps) |
| `-ar` | 오디오 샘플레이트 | `-ar 44100` (44.1kHz)<br/>`-ar 48000` (48kHz) |
| `-ac` | 오디오 채널 수 | `-ac 2` (스테레오)<br/>`-ac 1` (모노) |
| `-af` | 오디오 필터 | `-af "volume=0.5"` |
| `-an` | 오디오 제거 | `-an` |

### 4. 자막 옵션

| 옵션 | 설명 | 예시 |
|-----|------|-----|
| `-c:s` | 자막 코덱 | `-c:s mov_text` |
| `-sn` | 자막 제거 | `-sn` |

### 5. 스트림 지정자

스트림 지정자는 특정 스트림을 선택할 때 사용합니다.

| 지정자 | 의미 | 예시 |
|-------|------|-----|
| `:v` | 모든 비디오 스트림 | `-c:v libx264` |
| `:a` | 모든 오디오 스트림 | `-c:a aac` |
| `:s` | 모든 자막 스트림 | `-c:s copy` |
| `:0` | 첫 번째 스트림 | `-c:0 copy` |
| `:v:0` | 첫 번째 비디오 스트림 | `-b:v:0 2M` |
| `:a:1` | 두 번째 오디오 스트림 | `-c:a:1 aac` |

---

## 실용 예제

### 📹 기본 변환

```bash
# AVI를 MP4로 변환
ffmpeg -i input.avi output.mp4

# MKV를 MP4로 변환 (빠른 복사)
ffmpeg -i input.mkv -c copy output.mp4
```

### ✂️ 자르기와 분할

```bash
# 30초부터 1분간 자르기
ffmpeg -i input.mp4 -ss 00:00:30 -t 00:01:00 -c copy output.mp4

# 처음 10초만 추출
ffmpeg -i input.mp4 -t 10 -c copy output.mp4

# 1분부터 끝까지
ffmpeg -i input.mp4 -ss 00:01:00 -c copy output.mp4
```

### 🎨 해상도 변경

```bash
# 1280x720으로 변경
ffmpeg -i input.mp4 -s 1280x720 -c:a copy output.mp4

# scale 필터 사용 (더 정밀한 제어)
ffmpeg -i input.mp4 -vf scale=1280:720 -c:a copy output.mp4

# 비율 유지하며 너비를 1280으로
ffmpeg -i input.mp4 -vf scale=1280:-1 -c:a copy output.mp4

# 비율 유지하며 높이를 720으로
ffmpeg -i input.mp4 -vf scale=-1:720 -c:a copy output.mp4
```

### 🎵 오디오 작업

```bash
# 비디오에서 오디오만 추출
ffmpeg -i video.mp4 -vn -c:a copy audio.aac
ffmpeg -i video.mp4 -vn -c:a libmp3lame -b:a 320k audio.mp3

# 오디오 제거
ffmpeg -i input.mp4 -an -c:v copy output_no_audio.mp4

# 오디오 교체
ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 output.mp4
```

### 🔊 비트레이트 조정

```bash
# 비디오 비트레이트 설정 (파일 크기 감소)
ffmpeg -i input.mp4 -b:v 1M -c:a copy output.mp4

# 비디오와 오디오 모두 조정
ffmpeg -i input.mp4 -b:v 2M -b:a 192k output.mp4

# CRF 방식 (품질 기반, 0-51, 낮을수록 고품질)
ffmpeg -i input.mp4 -c:v libx264 -crf 23 -c:a copy output.mp4
```

### 🎬 프레임 레이트 변경

```bash
# 30fps로 변경
ffmpeg -i input.mp4 -r 30 output.mp4

# 60fps로 변경
ffmpeg -i input.mp4 -r 60 output.mp4
```

### 📐 회전 및 뒤집기

```bash
# 90도 시계방향 회전
ffmpeg -i input.mp4 -vf "transpose=1" output.mp4

# 180도 회전
ffmpeg -i input.mp4 -vf "transpose=2,transpose=2" output.mp4

# 좌우 반전
ffmpeg -i input.mp4 -vf "hflip" output.mp4

# 상하 반전
ffmpeg -i input.mp4 -vf "vflip" output.mp4
```

### 🖼️ GIF 생성

```bash
# 비디오를 GIF로 변환
ffmpeg -i input.mp4 -vf "fps=10,scale=320:-1:flags=lanczos" output.gif

# 고품질 GIF (palette 사용)
ffmpeg -i input.mp4 -vf "fps=15,scale=640:-1:flags=lanczos,palettegen" palette.png
ffmpeg -i input.mp4 -i palette.png -filter_complex "fps=15,scale=640:-1:flags=lanczos[x];[x][1:v]paletteuse" output.gif
```

### 📸 이미지 추출

```bash
# 1초마다 이미지 추출
ffmpeg -i input.mp4 -vf fps=1 output_%04d.png

# 특정 시점의 이미지 추출
ffmpeg -i input.mp4 -ss 00:00:05 -frames:v 1 thumbnail.png

# 모든 프레임 추출
ffmpeg -i input.mp4 output_%04d.png
```

### 🎞️ 이미지에서 비디오 생성

```bash
# 이미지 시퀀스를 비디오로
ffmpeg -framerate 30 -i image_%04d.png -c:v libx264 -pix_fmt yuv420p output.mp4

# 단일 이미지를 5초 비디오로
ffmpeg -loop 1 -i image.jpg -c:v libx264 -t 5 -pix_fmt yuv420p output.mp4
```

---

## 스트림 선택하기

### 스트림 맵핑 개념

```mermaid
graph TB
    subgraph "입력 파일들"
        A[입력0: video.mkv<br/>스트림 0: 비디오<br/>스트림 1: 오디오 한국어<br/>스트림 2: 오디오 영어]
        B[입력1: subtitle.srt<br/>스트림 0: 자막]
    end
    
    subgraph "맵핑 -map"
        C[-map 0:0<br/>비디오 선택]
        D[-map 0:2<br/>영어 오디오 선택]
        E[-map 1:0<br/>자막 선택]
    end
    
    subgraph "출력 파일"
        F[output.mp4<br/>스트림 0: 비디오<br/>스트림 1: 오디오 영어<br/>스트림 2: 자막]
    end
    
    A --> C
    A --> D
    B --> E
    C --> F
    D --> F
    E --> F
    
    style A fill:#e1f0ff
    style B fill:#e1f0ff
    style F fill:#ffe1e1
```

### -map 옵션 사용법

| 패턴 | 설명 | 예시 |
|-----|------|-----|
| `-map 0` | 첫 번째 입력의 모든 스트림 | `-map 0` |
| `-map 0:v` | 첫 번째 입력의 모든 비디오 | `-map 0:v` |
| `-map 0:a` | 첫 번째 입력의 모든 오디오 | `-map 0:a` |
| `-map 0:0` | 첫 번째 입력의 첫 번째 스트림 | `-map 0:0` |
| `-map 0:2` | 첫 번째 입력의 세 번째 스트림 | `-map 0:2` |
| `-map 1:0` | 두 번째 입력의 첫 번째 스트림 | `-map 1:0` |
| `-map -0:a:1` | 두 번째 오디오 스트림 제외 | `-map 0 -map -0:a:1` |

### 실전 예제

```bash
# 예제 1: 비디오와 첫 번째 오디오만 선택
ffmpeg -i input.mkv -map 0:v:0 -map 0:a:0 -c copy output.mp4

# 예제 2: 여러 입력 파일 합치기
ffmpeg -i video.mp4 -i audio.mp3 \
  -map 0:v:0 -map 1:a:0 \
  -c:v copy -c:a aac \
  output.mp4

# 예제 3: 특정 언어 오디오만 선택
ffmpeg -i input.mkv \
  -map 0:v \
  -map 0:m:language:kor \
  -c copy output.mp4

# 예제 4: 여러 오디오 트랙이 있는 파일 생성
ffmpeg -i video.mp4 -i audio_kr.mp3 -i audio_en.mp3 \
  -map 0:v \
  -map 1:a -map 2:a \
  -c:v copy -c:a aac \
  -metadata:s:a:0 language=kor \
  -metadata:s:a:1 language=eng \
  output.mkv
```

---

## 문제 해결

### 일반적인 문제와 해결책

```mermaid
graph TD
    A[문제 발생] --> B{어떤 문제?}
    
    B -->|파일이 안 열림| C[코덱 확인<br/>ffmpeg -i file.mp4]
    B -->|변환이 느림| D[하드웨어 가속 사용<br/>-hwaccel auto]
    B -->|파일 크기가 큼| E[비트레이트 조정<br/>-b:v 1M]
    B -->|화질이 나쁨| F[CRF 값 낮추기<br/>-crf 18]
    B -->|오디오 싱크 안맞음| G[PTS 재생성<br/>-async 1]
    
    C --> H[올바른 코덱으로<br/>재인코딩]
    D --> I[GPU 인코딩<br/>-c:v h264_nvenc]
    E --> J[2-pass 인코딩<br/>사용 고려]
    F --> K[원본 보존<br/>-c copy 사용]
    G --> L[-vsync 옵션<br/>조정]
    
    style A fill:#ffcccc
    style H fill:#ccffcc
    style I fill:#ccffcc
    style J fill:#ccffcc
    style K fill:#ccffcc
    style L fill:#ccffcc
```

### 유용한 디버깅 명령어

```bash
# 파일 정보 확인
ffmpeg -i input.mp4

# 상세 정보 출력
ffmpeg -i input.mp4 -hide_banner

# 지원되는 코덱 확인
ffmpeg -codecs

# 지원되는 형식 확인
ffmpeg -formats

# 인코딩 진행 상황 보기
ffmpeg -i input.mp4 -c:v libx264 output.mp4 -progress pipe:1
```

### 품질 vs 속도 vs 크기

```mermaid
graph LR
    A[높은 품질<br/>CRF 18<br/>큰 파일<br/>느림] 
    B[균형<br/>CRF 23<br/>중간 크기<br/>보통]
    C[낮은 품질<br/>CRF 28<br/>작은 파일<br/>빠름]
    
    A -->|품질 하락| B
    B -->|품질 하락| C
    C -->|품질 향상| B
    B -->|품질 향상| A
    
    style A fill:#ffcccc
    style B fill:#ffffcc
    style C fill:#ccffcc
```

### CRF 값 가이드

| CRF 값 | 품질 | 용도 | 파일 크기 |
|-------|------|-----|----------|
| 0-17 | 무손실~최고 | 보관용, 편집용 | 매우 큼 |
| 18-23 | 고품질 | 일반 사용 권장 | 큼 |
| 23-28 | 중품질 | 웹 스트리밍 | 중간 |
| 28-51 | 저품질 | 임시 파일 | 작음 |

**권장값:** CRF 23 (기본값, 대부분의 경우에 적합)

---

## 자주 사용하는 명령어 모음

### 빠른 참조표

| 작업 | 명령어 |
|-----|--------|
| 형식 변환 | `ffmpeg -i input.avi output.mp4` |
| 빠른 복사 | `ffmpeg -i input.mkv -c copy output.mp4` |
| 해상도 변경 | `ffmpeg -i input.mp4 -s 1280x720 output.mp4` |
| 비트레이트 설정 | `ffmpeg -i input.mp4 -b:v 1M output.mp4` |
| 품질 설정 (CRF) | `ffmpeg -i input.mp4 -crf 23 output.mp4` |
| 오디오 추출 | `ffmpeg -i video.mp4 -vn -c:a copy audio.aac` |
| 오디오 제거 | `ffmpeg -i input.mp4 -an output.mp4` |
| 구간 자르기 | `ffmpeg -i input.mp4 -ss 10 -t 30 output.mp4` |
| GIF 생성 | `ffmpeg -i input.mp4 -vf "fps=10,scale=320:-1" output.gif` |
| 이미지 추출 | `ffmpeg -i input.mp4 -vf fps=1 img_%04d.png` |
| 프레임레이트 변경 | `ffmpeg -i input.mp4 -r 30 output.mp4` |
| 회전 (90도) | `ffmpeg -i input.mp4 -vf "transpose=1" output.mp4` |
| 볼륨 조절 | `ffmpeg -i input.mp4 -af "volume=0.5" output.mp4` |
| 오디오 교체 | `ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a aac -map 0:v -map 1:a output.mp4` |

---

## 시간 형식 표기법

FFmpeg에서 시간을 지정하는 여러 방법:

| 형식 | 예시 | 설명 |
|-----|------|-----|
| 초 단위 | `30` | 30초 |
| `HH:MM:SS` | `00:01:30` | 1분 30초 |
| `HH:MM:SS.mmm` | `00:01:30.500` | 1분 30.5초 |
| 시간 단위 표기 | `1m30s` | 1분 30초 |

```bash
# 모두 같은 의미 (1분 30초부터)
ffmpeg -ss 90 -i input.mp4 output.mp4
ffmpeg -ss 00:01:30 -i input.mp4 output.mp4
ffmpeg -ss 1m30s -i input.mp4 output.mp4
```

---

## 추가 팁

### ⚡ 성능 향상

```bash
# 하드웨어 가속 (NVIDIA GPU)
ffmpeg -hwaccel cuda -i input.mp4 -c:v h264_nvenc output.mp4

# 하드웨어 가속 (Intel Quick Sync)
ffmpeg -hwaccel qsv -c:v h264_qsv -i input.mp4 output.mp4

# 멀티스레딩 사용
ffmpeg -i input.mp4 -threads 4 output.mp4
```

### 🎯 2-Pass 인코딩 (최고 품질)

```bash
# Pass 1
ffmpeg -i input.mp4 -c:v libx264 -b:v 2M -pass 1 -an -f null /dev/null

# Pass 2
ffmpeg -i input.mp4 -c:v libx264 -b:v 2M -pass 2 -c:a aac output.mp4
```

### 📊 진행 상황 보기

```bash
# 진행률 표시
ffmpeg -i input.mp4 -progress progress.txt output.mp4

# 통계 출력
ffmpeg -i input.mp4 -stats output.mp4
```

---

## 요약

### FFmpeg 사용 흐름도

```mermaid
flowchart TD
    Start([작업 시작]) --> Q1{무엇을 할까?}
    
    Q1 -->|형식 변환| A1[컨테이너만?]
    Q1 -->|편집| B1[자르기/합치기?]
    Q1 -->|품질 조정| C1[크기 줄이기?]
    Q1 -->|추출| D1[오디오/이미지?]
    
    A1 -->|Yes| A2["-c copy 사용"]
    A1 -->|No| A3[코덱 지정]
    
    B1 -->|자르기| B2["-ss -t 사용"]
    B1 -->|합치기| B3["concat 사용"]
    
    C1 -->|Yes| C2["-b:v 또는 -crf"]
    C1 -->|해상도| C3["-s 또는 -vf scale"]
    
    D1 -->|오디오| D2["-vn -c:a"]
    D1 -->|이미지| D3["-vf fps"]
    
    A2 --> End([명령 실행])
    A3 --> End
    B2 --> End
    B3 --> End
    C2 --> End
    C3 --> End
    D2 --> End
    D3 --> End
    
    style Start fill:#e1f5ff
    style End fill:#ccffcc
    style Q1 fill:#ffffcc
```

### 핵심 기억사항

1. **`-i` 전에는 입력 옵션**, **이후에는 출력 옵션**
2. **`-c copy`는 빠르지만 필터 사용 불가**
3. **CRF 23이 대부분 적합** (낮을수록 고품질)
4. **`-map`으로 정확한 스트림 선택 가능**
5. **`-y`로 자동 덮어쓰기** (조심해서 사용)
