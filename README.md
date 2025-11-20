# Video2PDF

비디오 파일을 PDF로 변환하는 도구입니다.

## 개요

비디오 파일에서 프레임을 추출하여 PDF로 변환하는 도구입니다. 중복 프레임 제거 및 흐림 이미지 필터링 기능을 포함합니다.

## 주요 기능

- 비디오에서 프레임 추출
- 중복 프레임 자동 제거 (SSIM 기반)
- 흐림 이미지 필터링 (Laplacian variance)
- 이미지를 PDF로 변환
- PDF 압축 (Ghostscript 사용)
- PDF 분할/병합/삭제

## 사용 방법

```bash
python video2pdf.py --filename <비디오파일명> [옵션]
```

### 옵션

- `--filename`: 입력 비디오 파일명 (필수, `./in/` 디렉토리에 위치)
- `--env`: 처리 모드
  - `full`: 변환 + PDF 생성 + 압축 (기본값)
  - `cnv`: 이미지 변환만
  - `pdf`: PDF 생성 + 압축만
  - `cmp`: 압축만
  - `skip`: PDF 분할/병합 전용
- `--split`: PDF 분할
  - `skip`: 분할 안 함 (기본값)
  - `full`: 전체 페이지 분할
  - `pages`: 특정 페이지 분할 (예: "1-10,30,40-45")
- `--delete`: PDF 페이지 삭제
  - `skip`: 삭제 안 함 (기본값)
  - `pages`: 삭제할 페이지 (예: "1-10,30,40-45")
- `--merge`: PDF 병합
  - `skip`: 병합 안 함 (기본값)
  - `full`: `./pdf/split/` 디렉토리의 모든 PDF 병합
- `--blur_threshold`: 흐림 검사 임계값 (기본값: 100.0, 높을수록 엄격)

### 예제

```bash
# 전체 변환
python video2pdf.py --filename video.mov

# 이미지 변환만
python video2pdf.py --filename video.mov --env cnv

# PDF 생성 및 압축만
python video2pdf.py --filename video.mov --env pdf

# 특정 페이지 분할
python video2pdf.py --filename video.mov --split "1-10,20,30-40"

# 페이지 삭제
python video2pdf.py --filename video.mov --delete "5,10-15"

# PDF 병합
python video2pdf.py --filename video.mov --merge full
```

## 요구사항

- Python 3.12
- opencv-python
- scikit-image
- img2pdf
- PyPDF4
- reportlab
- Ghostscript (PDF 압축용)

## 설치

### uv 설치

#### Windows
```powershell
# PowerShell에서 실행
irm https://astral.sh/uv/install.ps1 | iex
```

#### macOS / Linux
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 터미널을 재시작하거나 다음 명령어로 PATH에 추가:
```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

### 가상환경 설정

```bash
# Python 3.12 가상환경 생성
uv venv --python 3.12

# 가상환경 활성화
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 패키지 설치

```bash
# uv를 사용한 패키지 설치
uv pip install -r requirements.txt

# Ghostscript 설치 (macOS)
brew install ghostscript

# Ghostscript 설치 (Ubuntu/Debian)
sudo apt-get install ghostscript
```

## 파일 구조

- `video2pdf.py`: 메인 스크립트
- `utils/pdfutils.py`: PDF 분할/병합/워터마크 유틸리티
- `utils/pdf_compressor.py`: PDF 압축 유틸리티
- `in/`: 입력 비디오 파일 디렉토리
- `out/`: 추출된 이미지 저장 디렉토리
- `pdf/`: 생성된 PDF 파일 저장 디렉토리
- `pdf/split/`: 분할된 PDF 파일 저장 디렉토리

## 알고리즘

### 중복 프레임 제거
- SSIM (Structural Similarity Index)을 사용하여 이전 프레임과 비교
- SSIM 값이 1.00인 경우 중복으로 판단

### 흐림 이미지 필터링
- Laplacian variance를 사용하여 이미지 선명도 측정
- 임계값보다 낮은 경우 흐린 이미지로 판단하여 제외

### 프레임 추출 주기
- 기본값: 초당 8프레임 추출 (`eachByFrame=8`)
- FPS에 따라 자동으로 추출 주기 계산

## PDF 압축 레벨

- `0`: default
- `1`: prepress
- `2`: printer
- `3`: ebook (기본값)
- `4`: screen

## 참고

- 비디오 파일은 `./in/` 디렉토리에 위치해야 합니다.
- 추출된 이미지는 `./out/` 디렉토리에 저장됩니다.
- 생성된 PDF는 `./pdf/` 디렉토리에 저장됩니다.
- Ghostscript가 설치되어 있어야 PDF 압축이 작동합니다.

---

해당 프로젝트는 Examples-Python의 Private Repository에서 공개 가능한 수준의 소스를 Public Repository로 변환한 것입니다.
