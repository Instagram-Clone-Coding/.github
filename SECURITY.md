# Security Policy

This file lives in the organization's `.github` repository and is the default security policy
for every repository in the `Instagram-Clone-Coding` organization that does not ship its own
`SECURITY.md`.

The organization maintains an educational Instagram-clone project:

| Repository | Stack |
|---|---|
| [Spring_instagram-clone](https://github.com/Instagram-Clone-Coding/Spring_instagram-clone) | Java 11 · Spring Boot · Spring Security · JWT · Querydsl · MySQL |
| [Spring-Hexagonal-Instagram-Clone](https://github.com/Instagram-Clone-Coding/Spring-Hexagonal-Instagram-Clone) | Same stack, hexagonal-architecture rewrite |
| [React_instagram_clone](https://github.com/Instagram-Clone-Coding/React_instagram_clone) | React · TypeScript · Redux Toolkit · Axios |

## Supported versions

Only the latest commit on the default branch of each repository receives security fixes:

- `develop` — `Spring_instagram-clone`, `React_instagram_clone`
- `main` — `Spring-Hexagonal-Instagram-Clone`, `.github`

The public demo deployment mentioned in the profile README is a portfolio deployment and is not
continuously operated; it should not be treated as a supported production service.

## Reporting a vulnerability

**Please do not open a public issue that describes a vulnerability, includes exploit payloads, or
contains reproduction steps.**

1. Go to the affected repository → **Security** tab → **Report a vulnerability**
   (GitHub private vulnerability reporting).
2. If that form is not available, open a short issue asking a maintainer for a private channel —
   without any technical details.

Please include:

- the affected repository and commit / branch
- a description of the issue and its impact
- steps to reproduce (proof of concept, request/response, script) — redact real credentials
- a suggested fix or mitigation, if you have one

## Response

This is a volunteer, non-commercial project. Maintainers aim to acknowledge reports within
**7 days** and to agree on a disclosure timeline with the reporter. Please allow a reasonable
period for a fix before publishing details.

## Scope

**In scope:** source code, configuration, and build/CI files of the repositories listed above.

**Out of scope:** issues that require access to a maintainer's private account or infrastructure;
raw automated-scanner output without a demonstrated impact; denial-of-service traffic against a
live deployment.

## Contributor checklist

- Never commit credentials (`.env`, `application*.yml`, access keys, SMTP passwords, JWT secrets).
  Put secrets in environment variables; `application.yml` and `.env` are git-ignored on purpose.
- Treat every credential that has ever been committed to git history as leaked and rotate it.
- Scan dependencies before adding or upgrading packages:
  - backend: `trivy fs --scanners vuln <repo>` (after resolving the Gradle dependency graph)
  - frontend: `npm audit`
- Keep Spring Boot / Spring Security / Tomcat / Jackson and the frontend toolchain on patched
  versions — the dependency-upgrade pull requests below track the currently pinned versions.

## Tracked dependency work

- [Spring_instagram-clone #256](https://github.com/Instagram-Clone-Coding/Spring_instagram_clone/pull/256)
- [Spring-Hexagonal-Instagram-Clone #9](https://github.com/Instagram-Clone-Coding/Spring-Hexagonal-Instagram-Clone/pull/9)
- [React_instagram_clone #130](https://github.com/Instagram-Clone-Coding/React_instagram_clone/pull/130)

Remaining findings on the Java 11 line are end-of-life stack items with no upstream fix; moving to
Spring Boot 3.x / Java 17 is the tracked path to clear them.

## 한국어 요약

- **취약점 제보**: 공개 이슈에 상세 내용을 올리지 마세요. 해당 저장소의 **Security → Report a
  vulnerability**(비공개 제보)로 제보해 주시고, 양식이 없다면 세부 내용 없이 유지보수자에게 비공개
  채널을 요청하는 짧은 이슈를 열어 주세요.
- **지원 범위**: 각 저장소의 기본 브랜치(`develop` / `main`) 최신 커밋만 보안 수정을 받습니다.
- **비밀 정보**: `.env`, `application.yml`, 액세스 키, SMTP 비밀번호, JWT secret 등은 절대 커밋하지
  마세요. 이미 커밋된 값이 있다면 반드시 교체(rotate)해야 합니다.
- **의존성 보안 작업**: #256, #9, #130 PR에서 추적 중입니다.
