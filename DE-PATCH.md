# DE patch of jasypt-spring-boot

This fork (`DEsoftware/jasypt-spring-boot`) is maintained by DE software & control GmbH to provide
a version of jasypt-spring-boot that runs on **Spring Boot 4.2** until the upstream project
(`ulisesbocchio/jasypt-spring-boot`) publishes one. It is a stop-gap: the long-term replacement of
jasypt is handled separately (DE Jira D0000_999-5886).

Ticket: DE Jira D0000_999-5885.

## Branches

| Branch    | Content                                                                 |
|:----------|:------------------------------------------------------------------------|
| `master`  | Unchanged mirror of upstream `master` — never commit DE changes here.   |
| `depatch` | DE patch line: upstream `master` plus the changes listed below.         |

DE changes reach `depatch` only via pull request from a `feature/<ticket>-…` or `bugfix/<ticket>-…`
branch.

## Differences from upstream

| Change | Source |
|:-------|:-------|
| Spring Boot 4.2 support: `spring.factories` registers the post-processors under `org.springframework.boot.EnvironmentPostProcessor` (the `org.springframework.boot.env` variant was removed in Spring Boot 4.2); build baseline Spring Boot 4.0.9 / Spring Cloud 2025.1.4; placeholder fixes for environment variables. | Upstream pull request [#439](https://github.com/ulisesbocchio/jasypt-spring-boot/pull/439), commits taken over unchanged as of 2026-11-26 (head `909338e`). |
| Version `4.1.0-DEPATCH1` instead of `5.0.0-SNAPSHOT` set by pull request #439 (upstream `master`: `4.0.5-SNAPSHOT`); groupId and artifactIds unchanged. | DE |
| This file. | DE |

Nothing else differs — POM metadata (URLs, SCM, `distributionManagement`) and the GitHub
workflows are upstream's.

## Compatibility

`4.1.0-DEPATCHn` requires **Spring Boot 4.0 or newer** and Java 17+. Projects on Spring Boot 3.x
stay on the official `4.0.4`.

## Version scheme

`<next upstream minor>-DEPATCH<n>`, starting at `4.1.0-DEPATCH1`. `depatch` always carries the
version of its next release: once a version has been deployed, the next pull request to
`depatch` raises it to `DEPATCH<n+1>` in all four POMs — a released version is never redeployed.

## Build and verify

```shell
mvn -B verify
# against Spring Boot 4.2 explicitly
mvn -B verify -Dspring.boot.version=4.2.0 -Dspring.cloud.version=2026.0.0
```

## Release to DE Nexus

Only from a reviewed and merged state of `depatch`:

```shell
git switch depatch && git pull --ff-only origin depatch
mvn -B clean verify && mvn -B verify -Dspring.boot.version=4.2.0 -Dspring.cloud.version=2026.0.0
mvn -B clean install org.apache.maven.plugins:maven-deploy-plugin:3.1.4:deploy -DskipTests -DaltDeploymentRepository=derelease::<URL of the DE Nexus repository uploaded>
git tag jasypt-spring-boot-parent-4.1.0-DEPATCH1 && git push origin jasypt-spring-boot-parent-4.1.0-DEPATCH1
```

The target is the DE Nexus repository `uploaded`; DE builds resolve it through the DE Nexus
group. `derelease` is only the server id whose credentials the DE Maven `settings.xml`
provides — it does not name the target repository. The exact command is recorded on the ticket.

**Never run `mvn deploy`.** Upstream's POM binds `central-publishing-maven-plugin` (with
`autoPublish`) in the default build: it takes over the `deploy` phase, ignores
`altDeploymentRepository` and uploads to Maven Central. The command above calls the deploy goal
directly instead, which bypasses it. It uploads module by module, so the tests run in the
separate `verify` step first — a test failure mid-deploy would leave a partly released version.
Do not add `-DdeployAtEnd=true`: together with that plugin it reports success and uploads nothing.
For the same reason never use the `release` profile or
`release:prepare`/`release:perform`.

**Do not start the Central release workflow in this fork:** upstream's
`.github/workflows/release.yml` runs on a created GitHub release and on manual dispatch (which
`.github/workflows/maven.yml` suggests after a push to `master`) and attempts a Maven Central
release.

## Syncing with upstream

```shell
git fetch upstream
git switch master && git merge --ff-only upstream/master && git push origin master:master
```

Then merge `master` into `depatch` via a feature branch and pull request. Once upstream releases a
version supporting Spring Boot 4.2, switch DE projects back to the official artifact and stop
maintaining this patch line.
