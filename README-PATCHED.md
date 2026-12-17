# WebGoat Patch README

## Overview

This patch adds an **optional hardened deployment profile** to the supplied WebGoat project.
The goal is to reduce unnecessary information disclosure when running the application in a
more restricted environment, while preserving WebGoat's intentionally vulnerable lessons.

**Important:** WebGoat is an OWASP security-training application. Its lessons deliberately
contain vulnerable examples. This patch does not turn WebGoat into a production-safe
application and does not remediate every vulnerability in the lessons.

## Files changed

### 1. `src/main/resources/application-hardened.properties` — added

This new Spring profile changes several deployment settings:

- Sets HTTP error responses not to include stack traces.
- Sets HTTP error responses not to include exception messages or binding-error details.
- Restricts HTTP-accessible Spring Actuator endpoints to `health`.
- Hides health endpoint component details.
- Reduces verbose logging for WebGoat and WebWolf packages.

The file is opt-in. Existing default configuration remains unchanged, so the training lessons
and their expected behavior are not intentionally altered by this patch.

### 2. `README.md` — updated

Added instructions explaining how to activate the hardened profile and reminding operators
to keep WebGoat isolated and avoid exposing it to untrusted networks.

### 3. `PATCH_NOTES.md` — added

Documents the changes, the reason intentionally vulnerable lessons were not rewritten, and
the validation limitation encountered in the build environment.

## How to enable the hardened profile

For a packaged JAR:

```bash
java -jar target/webgoat-2026.6-SNAPSHOT.jar --spring.profiles.active=hardened
```

For Docker, add the environment variable:

```bash
-e SPRING_PROFILES_ACTIVE=hardened
```

Keep published ports bound to loopback unless remote access is specifically required. If
remote browser access is necessary, use a properly configured TLS reverse proxy and restrict
access with network controls.

## What was not changed

WebGoat intentionally teaches security weaknesses such as SQL injection, cross-site scripting,
insecure deserialization, weak cryptography, and security misconfiguration. Automatically
rewriting those lesson examples would undermine the training material and could break lesson
tests. For that reason, lesson implementations and their deliberately vulnerable behavior
were not broadly modified.

This patch also did not claim to upgrade every dependency to its newest version. Dependency
updates require compatibility review and a successful build/test cycle; indiscriminate upgrades
can break the lessons or application.

## Validation status

- ZIP archive integrity: checked successfully.
- `pom.xml` XML syntax: parsed successfully.
- Hardened profile and documentation: confirmed present in the archive.
- Maven compilation and automated tests: **not run successfully** in the available environment.
- Reason: the project declares Java 25, while the available runtime was Java 21; additionally,
  the Maven wrapper could not download Maven because Maven Central was unreachable.

After installing JDK 25 and ensuring Maven Central is reachable, validate the project with:

```bash
./mvnw clean verify
```

Run dependency and security scans in an environment with access to the required vulnerability
feeds. Review any findings before treating the project as suitable for a particular deployment.

## Summary

The patch is a small, opt-in deployment-hardening baseline. It reduces error-detail disclosure,
limits Actuator exposure, and quiets application logging when the `hardened` profile is enabled.
It intentionally preserves WebGoat's vulnerable lessons and has not been verified by a full
Maven build or test run in the environment used to prepare this archive.
