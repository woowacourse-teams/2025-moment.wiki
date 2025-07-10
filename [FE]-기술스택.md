<h3>1️⃣ 스타일링</h3>
<p><strong>Emotion (with styled-components 사용 가능)</strong></p>
<ul>
<li>조건부 렌더링 및 Props 기반의 동적 스타일링이 유연합니다.</li>
<li>CSS-in-JS 기반으로, 컴포넌트 단위 스타일 관리가 용이합니다.</li>
</ul>
<br/>
<h3>2️⃣ 상태 관리</h3>
<p><strong>TanStack Query</strong></p>
<ul>
<li>서버 상태(데이터 Fetch, 캐시, 갱신 등)를 효율적으로 관리합니다.</li>
<li>CSR(Client-Side Rendering) 환경에서도 캐싱 및 무효화 전략을 활용하여 사용자 경험(UX)을 향상시킬 수 있습니다.</li>
</ul>
<p><strong>Context API</strong></p>
<ul>
<li>전역 상태가 아닌, 로컬 상태(예: 테마, 로그인 사용자 정보 등) 관리에 최소한으로 사용합니다.</li>
<li>별도의 라이브러리 없이도 간단하게 Props를 하위 컴포넌트로 전달할 수 있습니다.</li>
</ul>
<br/>
<h3>3️⃣ 번들러</h3>
<p><strong>Webpack</strong></p>
<ul>
<li>가장 높은 수준의 커스터마이징이 가능한 번들러입니다.</li>
<li>프로젝트가 복잡해질 경우 다양한 Loader 및 Plugin을 통해 유연하게 대응할 수 있습니다.</li>
<li>Storybook 연동 및 코드 스플리팅 제어가 용이합니다.</li>
<li>활발한 생태계와 풍부한 자료를 보유하고 있습니다.</li>
</ul>
<br/>
<h3>4️⃣ 배포 &amp; CI/CD</h3>
<p><strong>AWS S3 + CloudFront</strong></p>
<ul>
<li>정적 리소스(SPA 빌드 결과물, 이미지 등)를 안정적으로 호스팅합니다.</li>
<li>CloudFront(CDN)를 통해 전 세계 사용자에게 빠르고 효율적인 콘텐츠 전송이 가능합니다.</li>
</ul>
<p><strong>GitHub Actions</strong></p>
<ul>
<li>CI: PR 시점에 <code>eslint</code>, <code>prettier</code>, <code>test</code> 등 자동 검사를 수행하여 코드 품질을 보장합니다.</li>
<li>CD: <code>main</code> 브랜치 병합 후 S3에 자동 배포를 진행하여 운영을 자동화합니다.</li>
</ul>
<br/>
<h3>5️⃣ 테스트 및 문서화</h3>
<ul>
<li><strong>Storybook</strong>: 컴포넌트 단위 개발 및 UI 문서화를 지원합니다.</li>
<li><strong>Jest + React Testing Library</strong>: 유닛 및 통합 테스트를 수행합니다.</li>
<li><strong>Cypress</strong>: E2E(End-to-End) 테스트를 통해 실제 사용자 흐름을 검증합니다.</li>
</ul>
<br/>
<h3>6️⃣ Package Manager</h3>
<p><strong>Yarn</strong></p>
<ul>
<li>병렬 설치를 통해 빠른 속도를 제공합니다.</li>
<li>Workspaces 및 <code>yarn.lock</code> 파일을 통해 일관된 의존성 관리가 가능합니다.</li>
<li>프로젝트 규모가 커질수록 의존성 충돌 방지에 유리합니다.</li>
</ul>
<br/>
<h3>7️⃣ 향후 고려 사항</h3>
<ul>
<li><strong>OAuth 로그인 (Google, Kakao)</strong>: 사용자 편의성과 접근성을 높이기 위해 고려하고 있습니다.</li>
<li><strong>TanStack Query Devtools + Persist</strong>: 사용자 경험(UX) 개선 및 쿼리 디버깅 효율화를 위해 고려하고 있습니다.</li>
</ul>
<br/>
<h3>✅ 기술 선정 요약 기준</h3>

기준 | 이유
-- | --
유지보수 | 라이브러리의 커뮤니티와 안정성 고려 (React, Webpack, Yarn 등)
확장성 | 프로젝트 규모 확장 시, 테스트/스토리북/CI/CD 기반의 안정적 대응
팀 협업 | 코드 스타일 자동화(eslint/prettier), PR 기반 배포 파이프라인 구축
사용자 경험 | 빠른 로딩(S3 + CDN), 안전한 상태관리(TanStack Query), 반응형 설계


<!-- notionvc: 623c8770-ba9b-4f40-9fb3-5ce826ba8e9a -->