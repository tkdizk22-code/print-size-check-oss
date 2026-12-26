# 인쇄 전 체크 0.8.2 | Print Size Check 0.8.2

[한국어 웹 체험](https://print-size-check-071.triplecacao33.chatgpt.site/#demo) · [English web demo](https://print-size-check-071.triplecacao33.chatgpt.site/en/)

웹 체험은 합성 예제로 해상도와 배치를 설명하는 화면입니다. 최신 오프라인 도구의 모든 기능을 사용하려면 [ZIP](https://github.com/tkdizk22-code/print-size-check-oss/archive/refs/heads/main.zip)을 내려받으세요. / The browser demos show effective resolution and placement using synthetic examples. Download the offline tool to use all features.

## 한국어

압축을 모두 푼 뒤 index.html을 Chrome 또는 Edge에서 엽니다. 한국어와 English를 전환할 수 있으며 파일 업로드, 인터넷 연결, 설치가 필요 없습니다. 출력 업체의 사양을 기준으로 검토하세요.

1. PNG/JPG 이미지 파일을 선택하거나 픽셀 수를 입력합니다. 여러 파일은 동일 출력 조건으로 비교됩니다. 상세 보기로 선택을 바꾸고, 픽셀 직접 입력은 파일 목록을 해제합니다.
2. 완성 **재단 크기**와 목표 PPI를 입력합니다. 도련(mm)은 사방 재단선 바깥, 안전 거리(mm)는 사방 안쪽에 동일하게 적용됩니다. 0은 사용하지 않음입니다. A3 420 × 297 mm와 도련 5 mm → 제출 전체 면 430 × 307 mm.
3. **전체 보존 / 면 채우기 / 강제 맞춤**으로 여백, 잘림, 왜곡을 검토합니다. 사방 도련 포함 출력 면의 PPI가 표시됩니다. 원본 바깥 1px의 투명·반투명 픽셀 검사는 선택한 파일에만 적용되며 한 축 32,768px 초과 또는 판독 실패 시 생략됩니다.
4. 파일 선택 + 양수 도련이면 **재단 경계 확대 확인**이 표시됩니다. 각 띠의 위쪽은 도련 외곽, 점선은 재단선, 아래쪽은 안쪽입니다. 노랑은 배치 여백, 회색은 투명 이미지 뒤의 확인용 색입니다. **옅은 색 차이 강조**는 흰색과의 RGB 차이를 12배 표시하는 검토용 미리보기이며 원본, 일반 배치, PPI, 고객 안내 문구 및 출력 검토서를 변경하지 않습니다.
5. 검토서는 A4 세로로 ‘인쇄 / PDF 저장’, 브라우저 머리글/바닥글 끄기. 기본값은 이미지 제외이며 미리보기 포함은 선택 사항입니다. 공유하기 전에 내용과 배치, 실제 인쇄 사양을 확인하세요.

### 합성 예제로 확인

- 7 m 시트지 예제 버튼만 누르면 28,000 × 4,200 px → 101.6 PPI(목표 100). 같은 조건에서 examples/sheet-7000x1050.png는 25.4 PPI, 가로 20,560 px·세로 3,084 px 부족입니다.
- A2 예제 / examples/a2-6000x4000.jpg: 594 × 420 mm, 목표 250 PPI, 전체 보존 시 256.566 PPI와 위아래 각 12 mm 여백. 면 채우기 시 241.905 PPI와 좌우 각 18 mm 잘림.

**주의:** 해상도 충족과 배치 도련 외곽 도달은 실제 인쇄 품질이나 도련 기준 합격을 뜻하지 않습니다. 확대 화면은 축소 원본의 배치를 확인하는 보조 기능이고 배경의 의도된 백지·텍스트·로고 안전 위치, 색상, 원본 내 세부 품질·내부 투명도, 실제 인쇄 품질을 자동 판정하지 않습니다. 원본을 변경하거나 도련을 자동 연장하지 않습니다. PDF 입력 검사는 지원하지 않습니다.

## English

Unzip the full archive and open index.html in Chrome or Edge. Switch 한국어 / English. No installation, internet connection or file uploads are needed. Use your print provider’s specifications.

1. Choose PNG/JPG images or enter pixel dimensions. Multiple images share the same print settings; select **Details** to inspect a file. Editing source pixel dimensions clears the file list.
2. Enter the final trim size and target PPI. Bleed (mm) extends outward and the safe inset (mm) inward, equally on each edge. Zero disables a guide. For A3 trim 420 × 297 mm with 5 mm bleed, the submission area is 430 × 307 mm.
3. Compare **Fit / Fill / Stretch** for blank space, cropping and distortion. Effective PPI includes the bleed area when enabled. The selected image's outermost 1-pixel rows/columns are checked for transparent and semi-transparent pixels; the check is skipped if either axis exceeds 32,768 px or reading fails.
4. With a selected file and positive bleed, **Inspect trim edges at a larger scale** shows four enlarged strips. Each strip runs from the outer bleed edge at the top, across the dashed trim line, to the inside of the trim at the bottom. Yellow indicates placement gaps; gray backs transparency. **Enhance pale color differences** amplifies RGB differences from white by 12× only in the inspection preview; source files, ordinary placement, PPI, client text, and the printed report do not change.
5. Choose A4 portrait and **Print / Save as PDF** with browser headers and footers disabled. Images are excluded by default; inclusion is optional. Review the result and print specifications before sharing.

### Synthetic examples

- The 7 m example button alone loads 28,000 × 4,200 px at 101.6 PPI (100 target). Under the same settings, examples/sheet-7000x1050.png gives 25.4 PPI, short by 20,560 and 3,084 px.
- A2 example / examples/a2-6000x4000.jpg: 594 × 420 mm, 250 PPI target. Fit gives 256.566 PPI and 12 mm above and below. Fill gives 241.905 PPI with 18 mm cropped from each side.

**Limitations:** resolution and geometric bleed placement are not actual print-quality or bleed certification. Enlarged strips show a scaled preview; they cannot determine intentional white borders, text/logo safety, printed color, fine detail, interior transparency, or actual print quality. The app neither edits originals nor extends backgrounds. PDF input inspection is not supported.

MIT License — see LICENSE. Open a GitHub issue with synthetic examples when reporting bugs. Do not post customer images, filenames, local paths or contact information.
