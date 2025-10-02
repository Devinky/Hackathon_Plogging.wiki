
# JSON Web Token
✅ **토큰 기반 인증 · 인가 시스템 설계** <br>
- REST API에 적합한 세션리스 인증을 구현한다.
<br>

## 1️⃣ 개요
✔ **토큰 기반 인증의 특징과 효과**
> 1. 무상태성 <br>
> 서버가 유저의 세션을 저장할 필요가 없기에 상태 관리에 자원을 사용하지 않는다. <br>
> 따라서, 무상태로 효율적인 검증이 가능하다.
>
> 2. 확장성 <br>
> 상태 관리를 서버에서 하지 않으므로 추후 서버 확장에도 유리한 이점을 가진다.
>
> 3. 무결성 <br>
> HS256 대칭 키 알고리즘으로 암호화하여 위·변조된 토큰은 유효하지 않은 토큰으로 판단, 무결성이 보장된다. <br>
<br>

## 2️⃣ 아키텍쳐
| 요소 | 역할 | 흐름 |
|---------------|------|-------------------|
| **JwtProvider** | JWT 생성, 유효성 검사 (`validToken`), 클레임 추출, 인증 객체 (`Authentication`) 생성 담당. **JWT 핵심 로직** | 로그인 성공 시 토큰 생성, 필터에서 토큰 유효성 검사 및 인증 정보 생성 |
| **JwtFilter** | 모든 요청에 대해 **OncePerRequestFilter**를 상속하여 작동, HTTP 헤더에서 JWT를 추출하고 `JwtProvider`를 통해 검증 후 `SecurityContextHolder`에 인증 정보 설정 | 요청 처리 전 실행, 인증 검증 후 SecurityContext에 정보 저장 |
| **WebSecurityConfig** | Spring Security 설정. CSRF, 세션 비활성화 (`STATELESS`), `/member/**` 및 `/plogging/**` 경로에 대한 ROLE_MEMBER 인가 설정, 그리고 `JwtFilter`를 `UsernamePasswordAuthenticationFilter` 앞에 추가하여 JWT 기반 인증 활성화 | 요청이 먼저 시큐리티 인가 규칙 확인 및 `JwtFilter` 등록 |
| **AuthorizationValidate** | 플로깅 API 호출 시, 요청의 토큰에 포함된 회원 ID와 DB에서 조회한 회원 정보가 일치하는지 확인하는 **추가적인 비즈니스 로직 검증** 수행 | API에서 직접 호출되어 토큰과 회원 정보 일치 여부를 검증 |
| **ExceptionManager**, <br> **AppException**, <br> **ErrorCode** | 전역 예외 처리(`@RestControllerAdvice`) `RuntimeException` 및 `AppException` (커스텀 예외)을 처리하여 일관된 HTTP 상태 코드와 메시지를 응답 반환 | 검증 실패 시 예외 발생 후 일관된 에러 응답 반환 |
| **WebMvcConfig** | CORS (Cross-Origin Resource Sharing) 설정. 클라이언트(`http://localhost:3000`)에서의 요청 허용, JWT를 포함하는 `Authorization` 헤더 노출하도록 설정 | 클라이언트-서버 통신 환경 설정 |
<br>

## 3️⃣ 코드 스니펫
### ✔ Security Package <br>
<img width="218" height="322" alt="image" src="https://github.com/user-attachments/assets/2c27bdd3-f524-4cf2-af0a-55569466d154" /> <br>

### ✔ JwtFilter <br>
<img width="690" height="581" alt="image" src="https://github.com/user-attachments/assets/615fc756-9454-4d74-b54a-12ceb0b87284" /> <br>

### ✔ AuthenticationValidate <br>
<img width="639" height="579" alt="image" src="https://github.com/user-attachments/assets/018a7c56-9b4c-493d-be9c-739281cf6f5e" />)
