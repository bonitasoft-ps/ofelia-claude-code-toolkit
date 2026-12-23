# Version Migration Checklist

## 7.x → 2021.1 (a.k.a. 7.12)

- [ ] Update Maven parent POM version
- [ ] Check REST API extension compatibility (page API changes)
- [ ] Verify BDM access patterns (DAO changes)
- [ ] Update Living Application descriptors
- [ ] Test all connectors against new runtime
- [ ] Update test dependencies

## 2021.x → 2022.x

- [ ] Check UI Designer page compatibility
- [ ] Verify Living Application navigation
- [ ] Update REST API extension permissions

## 2022.x → 2023.1

- [ ] Java 17 runtime; recompile custom artifacts
- [ ] Multi-tenancy removed
- [ ] Keep `javax.*` imports. Verified in the 2026.2 bundle (u0-u3, engine 11.1.x): Tomcat 9.0.x, `javax.*` (no `jakarta.*` namespace), Hibernate 5.6, Groovy 3.0, Spring 5.3, Java 17. No javax->jakarta, Hibernate 6 or Groovy 4 changes are needed up to 2026.x; do not make them in customer code.
- [ ] Run full regression test suite

## 2023.x → 2024.1

- [ ] Verify Java 17 is the runtime (mandatory)
- [ ] Replace Java 11 patterns with Java 17 features (records, sealed classes)
- [ ] Check for removed/deprecated APIs

## 2024.x → 2025.x

- [ ] **UI Designer → UI Builder**: Plan frontend migration
  - Export existing pages
  - Recreate in UI Builder (Appsmith-based)
  - Test all form validations
  - Verify data bindings
- [ ] Update REST API extensions for new frontend API
- [ ] Test process forms in new UI Builder

## 2024.x / 2025.x → 2026.x

- [ ] **BDM JSON shape (since 2026.1)**: scalar queries (COUNT, SUM...) return `{"value": n}` and
  single-entity queries return an object instead of a one-element array; lists are unchanged. Check
  front-ends and HTTP consumers. Temporary escape hatch:
  `bonita.runtime.business-data.serialization.standard-shape.enabled=false`
- [ ] **Multi-tenancy removed**: engine tables lose `tenantid` (BDM tables are not affected). Fix custom SQL
  on engine tables (columns, JOIN, WHERE) and recompile `TenantCommand` / `PlatformCommand` extensions
- [ ] **Java Security Policy** (Docker images only, ProGrade): the Tomcat bundle does not enable a security manager unless started with `-security`. On Docker, test connectors, REST extensions and Groovy with the policy on
  connectors, REST extensions and Groovy scripts (`Runtime.exec`, file access, system properties) with the
  policy enabled and add only the permissions needed
- [ ] **Tomcat configuration**: edit `setup/tomcat-templates/`, not `server/bin/setenv.(sh|bat)` or
  `bonita.xml`, which `start-bonita` regenerates
- [ ] **Restlet replaced by Spring MVC**: recompile and test every custom REST API Extension

## General Pre-Migration Checklist

- [ ] Full backup of Bonita database
- [ ] Export all BDM data via REST API
- [ ] Document current process versions and active instances
- [ ] Run all tests on current version (baseline)
- [ ] Review Bonita release notes for target version
- [ ] Check third-party connector compatibility
- [ ] Plan rollback strategy
- [ ] Schedule maintenance window
