# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

영수증 지출 관리 앱 — 사용자가 영수증 이미지/PDF를 업로드하면 **Upstage Vision LLM**(LangChain 경유)이 자동으로 파싱하여 구조화된 JSON 지출 데이터로 변환하는 경량 웹 애플리케이션. 데이터베이스 미사용, JSON 파일 기반 저장.

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| 프론트엔드 | React 18 + Vite 5 + TailwindCSS 3 + Axios |
| 백엔드 | Python FastAPI 0.111 + LangChain 0.2 + `langchain-upstage` |
| OCR | Upstage `document-digitization-vision` (Vision LLM) |
| 이미지 처리 | Pillow + pdf2image (시스템 Poppler 필요) |
| 데이터 저장 | `backend/data/expenses.json` (JSON 배열, UUID 키) |
| 배포 | Vercel (프론트 정적 빌드 + 백엔드 서버리스 `@vercel/python`) |

## 개발 명령어

### 백엔드
```bash
# 가상환경 생성 및 활성화
python -m venv venv
venv\Scripts\activate       # Windows
source venv/bin/activate    # Mac/Linux

# 의존성 설치
pip install -r backend/requirements.txt

# 개발 서버 실행
uvicorn backend.main:app --reload
# → http://localhost:8000/docs (Swagger UI)
```

### 프론트엔드
```bash
cd frontend
npm install
npm run dev       # → http://localhost:5173
npm run build     # 프로덕션 빌드 → frontend/dist/
```

## 프로젝트 구조 (목표)

```
receipt-tracker/
├── backend/
│   ├── main.py                    # FastAPI 앱, CORS 설정, 라우터 등록
│   ├── routers/
│   │   ├── upload.py              # POST /api/upload
│   │   ├── expenses.py            # GET/DELETE/PUT /api/expenses
│   │   └── summary.py             # GET /api/summary
│   ├── services/
│   │   ├── ocr_service.py         # LangChain + ChatUpstage 체인
│   │   └── storage_service.py     # expenses.json 읽기/쓰기/추가
│   ├── data/expenses.json         # 지출 객체 JSON 배열
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── pages/                 # Dashboard.jsx, UploadPage.jsx, ExpenseDetail.jsx
│       ├── components/            # DropZone, ParsePreview, ExpenseCard, SummaryCard, FilterBar, Badge, Modal, Toast, ProgressBar
│       └── api/axios.js           # Axios 인스턴스 (VITE_API_BASE_URL 기반)
├── vercel.json
├── .env                           # UPSTAGE_API_KEY (커밋 금지)
└── images/                        # 테스트용 샘플 영수증 이미지
```

## 아키텍처

**요청 흐름**: 브라우저 → `POST /api/upload` (multipart) → `ocr_service.parse_receipt()` → 이미지/PDF → Base64 인코딩 → `ChatUpstage` Vision LLM → `JsonOutputParser` → UUID 부여 → `expenses.json` append 저장 → 파싱된 JSON을 프론트엔드에 반환.

**핵심 설계 결정 사항**:
- `ocr_service.py`는 PDF를 `pdf2image`로 이미지 변환 후 LLM에 전송. Vercel 환경에서는 임시 파일을 `/tmp/`에 저장 (Poppler 번들링 필요 또는 PDF 지원 비활성화).
- `VERCEL=1` 환경변수 감지 시 `storage_service.py`는 `/tmp/expenses.json`을 사용해야 함. Vercel 서버리스 컨테이너는 요청 간 파일 시스템을 유지하지 않아 **컨테이너 재시작 시 데이터 손실** 발생 — MVP 대응책으로 프론트엔드 `localStorage` 병행 저장.
- 프론트엔드 `api/axios.js`는 `import.meta.env.VITE_API_BASE_URL`을 읽음. Vercel 프로덕션에서는 빈 문자열 `""`로 설정하여 같은 도메인 상대 경로로 요청.

## 환경변수

| 변수명 | 위치 | 설명 |
|--------|------|------|
| `UPSTAGE_API_KEY` | `.env` / Vercel 대시보드 | OCR 전체 기능에 필수 |
| `VITE_API_BASE_URL` | `.env.production` / Vercel | Vercel 같은 도메인 라우팅을 위해 `""` 설정 |
| `DATA_FILE_PATH` | Vercel | `VERCEL=1` 감지 시 `/tmp/expenses.json` 자동 전환 |

## API 엔드포인트

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/api/upload` | 영수증 업로드 → OCR 실행 → 파싱된 JSON 반환 |
| GET | `/api/expenses` | 지출 내역 목록 조회; `?from=YYYY-MM-DD&to=YYYY-MM-DD` 선택 |
| DELETE | `/api/expenses/{id}` | UUID로 지출 항목 삭제 |
| PUT | `/api/expenses/{id}` | 지출 항목 필드 부분 수정 |
| GET | `/api/summary` | 총합계·이번달 합계·카테고리별 통계; `?month=YYYY-MM` 선택 |

## 지출 JSON 스키마

```json
{
  "id": "uuid-v4",
  "created_at": "ISO-8601-UTC",
  "store_name": "string",
  "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM | null",
  "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{"name": "string", "quantity": 1, "unit_price": 0, "total_price": 0}],
  "subtotal": 0,
  "discount": 0,
  "tax": 0,
  "total_amount": 0,
  "payment_method": "string | null",
  "raw_image_path": "uploads/..."
}
```

## LangChain / Upstage 연동

`langchain-upstage` 패키지 사용. 체인 구성: `ChatUpstage` (모델: `document-digitization-vision`) + JSON만 출력하도록 지시하는 시스템 프롬프트 → `JsonOutputParser`. LLM에는 항상 **JSON 객체만** 반환하도록 지시하고 다른 텍스트를 포함하지 않도록 명시.

구현 전 최신 문서 확인: context7에서 `langchain-upstage ChatUpstage vision image` 사용법 조회.

## UI 디자인

- 컬러 팔레트: 주요색 `indigo-600`, 배경 `gray-50`, 카드 표면 `white`
- 폰트: Pretendard (CDN), 폴백 Noto Sans KR
- 반응형 그리드: ExpenseList에 `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3` 적용
- 커스텀 Tailwind 애니메이션 필요: `slide-up` (Toast), `scale-in` (Modal), `fade-in` (페이지 전환) — `tailwind.config.js` keyframes에 등록

## 알려진 리스크

- **Vercel 파일 영속성**: `/tmp/expenses.json`은 컨테이너 콜드스타트 시 초기화됨. 클라이언트 `localStorage`에 병행 저장 필수.
- **PDF 변환**: `pdf2image`는 Poppler 바이너리가 필요. Vercel에서 사용 불가 시 — 폴백 오류 메시지 제공 또는 PDF 지원 비활성화.
- **OCR 정확도**: `ParsePreview`는 반드시 편집 가능하게 구현하여 사용자가 파싱 오류를 직접 수정 후 저장할 수 있도록 처리.
