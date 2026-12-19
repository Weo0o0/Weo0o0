![Header](https://capsule-render.vercel.app/api?type=rect&color=0:0F1115,100:1E293B&height=130&section=header&text=Weo0o0&fontSize=40&fontColor=E2E8F0&fontAlignY=42&desc=SOC%20Analyst%20%C2%B7%20Security%20Automation%20Developer&descSize=16&descColor=38BDF8&descAlignY=68)

[![Blog](https://img.shields.io/badge/Blog-weo0o0.github.io-0F1115?style=flat-square&logo=githubpages&logoColor=38BDF8&labelColor=161A20)](https://weo0o0.github.io/)
[![X](https://img.shields.io/badge/X-@Hyeon__Backsu-0F1115?style=flat-square&logo=x&logoColor=E2E8F0&labelColor=161A20)](https://x.com/Hyeon_Backsu)

---

## About

로그·패킷 분석과 탐지 파이프라인을 직접 구현하며 **보안 관제(SOC)**와 **관제 자동화 도구 개발**을 준비하고 있습니다.  
Python · FastAPI · React · Suricata를 중심으로, 분석가가 원문 로그와 패킷에서 빠르게 근거를 확인하고 오탐을 걸러낼 수 있는 도구를 만듭니다.

---

## Core Security Projects

| Project | Overview | Key Capabilities | Stack |
| --- | --- | --- | --- |
| [**easy-log-packet-analyzer**](https://github.com/Weo0o0/easy-log-packet-analyzer) | 비전공자·입문자용 웹 기반 로그·패킷 통합 분석 콘솔 | `auth.log(sshd)` · `access.log` · `.evtx` · `.pcap`/`.pcapng` 통합 분석, 3패널 SOC 콘솔, 침해 여부 3단계 자동 판정, 1클릭 피벗(`IP`·`±N초`·후속 성공 확인), 튜터 해설, CSV·학습노트 내보내기 | `Python` `FastAPI` `React` `TypeScript` |
| [**RookiRooki**](https://github.com/Weo0o0/RookiRooki) | 경량 Mini-SIEM 팀 프로젝트 | PCAP/실시간 트래픽 → Suricata 8.0.8(6종 탐지 룰) → FastAPI 파싱·마스킹·심각도 상향 → SQLite → 웹 SOC 대시보드·Discord 알림·트리아지/플레이북 | `Python` `FastAPI` `Suricata` `SQLite` `Docker` |
| [**fastapi-structure-analyzer**](https://github.com/Weo0o0/fastapi-structure-analyzer) | Python AST 기반 FastAPI 구조·보안 분석기 | 프로젝트 파일·API·호출 관계 자동 매핑, KISA형 보안 점검 40개 룰, 테스트·환경변수 흐름 및 탐지 사각지대 분석 | `Python` `AST` `FastAPI` |

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Weo0o0/easy-log-packet-analyzer">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Weo0o0&repo=easy-log-packet-analyzer&theme=dark&bg_color=0F1115&title_color=38BDF8&text_color=E2E8F0&icon_color=38BDF8&border_color=2A303A" alt="easy-log-packet-analyzer" />
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Weo0o0/RookiRooki">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Weo0o0&repo=RookiRooki&theme=dark&bg_color=0F1115&title_color=38BDF8&text_color=E2E8F0&icon_color=38BDF8&border_color=2A303A" alt="RookiRooki" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Weo0o0/fastapi-structure-analyzer">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Weo0o0&repo=fastapi-structure-analyzer&theme=dark&bg_color=0F1115&title_color=38BDF8&text_color=E2E8F0&icon_color=38BDF8&border_color=2A303A" alt="fastapi-structure-analyzer" />
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Weo0o0/obsidian-repo-library">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Weo0o0&repo=obsidian-repo-library&theme=dark&bg_color=0F1115&title_color=38BDF8&text_color=E2E8F0&icon_color=38BDF8&border_color=2A303A" alt="obsidian-repo-library" />
      </a>
    </td>
  </tr>
</table>

---

## Tools & Technical Notes

- [**obsidian-repo-library**](https://github.com/Weo0o0/obsidian-repo-library) — 유용한 GitHub 저장소를 Obsidian에서 카탈로그로 정리하는 시스템 (Dataview · Charts · Mermaid · Templater)
- [**Weo0o0-Note**](https://weo0o0.github.io/) ([`Weo0o0.github.io`](https://github.com/Weo0o0/Weo0o0.github.io)) — 보안 · 네트워크 · 웹 개발 학습 기록 블로그

---

## Tech Stack

- **Security & Detection:** Suricata · Log & Packet Analysis (`auth.log`, `access.log`, `EVTX`, `PCAP/PCAPNG`) · SIEM Pipeline
- **Backend & Automation:** Python · FastAPI · SQLite · Docker · Linux
- **Frontend & Tooling:** React · TypeScript · Git · GitHub

[![Skills](https://skillicons.dev/icons?i=python,fastapi,react,ts,docker,sqlite,linux,git,github,vscode&theme=dark&perline=10)](https://skillicons.dev)

---

## GitHub Analytics

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Weo0o0&theme=github_dark&title_color=38BDF8&icon_color=38BDF8&bg_color=0F1115&border_color=2A303A&text_color=E2E8F0" alt="GitHub Statistics" />
    </td>
    <td width="50%" valign="top">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Weo0o0&theme=github_dark&title_color=38BDF8&icon_color=38BDF8&bg_color=0F1115&border_color=2A303A&text_color=E2E8F0&exclude_repos=Weo0o0.github.io" alt="Most Commit Languages" />
    </td>
  </tr>
</table>
