# 위지우 | GitHub 포트폴리오

## ChestView-PACS

ChestView-PACS는 흉부 X-ray DICOM 영상을 등록하고 조회한 뒤, 영상 처리 결과를 비교하고 검토할 수 있는 교육용 웹 서비스입니다. 초급프로젝트 PBL 수업에서 3인 팀으로 개발했습니다.

### 주요 기능

- **영상 관리 및 검토** — 케이스별 DICOM 영상 등록·검색·조회, 병변 위치 표시, 검토 이력 관리
- **DICOM 뷰어** — 영상 확대·축소·이동, 윈도우 중심·폭과 밝기 조절
- **영상 처리 및 ROI 분석** — Gaussian Filter, CLAHE, Canny Edge Detection 적용과 관심영역(ROI)의 통계·히스토그램 표시
- **AI 분석** — 사전학습 모델을 활용한 흉부 X-ray 소견별 예측 점수 표시

### 사용 기술

| 영역 | 기술 |
| --- | --- |
| 웹 서비스 | Python, Streamlit |
| DICOM 처리 및 시각화 | pydicom, NumPy, OpenCV, Plotly |
| AI 분석 | TorchXRayVision, DenseNet-121 |
| 인증·데이터 관리·배포 | Firebase Authentication, Cloud Firestore, JCloud |

### 본인의 역할과 기여

| 담당 기능 | 직접 구현한 내용 |
| --- | --- |
| DICOM 뷰어 | DICOM 영상을 표시하고, 확대·축소와 이동, 윈도우 중심·폭 및 밝기 조절 기능을 구현했습니다. |
| Gaussian Filter | 필터 강도(σ)를 조절하고, 원본과 처리 영상을 같은 표시 조건에서 나란히 비교할 수 있도록 구현했습니다. |
| ROI 분석 | 화면에서 드래그한 영역을 원본 픽셀 좌표로 변환해 저장하고, 같은 영역의 처리 전후 통계와 히스토그램을 공통 눈금으로 비교하도록 구현했습니다. |
| AI 분석 탭 | 사전학습 모델을 뷰어에 연결하고, 원본 영상 미리보기와 소견별 예측 점수를 표시하도록 구현했습니다. |

[Gaussian Filter 및 AI 분석 기능 구현 PR #8](https://github.com/lsanghyl/ChestView-PACS/pull/8) · [ROI 분석 및 전후 비교 개선 커밋](https://github.com/lsanghyl/ChestView-PACS/commit/e5d1c62)

### 시연 영상

[ChestView-PACS 시연 영상 보기](https://drive.google.com/file/d/1s7NRUls34DRtcSj_dvaEV9T-t1KycZ82/view?usp=sharing)

DICOM 영상 등록부터 뷰어 조회, 알고리즘 적용과 ROI 통계 비교, AI 분석 및 검토까지의 사용 흐름을 담았습니다. 영상의 DICOM 뷰어, Gaussian Filter 전후 비교, ROI 통계 및 AI 분석 탭에서 담당 기능을 확인할 수 있습니다.

### 코드 주소와 실행 방법

[ChestView-PACS GitHub 저장소](https://github.com/lsanghyl/ChestView-PACS)

Python이 설치된 환경에서 다음 명령을 실행합니다. 가상환경 활성화 명령은 Windows Git Bash 기준입니다.

```bash
git clone https://github.com/lsanghyl/ChestView-PACS.git
cd ChestView-PACS
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

터미널에 표시된 로컬 주소에서 앱을 엽니다. 로그인과 케이스 관리 기능에는 Firebase 환경 설정이 필요합니다. 뷰어에서 사용할 테스트 영상은 [공개 흉부 X-ray DICOM 샘플](https://github.com/uavila/dicom-test-files/blob/main/files/gdcm-CR-MONO1-10-chest.dcm)에서 받을 수 있습니다.
