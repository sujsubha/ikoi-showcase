# Practice Partner: technical design

## Key engineering decisions

1. **A fixed three-step AI pipeline, not autonomous agents.** The order of work never changes (extract, draft, validate), so a fixed pipeline is easier to test, evaluate and audit than an agent that picks its own steps.
2. **Human approval enforced in the data model.** The core promise, that nothing becomes a record without the therapist's approval, shouldn't depend on the UI. The design requires an approval audit event before an approved note can exist. *Designed; built with the AI pipeline.*
3. **One application and one database.** A small operation runs this, so the backend, front end and (later) AI calls live in one Spring Boot app, and PostgreSQL holds everything, including future search. Fewer moving parts to secure, back up and pay for.
4. **Synthetic data only until a security checklist passes.** No real client data enters the system until items like encryption, MFA, least-privilege roles and a tested backup restore are done. This keeps privacy risk at zero while the system is young.

## How it's tested

| Suite | What it covers | Result |
| --- | --- | --- |
| Front end (Vitest, Testing Library) | Empty list message, clients listed by name, redirect to sign-in when the session has expired, error message when the server fails | **4 of 4 passed** (run on 2026-12-26 for this showcase) |
| Back end (JUnit, Testcontainers with a real PostgreSQL) | Health endpoint is public; API without login returns 401; pages without login redirect to sign-in; client list sorted by name; database constraints; first migration applied | 14 tests in the repository. **Not run for this showcase**, and the project has no CI yet |

## Code samples

**Who may see what.** A browser page that needs login is redirected to sign-in, but an API call gets a plain 401, so the React app decides what to do (for example, send the user to sign in again).

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
            .authorizeHttpRequests(requests -> requests
                    .requestMatchers("/actuator/health", "/actuator/health/**").permitAll()
                    .anyRequest().authenticated())
            .oauth2Login(withDefaults())
            .exceptionHandling(exceptions -> exceptions
                    .defaultAuthenticationEntryPointFor(
                            new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED),
                            PathPatternRequestMatcher.withDefaults().matcher("/api/**")))
            .logout(logout -> logout.logoutSuccessUrl("/"));
    return http.build();
}
```

**Testing the API against a real database** (shortened excerpt). `oidcLogin()` stands in for a signed-in user, so no sign-in server is needed, and the test runs against PostgreSQL in a container.

```java
@Test
void returnsClientsSortedByName() throws Exception {
    clients.save(new Client("Test Client B"));
    clients.save(new Client("Test Client A"));

    mvc.perform(get("/api/clients").with(oidcLogin()))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$", hasSize(2)))
            .andExpect(jsonPath("$[0].displayName").value("Test Client A"))
            .andExpect(jsonPath("$[1].displayName").value("Test Client B"));
}

@Test
void requiresLogin() throws Exception {
    mvc.perform(get("/api/clients"))
            .andExpect(status().isUnauthorized());
}
```

*Code samples © 2026 IKOI. All rights reserved. Shown for review only; not licensed for reuse.*

---

[← Practice Partner](overview.md) · © 2026 IKOI. All rights reserved.
