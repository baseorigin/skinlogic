# skinlogic.

**Understand skin. Design care.**  
피부를 이해하고, 루틴을 디자인하다.

![skinlogic — AI project portfolio](cover.png)

[![Live Demo](https://img.shields.io/badge/Live_Demo-5420D5?style=for-the-badge)](https://baseorigin.github.io/skinlogic/) [![Download HTML](https://img.shields.io/badge/Download_HTML-00D6A3?style=for-the-badge)](https://raw.githubusercontent.com/baseorigin/skinlogic/main/index.html)

AI와 함께 일상의 작은 불편함을 해결하기 위해 만든 개인 스킨케어 루틴 관리 MVP입니다. 보유한 화장품과 생활 습관을 바탕으로 관리 순서와 일정을 설계합니다.

## Preview

공개용 예시 데이터로 실행한 화면입니다.

<table>
  <tr>
    <th width="50%">Today</th>
    <th width="50%">Weekly</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="today.png" width="330" alt="오늘의 관리 화면">
    </td>
    <td valign="top">
      <img src="weekly.png" width="330" alt="주간 관리 화면">
    </td>
  </tr>
</table>

## Features

- 보유 화장품 등록, 수정, 삭제
- 월~일 아침·저녁 루틴 및 제품별 사용 시간·빈도 설정
- 루틴 편집, 재설계 및 이전 설정 복원
- 사용 체크, 피부 기록, JSON 백업 및 복원

## How to use

- **웹에서 사용:** [Live Demo](https://baseorigin.github.io/skinlogic/) 접속
- **파일로 사용:** [index.html](https://raw.githubusercontent.com/baseorigin/skinlogic/main/index.html)을 열고 우클릭 또는 Ctrl+S로 HTML 파일을 저장한 뒤 브라우저에서 실행합니다. 별도의 설치나 회원가입은 필요하지 않습니다.
- 화장품과 피부 설정을 등록하고 주간 루틴을 편집하여 사용합니다.

## Technology

React · HTML · CSS · JavaScript · browser localStorage. shadcn/ui 스타일을 참고한 자체 컴포넌트입니다.

## Limitations & privacy

현재 규칙 기반 MVP이며 AI API, 학술 데이터베이스, 실시간 제품 검색은 연결하지 않았습니다. 의료 진단이나 치료를 제공하지 않으며 제품별 적합성을 보장하지 않습니다. 공개 버전에는 일반적인 예시 제품만 포함합니다. 관리 기록은 브라우저에 저장되며 공개 저장소로 자동 전송되지 않습니다. 공유 기기에서는 주의하고 JSON 백업을 활용하세요.

## Next steps

제품 정보 검증 · 근거 기반 추천 · 구매 상담

---
Personal project · 2026 | AI-assisted development
