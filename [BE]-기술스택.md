# **프로젝트 기술 스택 (Tech Stack)**

## 🛠️ 기술 스택 한눈에 보기

| 구분 | 기술 |
| :----------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **언어 & 프레임워크** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original-wordmark.svg" alt="Java" width="80" height="80"/> &nbsp;&nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/spring/spring-original-wordmark.svg" alt="Spring Boot" width="80" height="80"/> &nbsp;&nbsp; <img src="https://blog.kakaocdn.net/dna/uyi17/btsFIugveiW/AAAAAAAAAAAAAAAAAAAAAHXy-LpVd7ImtPGP6kJa0Myf7Xgll0vagyewVh6DnCrp/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1753973999&allow_ip=&allow_referer=&signature=wD9o%2FJWmI%2FXwNTUMQaqxrTJzyWU%3D" alt="Spring Data JPA" width="100" height="80"/> |
| **데이터베이스** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="MySQL" width="80" height="80"/> &nbsp;&nbsp; <img src="https://dbdb.io/media/logos/h2-logo.svg" alt="H2" width="80" height="80"/> |
| **인프라 & CI/CD** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="80" height="80"/> &nbsp;&nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" width="70" height="70"/> |
| **빌드 & 문서화** | <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/gradle/gradle-original-wordmark.svg" alt="Gradle" width="80" height="80"/> &nbsp;&nbsp; <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTaVpQzS0VGodq1Iqb9VXLKl0V5I6xbYBy_PQ&s" alt="Swagger" width="70" height="70"/> |
| **테스트 & 도구** | <img src="https://junit.org/junit5/assets/img/junit5-logo.png" alt="JUnit 5" width="70" height="70"/> &nbsp;&nbsp; <img src="https://avatars.githubusercontent.com/u/18898355?s=200&v=4" alt="AssertJ" width="70" height="70"/> &nbsp;&nbsp; <img src="https://raw.githubusercontent.com/mockito/mockito.github.io/master/img/logo.png" alt="Mockito" width="90" height="70"/> &nbsp;&nbsp; <img src="https://miro.medium.com/v2/resize:fit:400/1*OtFSy3VIdAgM78_CIYZ6Mg.png" alt="Rest Assured" width="70" height="70"/> &nbsp;&nbsp; <img src="https://images.velog.io/images/frankle97/post/c80548f1-d9da-4314-b81a-6b9016bb57d6/lombok.png" alt="Lombok" width="100"/> |

## **1. 언어 및 프레임워크**

### **Java 21 & Spring Boot 3.5.3**

-   **선정 이유:**
    -   백엔드 개발자에게 가장 익숙하며, 현업에서 널리 사용되는 조합입니다.
    -   검증된 기술 스택으로서 풍부한 레퍼런스와 활성화된 커뮤니티를 보유하고 있습니다.
-   **Java 21을 사용하는 이유:**
    -   **장기 지원 버전(LTS, Long-Term Support):** 안정성과 보안 패치가 장기간 제공됩니다. 프로덕션 환경에서 장기적으로 운영하기에 적합합니다.
    -   **최신 기능 및 성능 개선:** getLast(), getFirst()와 같은 새로운 List, Set 인터페이스의 메서드 추가로 가독성과 생산성이 향상되었습니다.
-   **Spring Boot 3.5.3을 사용하는 이유:**
    -   **최신 정식 지원 버전:** 현재(2025.07.) 기준으로 가장 안정적인 최신 릴리즈이며, Spring Framework 6.x와 함께 최신 기술 스택과의 호환성이 보장됩니다.
    -   **내장 WAS:** Tomcat이 내장되어 있어 빌드 및 배포 과정이 매우 편리합니다.
    -   **라이브러리 자동 관리:** `spring-boot-starter` 의존성을 통해 라이브러리 간 호환성 문제를 자동으로 관리합니다.

### **Spring Data JPA**

-   **선정 이유:**
    -   객체 지향 프로그래밍과 관계형 데이터베이스 간의 **패러다임 불일치 문제를 해결**합니다.
    -   영속성 컨텍스트(Persistence Context)를 통해 엔티티의 상태 변화를 편리하게 관리할 수 있습니다.
    -   기본적인 CRUD 메서드를 자동으로 제공하여 **개발 생산성을 크게 향상**시킵니다.
    -   쿼리 메서드, 페이징, 정렬과 같은 강력하고 편리한 기능을 기본적으로 지원합니다.

---

## **2. 데이터베이스**

### **운영: MySQL**

