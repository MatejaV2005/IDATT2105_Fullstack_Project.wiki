# Unit Testing

## Overview

The project uses **Spring Boot Test** with **MockMvc** for controller-level testing, **Mockito** with `@ExtendWith(MockitoExtension.class)` for service-level testing, and direct instantiation with `ReflectionTestUtils` for utility-level testing. Tests validate HTTP behavior, business logic, authorization enforcement, and token operations without starting the full application context.

---

## Controller Tests

### Configuration

**`@WebMvcTest(Controller.class)`** loads only the web layer for a specific controller, not the full Spring application context. This keeps tests fast and focused on HTTP behavior.

**`@Import(SecurityConfig.class)`** brings in the real security configuration so that `@PreAuthorize` annotations are actually enforced during tests. Without this, all authorization checks would be bypassed.

**`@MockitoBean`** declares mock instances of every service and repository the controller depends on. If a dependency is missing, the entire test class fails to start because Spring cannot wire the controller.

**JwtAuthFilter mock in `@BeforeEach`** bypasses actual JWT parsing by stubbing `doFilter` to simply call `chain.doFilter`. Authentication is instead controlled through Spring Security's test utilities, giving each test method full control over the caller's identity and role.

**GlobalExceptionHandler** is active during tests and intercepts exceptions thrown by the service layer. Test assertions must match the handler's behavior — for example, `IllegalArgumentException` results in 400, `EntityNotFoundException` results in 404, and `BadCredentialsException` results in 401.

### Utilities

**`authWithRole()` helper** builds a `UsernamePasswordAuthenticationToken` containing a `JwtUserPrinciple` with test values for userId, orgId, email, and role:

```java
private Authentication authWithRole(String role) {
    JwtUserPrinciple principal = new JwtUserPrinciple(1L, 10L, "test@example.com", role);
    return new UsernamePasswordAuthenticationToken(
        principal, null, List.of(new SimpleGrantedAuthority(role))
    );
}
```

**`.with(authentication(...))`** injects the auth principal into MockMvc requests. **`.with(csrf())`** adds a CSRF token for mutating requests.

**`MockMultipartFile`** simulates file uploads for multipart endpoints without actual file I/O.

### Patterns

**Success paths** use `when(...).thenReturn(...)` to stub service responses, then assert status codes and response bodies.

**Failure paths** use `when(...).thenThrow(...)` to simulate exceptions, then assert the correct HTTP error status.

**Authorization tests** verify that unauthorized roles receive 403 and that `verify(..., never())` confirms the service layer was never invoked — a forbidden request should never reach business logic.

---

## Service Tests

### Configuration

Service tests use **`@ExtendWith(MockitoExtension.class)`** instead of loading any Spring context. This is pure unit testing — no HTTP layer, no security, no database. Dependencies are injected via Mockito annotations:

- `@Mock` creates mock instances of repositories
- `@InjectMocks` creates the service under test and injects the mocks into its constructor

```java
@ExtendWith(MockitoExtension.class)
public class OrganizationServiceTest {

    @Mock
    private OrganizationRepository organizationRepository;

    @Mock
    private OrgUserBridgeRepository orgUserBridgeRepository;

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private OrganizationService organizationService;
}
```

### What Service Tests Validate

**Business logic correctness** — verifying that the service transforms input correctly, applies null-safe partial updates, and returns expected results:

```java
Organization result = organizationService.updateOrganization(1L, request, 1L);
assertEquals("New Name", result.getOrgName());
assertEquals("123 Main St", result.getOrgAddress()); // unchanged, was null in request
```

**Tenant scoping** — verifying that the service checks org membership before allowing operations, and throws `EntityNotFoundException` when the user is not a member:

```java
when(orgUserBridgeRepository.findByOrganizationIdAndUserId(1L, 99L))
    .thenReturn(Optional.empty());

assertThrows(EntityNotFoundException.class,
    () -> organizationService.updateOrganization(1L, request, 99L));
```

**Side effect verification** — using `ArgumentCaptor` to inspect what was actually saved to the database. This is critical for operations like `createOrganization` where the service creates both an organization and an `OrgUserBridge` with the OWNER role:

