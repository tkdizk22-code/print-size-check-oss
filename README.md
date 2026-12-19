# 인쇄 전 체크 0.7.1 | Quick start

## 웹 체험 | Browser demos

[한국어 체험](https://print-size-check-071.triplecacao33.chatgpt.site/#demo) · [English demo](https://print-size-check-071.triplecacao33.chatgpt.site/en/)

- 한국어 웹 체험에는 기존 미터·밀리미터와 함께 인치, 원본 픽셀, 목표 PPI에 필요한 최소 픽셀이 표시됩니다. 7 m 시트지 웹 예제와 같은 결과를 보려면 다운로드판에서 아래의 7,000 × 1,050 px 예제 이미지를 여세요.
- The browser demos use sample images. The Korean demo shows inches, source pixels, and minimum pixel dimensions alongside metric sizes. To reproduce the 7 m web demo in the offline tool, select the included 7,000 × 1,050 px sample image as described below.
- 이 변경은 웹 체험에만 적용됩니다. 다운로드판은 0.7.1입니다. / This is a web demo update only. The offline tool remains at version 0.7.1.

## 한국어
압축을 모두 풀고 index.html을 Chrome이나 Edge에서 엽니다. 설치나 인터넷 연결은 필요 없습니다. 아래 목표는 검산용입니다. 실제 작업에는 출력 업체 지정값을 사용하세요.

1. **시트지**　‘7 m 시트지 예제’를 누른 뒤 파일 선택에서 examples/sheet-7000x1050.png를 엽니다. 출력 7 × 1.05 m, 목표 100 PPI에서 두 축 모두 25.4 PPI 미달입니다. 가로 20,560 px, 세로 3,084 px가 부족합니다. 버튼만 누르면 28,000 × 4,200 px의 별도 예제가 표시되며 두 축 101.6 PPI로 충족합니다.
2. **A2**　‘A2 예제’를 누른 뒤 examples/a2-6000x4000.jpg를 엽니다. 594 × 420 mm, 목표 250 PPI입니다. 전체 보존은 256.566 PPI 충족, 위아래 각 12 mm 여백입니다. 면 채우기는 241.905 PPI 미달, 좌우 각 18 mm 잘림입니다.
3. **일괄 검사**　두 파일을 함께 선택합니다. 모든 행에 같은 출력 조건이 적용됩니다. ‘상세 보기’로 파일을 바꾸세요. 예제 버튼이나 픽셀 직접 입력은 목록을 지웁니다.
4. **검토서**　‘인쇄 / PDF 저장’에서 A4 세로를 선택하고 머리글·바닥글을 끕니다. 기본값은 이미지 제외입니다. 미리보기를 넣으면 잘리는 부분도 보입니다. 공유 전 내용을 확인하세요.

## English
Extract the entire archive and open index.html in Chrome or Edge. No server or installation is needed. The interface is in Korean. Use the print provider’s target for real jobs.

1. Click **7 m 시트지 예제**, then select examples/sheet-7000x1050.png. At 7 × 1.05 m and 100 PPI, both axes give 25.4 PPI, short by 20,560 and 3,084 pixels. The button alone loads a different 28,000 × 4,200 example at 101.6 PPI.
2. Click **A2 예제**, then select examples/a2-6000x4000.jpg. At 594 × 420 mm and 250 PPI, **전체 보존** (fit) passes at 256.566 PPI with 12 mm above and below. **면 채우기** (fill) fails at 241.905 PPI with 18 mm cropped from each side.
3. Select both files to compare them under one output setting. **상세 보기** opens a single result. Loading an example or editing pixel counts clears the list.
4. **인쇄 / PDF 저장** prints the selected item. Choose A4 portrait and disable browser headers and footers to keep local paths out. Images are off by default. Enabling the preview shows cropped areas too.