-   **선정 이유:**
    -   팀원 모두에게 익숙하며, 방대한 참고 자료를 통해 문제 해결이 용이합니다.
    -   **안정성, 성능, 커뮤니티 인지도**가 높아 신뢰할 수 있는 RDBMS입니다.

### **개발 및 테스트: H2 Database**

-   **선정 이유:**
    -   **In-Memory 데이터베이스**로, 테스트 실행 속도가 매우 빠릅니다.
    -   **데이터 휘발성**을 통해 테스트 실행 시마다 독립적인 환경을 보장하여 테스트의 신뢰도를 높입니다.
    -   별도의 설치나 설정이 필요 없어 개발자의 **데이터 관리 리소스를 최소화**합니다.

---

## **3. 인프라 및 배포**

### **인프라 환경: Docker**

-   **선정 이유:**
    -   `Dockerfile`과 `docker-compose.yml`을 통해 **환경 설정을 코드화하고 문서화**하여 팀원 간 손쉽게 공유할 수 있습니다.
    -   컨테이너 기술을 통해 각 개발자의 로컬 환경 차이로 인한 문제를 원천적으로 방지합니다.
    -   서버 확장, 로드 밸런싱 등 향후 서비스 **확장성을 고려할 때 유리**합니다.

### **CI/CD: GitHub Actions**

-   **기존 방식(스크립트 배포)과의 비교:**

| 구분         | 서버 스크립트 배포 (수동)                                | GitHub Actions 배포 (자동)                                |
| :----------- | :---------------------------------------------------------- | :----------------------------------------------------------- |
| **장점** | 간단하고 즉시 사용 가능하며, 배포 과정이 직관적임.          | **GitHub 이벤트 기반 자동화**, 코드화된 관리, 상세한 로그 및 알림. |
| **단점** | 수동 작업이 많고 인적 실수 가능성이 높으며, 협업 및 추적이 비효율적임. | 복잡한 배포(멀티 서버, 롤백 등) 구현 시 한계, GitHub 플랫폼에 의존. |

-   **선정 이유:**
    -   **간단한 설정과 낮은 러닝 커브:** Jenkins와 같은 전통적인 CI/CD 도구에 비해 설정이 매우 간단합니다.
    -   **GitHub 완벽 통합:** 소스 코드 관리와 배포 파이프라인을 GitHub에서 통합 관리하여 효율적입니다.
    -   **소규모 프로젝트에 최적화:** 현재 프로젝트 단계의 요구사항을 충분히 만족시키며, 개인 또는 소규모 팀에 가장 적합하다고 판단했습니다.

---

## **4. 개발 도구 및 라이브러리**

### **API 문서화: Swagger**

-   **선정 이유:**
    -   클라이언트 개발자에게 가장 친숙하고 널리 사용되는 API 문서화 도구입니다.
    -   **문서 내에서 API 요청을 직접 테스트**할 수 있어 개발 및 소통 효율을 높입니다.
    -   어노테이션 기반으로 코드에 문서를 통합하여 관리가 비교적 간단합니다.

### **빌드 도구: Gradle**

-   **선정 이유:**
    -   **빠른 빌드 속도:** 증분 빌드(Incremental Build) 및 빌드 캐시를 통해 Maven 대비 빌드 속도가 빠릅니다.
    -   **간결한 표현:** XML 기반의 Maven에 비해, Groovy 스크립트를 사용하여 빌드 구성을 더 간결하고 가독성 높게 작성할 수 있습니다.

### **편의성: Lombok**

-   **선정 이유:**
    -   `@Getter`, `@Setter`, `@Builder` 등의 어노테이션을 통해 **보일러플레이트 코드를 획기적으로 제거**하여 코드의 가독성과 유지보수성을 향상시킵니다.

### **테스트 도구**

-   **JUnit 5**: `@BeforeEach`, `@DisplayName` 등 유연하고 강력한 기능을 통해 테스트 코드의 기본 구조를 잡기 위해 사용합니다.
-   **AssertJ**: 메서드 체이닝 기반의 **가독성 높고 유창한(fluent) 단언문**을 작성하기 위해 사용합니다.
-   **Mockito**: **간결한 문법**으로 테스트 대상 객체를 **외부 의존성으로부터 격리**하여 순수한 단위 테스트 작성을 지원합니다.
-   **RestAssured**: `given-when-then` 구조의 BDD 스타일 문법을 사용하여 **API 테스트 코드를 명세서처럼** 간결하게 작성하기 위해 사용합니다.