# 수신 상담 시뮬레이터 (개발 검증판)

React + Vite. 첨부 수신 상담기능 개발서의 모의판. 실제 금융 상담에 사용하기 전 본부·전산·준법 검증 필요.

## 실행
Node.js 22와 Git 설치 후 Git Bash에서 이 폴더로 이동:

```bash
npm install
npm test
npm run dev
```
브라우저에서 터미널에 표시된 localhost 주소를 열기. 종료 Ctrl+C.
빌드: `npm run build` / 미리보기: `npm run preview`.

## GitHub
GitHub에서 빈 Private 저장소를 생성하고 아래 실행. YOUR-USERNAME과 저장소 이름을 실제 값으로 교체.
```bash
git init -b main
git add .
git commit -m "Initial consultation simulator"
git remote add origin https://github.com/YOUR-USERNAME/credit-consult.git
git push -u origin main
```
GitHub Pages는 별도 수동 실행 워크플로 제공. Settings > Pages > Source > GitHub Actions 선택, Actions > Deploy demo to Pages > Run workflow. 계정 및 저장소 설정에 따라 Pages 이용 제한이 있을 수 있음. Private 저장소라도 Pages 사이트가 공개될 수 있으므로 내부 운영은 승인된 사내 환경 사용. 고객정보, 실제 계좌정보, 내부 지침을 저장소에 올리지 말 것.

## 구성
- src/engine.js: 설정표, 세금, 배당, 건강보험, 예금 재예치 계산
- src/main.jsx: 입력·결과·출력 화면
- src/style.css: 반응형 화면 및 A4 인쇄
- engine.test.js: 계산 단위 테스트 11개

## 검증 및 미완료
- 단위 테스트 11개 통과. 제작 환경 npm 패키지 미캐시로 React 빌드 및 브라우저 테스트는 미실시.
- C4 고소득 세율은 null로 차단. C5 자격은 직원 확인. C6/C7/C8/C13은 개발서 가정이며 법령 검증을 하지 않음. 건강보험료율은 직접 입력하며 기본값 없음. 미래 세율은 마지막 등록값 유지 가정. 실제 상담 금지.
- 건강보험의 배당 포함 및 다른 금융기관 소득 합산, 출자 우대 효과의 별도 금액 요약, 출자 비과세 자격 세분화, 재예치 시 실제 잔여한도 및 출자 우대 재적용은 추가 구현 필요. 10년 비교의 배분은 예금 칸 비율 기준이며 적금 선택 시 일시납 예금 가정으로 비교.
- A4 인쇄 스타일 제공, 모든 항목 선택 시 한 페이지 보장은 브라우저에서 확인 필요. 인증/권한, 감사 로그, 데이터베이스, 에삐 연동 없음.
- 공제 비과세는 직원 확인 및 합산 한도 조건을 동시에 만족할 때만 0원 가정 표시. 실제 상품설계서 우선.
