# daias

# 작업 전 확인

- 프로젝트 목적과 아키텍처는 [README.md](README.md)를 확인합니다.
- 코드와 문서의 용어는 [용어사전](documents/glossary.md)을 따릅니다.
- `.agents/skills/`에 작업에 해당하는 스킬이 있으면 읽고 적용합니다.
- 설계 문서는 `implementation/docs/`에서 확인합니다.

# 빌드와 검증

JDK 25를 사용하며, 프로젝트 루트에서 Gradle Wrapper로 실행합니다.

- `./gradlew build`: 빌드와 검사를 수행하고 JAR을 생성합니다.
- `./gradlew spotlessApply`: Java 코드에 포맷을 적용합니다.
- `./gradlew check`: 포맷, Javadoc과 테스트를 검사합니다.
- `./gradlew test`: 테스트를 실행합니다.

# 설정 위치

- [build.gradle](build.gradle): Java 버전, 의존성과 빌드 작업을 설정합니다.
- [settings.gradle](settings.gradle): 프로젝트 이름과 모듈을 구성합니다.
- [포매터 설정](config/formatter/eclipse-java-style.xml): Java 코드 포맷을 정의합니다.
- [Checkstyle 설정](config/checkstyle/checkstyle.xml): Javadoc 검사 규칙을 정의합니다.
