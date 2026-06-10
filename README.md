# keyword-tool-keepalive

[블로그 황금 키워드](https://naver-keyword-tool-iz0e.onrender.com) 사이트의 **콜드스타트 방지용 핑**.

GitHub Actions가 10분마다 `/healthz`를 호출해 Render 무료 인스턴스가 잠들지 않게 유지합니다.
공개 저장소라 Actions 사용량은 무료·무제한입니다. (비밀값 없음 — 공개 URL만 호출)

- 워크플로: `.github/workflows/keepalive.yml`
- 수동 실행: Actions 탭 → keep-alive → Run workflow
- 참고: GitHub 스케줄은 부하 시 수 분 지연될 수 있고, 저장소가 60일간 활동이 없으면 자동 비활성화됩니다.