```java
ArgumentCaptor<OrgUserBridge> bridgeCaptor = ArgumentCaptor.forClass(OrgUserBridge.class);
verify(orgUserBridgeRepository).save(bridgeCaptor.capture());
OrgUserBridge savedBridge = bridgeCaptor.getValue();
assertEquals(OrgUserRole.OWNER, savedBridge.getUserRole());
```

**Guard clauses** — verifying that when a precondition fails (e.g., user not found), downstream operations never execute:

```java
verify(organizationRepository, never()).save(any());
verify(orgUserBridgeRepository, never()).save(any());
```

### Key Difference from Controller Tests

Controller tests mock the service layer and test HTTP behavior. Service tests mock the repository layer and test business logic. The boundary is clean — each layer is tested in isolation with its dependencies mocked.

---

## Utility Tests

### Configuration

Utility classes like `JwtUtil` are tested through direct instantiation without any Spring context. Since `JwtUtil` relies on a `@Value`-injected secret and a `@PostConstruct` init method, tests use `ReflectionTestUtils` to set the secret and invoke initialization manually:

```java
@BeforeEach
void setUp() {
    jwtUtil = new JwtUtil();
    ReflectionTestUtils.setField(jwtUtil, "secret", TEST_SECRET);
    ReflectionTestUtils.invokeMethod(jwtUtil, "init");
}
```

### Spring Integration Sub-Test

A separate `@Nested` class uses `@ExtendWith(SpringExtension.class)` with `@Import(JwtUtil.class)` and `@TestPropertySource` to verify that Spring's property injection wires the secret correctly and produces a functional bean. This catches configuration issues that pure unit tests would miss:

```java
@Nested
@ExtendWith(SpringExtension.class)
@Import(JwtUtil.class)
@TestPropertySource(properties = "jwt.secret=...")
class PropertyLoadingTest {
    @Autowired
    JwtUtil jwtUtil;

    @Test
    void jwtUtilBeanInitialisesWithInjectedSecret() {
        String token = jwtUtil.generateToken(user, bridge);
        assertNotNull(token);
    }
}
```

### What Utility Tests Validate

**Token generation** — tokens are non-null, have the correct three-part JWT structure, and are unique per user.

**Token validation** — fresh tokens pass validation, tampered signatures fail, tokens signed with different keys fail, and random/empty strings fail.

**Claim extraction** — each claim (userId, legalName, role, orgId) is extracted correctly from a valid token, and invalid tokens throw `JwtException` consistently across all extraction methods.

**Security boundary** — tokens signed by a different `JwtUtil` instance (different secret key) are rejected by both `isTokenValid` and all `extract*` methods, ensuring key isolation.

---

## Test Structure

All test classes use `@Nested` classes grouped by method or endpoint, with `@DisplayName` annotations for readable test reports:

```
OrganizationServiceTest
├── createOrganization
│   ├── creates organization and assigns OWNER role to user
│   └── throws EntityNotFoundException when user not found
├── findOrganizationsByUserId
│   ├── returns list of organizations for user
│   └── returns empty list when user has no organizations
├── updateOrganization
│   ├── updates all fields when provided
│   ├── only updates non-null fields (partial update)
│   ├── throws when user does not belong to organization
│   └── throws when organization not found
```

---

## Key Testing Principles

**Test at the correct boundary.** Controllers test HTTP behavior with mocked services. Services test business logic with mocked repositories. Utilities test pure logic with no mocks.

**Authorization tests are mandatory.** Every endpoint restricted by `@PreAuthorize` has at least one test verifying that unauthorized roles receive 403 and that the service layer is never invoked.

**One assertion focus per test.** Each test method verifies a single behavior — keeping failures easy to diagnose.

**Use `ReflectionTestUtils` for generated IDs.** Entity fields annotated with `@GeneratedValue(strategy = GenerationType.IDENTITY)` have no public setter. `ReflectionTestUtils.setField` bypasses this to set predictable IDs in tests.

**`ArgumentCaptor` over `any()` for side effects.** When testing that a service saves the correct data, capture the actual argument passed to the repository and assert on its fields rather than just verifying the method was called.