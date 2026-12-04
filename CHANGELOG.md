#Change Log
All notable changes to this project will be documented in this file, which follows the guidelines on [Keep a CHANGELOG](http://keepachangelog.com/).

This project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## [25.104.7-M1] - 2026-12-04
### Security
- Updated the imported `cp-maven-common-bom` (`framework-comon-bom.version`) to 25.104.5: guava 33.5.0-jre →
  33.8.0-jre ([CVE-2026-102554](https://www.cve.org/CVERecord?id=CVE-2026-102554)) and org.json 20251224 → 20260814
  ([CVE-2026-59171](https://www.cve.org/CVERecord?id=CVE-2026-59171))

### Changed
- Updated the parent `cpp-platform-maven-parent-pom` to 25.104.7-M1, which manages the Jakarta
  `com.sun.xml.ws:jaxws-maven-plugin` 4.0.5 ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749)) and updates
  `require-latest-versions-enforcer-rule` to 25.104.1, which compares versions on the same Java line
  ([PEG-3754](https://hmcts.atlassian.net/browse/PEG-3754))
- Updated the imported `cp-maven-common-bom` to 25.104.5, which also moves `com.sun.xml.bind:jaxb-impl` and `jaxb-core`
  to the Jakarta 4.0.6 ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749))
- `saaj-impl` 1.3.15 → 3.0.6: the managed 1.3.15 (javax SAAJ) overrode the Jakarta SAAJ that CXF 4 brings, so it was
  bundled in every WAR using CXF and broke wss4j SOAP signing/encryption in staging-enforcement
  ([CHD-3420](https://hmcts.atlassian.net/browse/CHD-3420), [PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749))
- `jaxws-rt` 2.3.4 → 4.0.5 and `streambuffer` 2.0.2 → 2.1.0, and `jakarta.xml.ws-api` 4.0.3 is now managed: the
  Jakarta XML Web Services 4 stack WildFly 40 needs, in place of the javax one
  ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749))

## [25.104.6] - 2026-11-06
### Changed
- Updated the imported `cp-maven-common-bom` (`framework-comon-bom.version`) to 25.104.4: Hibernate ORM 6.6.1.Final →
  7.3.2.Final, the version WildFly 40.0.1 ships

## [25.104.5] - 2026-10-28
### Security
- Updated the imported `cp-maven-common-bom` (`framework-comon-bom.version`) to 25.104.3: jackson 2.21.5 → 2.21.8
  ([CVE-2026-89425](https://www.cve.org/CVERecord?id=CVE-2026-89425), [CVE-2026-89407](https://www.cve.org/CVERecord?id=CVE-2026-89407),
  [CVE-2026-91777](https://www.cve.org/CVERecord?id=CVE-2026-91777), [CVE-2026-91776](https://www.cve.org/CVERecord?id=CVE-2026-91776),
  [CVE-2026-68497](https://www.cve.org/CVERecord?id=CVE-2026-68497), [CVE-2026-83557](https://www.cve.org/CVERecord?id=CVE-2026-83557),
  [CVE-2026-19032](https://www.cve.org/CVERecord?id=CVE-2026-19032))
- `jsoup` 1.21.2 → 1.23.2: [CVE-2026-75140](https://www.cve.org/CVERecord?id=CVE-2026-75140) (memory exhaustion
  through deeply nested namespace declarations), [CVE-2026-71497](https://www.cve.org/CVERecord?id=CVE-2026-71497)

## [25.104.4] - 2026-10-02
### Changed
- Updated the parent `parent-pom` to 25.104.5

### Removed
- This project's `.ci-hooks/fixup-versions` script. It edited a `cpp.common-bom.version` property that this pom does not declare, so every release ran `xmlstarlet` against a node that was not there. It has never had any effect. The hook machinery in `parent-pom` is unchanged and still used by `cpp-platform-libraries`.

## [25.104.3] - 2026-09-25
### Security
- Updated the imported `cp-maven-common-bom` (`framework-comon-bom.version`) to 25.104.2: postgresql 42.7.13
  ([CVE-2026-42198](https://www.cve.org/CVERecord?id=CVE-2026-42198), [CVE-2026-54291](https://www.cve.org/CVERecord?id=CVE-2026-54291)),
  micrometer 1.16.7 ([CVE-2026-40984](https://www.cve.org/CVERecord?id=CVE-2026-40984), [CVE-2026-40983](https://www.cve.org/CVERecord?id=CVE-2026-40983)),
  log4j 2.25.5 ([CVE-2026-49844](https://www.cve.org/CVERecord?id=CVE-2026-49844)), plexus-utils 3.6.2 ([CVE-2025-67030](https://www.cve.org/CVERecord?id=CVE-2025-67030))
- `netty-bom` 4.1.119.Final → 4.1.138.Final: 61 advisories including critical [CVE-2026-75595](https://www.cve.org/CVERecord?id=CVE-2026-75595) (SNI routing bypass)
- `httpcore5` / `httpcore5-h2` 5.3.6 → 5.4.4: [CVE-2026-54399](https://www.cve.org/CVERecord?id=CVE-2026-54399), [CVE-2026-54428](https://www.cve.org/CVERecord?id=CVE-2026-54428) (no fix on 5.3.x)
- Added `httpclient5` 5.6.4, the line built against httpcore5 5.4.x and the one `elasticsearch-rest5-client` 9.3.3 declares
- `azure-storage-blob` 12.27.0-beta.1 → 12.27.1 (GA), with `azure-core` 1.49.1 → 1.53.0 (blob 12.27.1 is built against azure-core 1.51.0)

### Removed
- Unused entries with known CVEs: `activemq-client` 5.16.8, `cxf-rt-frontend-jaxws` / `cxf-rt-transports-http-jetty` 3.4.4, `mongodb-driver` 3.0.2

### Changed
- Brought managed versions up to what the Java 25 contexts already pin, so those pins can be deleted:
  `lombok` 1.18.26 → 1.18.40 (1.18.26 fails on JDK 25), `jaxb-runtime` 2.3.1 → 4.0.6 (matches the jaxb-core/xjc 4.0.6
  already on Java 25 classpaths), `camunda` 7.17.0 → 7.24.0 (now also imported as `camunda-bom`), `aspectjrt` 1.7.3 → 1.9.6,
  `azure-identity` 1.13.0 → 1.14.0, `azure-functions-java-library` 3.1.0 → 3.3.0, `commons-compress` 1.26.0 → 1.27.1,
  `gson` 2.8.9 → 2.10.1, `greenmail` 1.6.5 → 2.1.0, `joda-time` 2.10 → 2.10.10
- Added entries for libraries contexts pin today: `mapstruct` / `mapstruct-processor` 1.6.3, `lombok-mapstruct-binding` 0.2.0,
  `HikariCP` 6.2.1, `aspectjweaver` 1.9.6, `poi` 5.4.1, `jsoup` 1.21.2

## [25.104.2] - 2026-09-15
### Changed
- Updated the parent `parent-pom` to 25.104.4, which ships `liquibase-postgres-compatibility` in the `liquibase-jar` profile (versioned from `framework-libraries-bom`) and adds the Shade `ServicesResourceTransformer` so the merged `META-INF/services` registrations survive shading.

## [25.104.1] - 2026-09-11
### Changed
- Updated the parent `parent-pom` to 25.104.2 to take the changes from it
- Updated the framework `maven-common-bom` to 25.104.1

## [25.104.0] - 2026-09-08
First official (non-milestone) release of the Java 25 / WildFly 40 / Jakarta EE 11 line,
consolidating milestones `25.104.0-M1` to `25.104.0-M5`.

### Changed
- Updated parent `cpp-platform-maven-parent-pom` (`parent-pom`) to the released `25.104.0` — Java 25 compiler source/target/release, `enforcer.java.version.range=[25,)`, Jakarta EE 11 properties, jacoco `0.8.14` (JDK 25 class files), maven-shade `3.6.0`, and the `buildnumber-maven-plugin` warning fix
- Updated the imported `cp-maven-common-bom` (`framework-comon-bom.version`) to the released `25.104.0` — Jakarta EE 11 API set, WildFly `40.0.0.Final`, Weld 6, RESTEasy 7, Hibernate ORM 6, Apache Artemis `2.54.0` under the new `org.apache.artemis` groupId, Jackson `2.21.5` (**CVE-2026-54515**) and the `org.junit:junit-bom` import
- **Elasticsearch upgraded `7.17.23` → `9.3.3`** (mirrors Java-17 DD-41592). Removed `org.elasticsearch.client:elasticsearch-rest-high-level-client` (deleted upstream after 7.17); added `org.elasticsearch.client:elasticsearch-rest-client` and `co.elastic.clients:elasticsearch-java` (the new 8/9 Java API Client). The final `9.3.3` aligns the managed client with the `9.3.3` image and `elasticsearch-eck` chart already in ACR for dev/validation ES; it is API-compatible, so no source changes were needed across `cpp-platform-libraries` or the ES contexts, and the full ES-context IT suites pass against a `9.3.3` client and server
- Pinned `org.apache.httpcomponents.core5:httpcore5` (+ `httpcore5-h2`) to `5.3.6` — `elasticsearch-rest-client` pins `httpcore5` to `5.2.1`, which conflicts with `httpclient5:5.5.x` (needs `5.3.x`) and throws `NoSuchMethodError DefaultHttpRequestWriterFactory.<init>(Http1Config)` on real ES HTTP calls (this only surfaces in ITs, not in embedded-ES unit tests)

## [17.104.0] - 2025-12-16
### Changed
- Enable gitleaks PR scan
- Enable repo public visibility

## [21.0.0-SNAPSHOT] - 2026-04-20
### Security
- Bumped `json-smart.version` from `2.4.9` to `2.5.2` — fixes CVE-2023-1370 (uncontrolled recursion / stack overflow DoS, CVSS 7.5)
- Bumped `apache.pdfbox.version` from `2.0.24` to `2.0.36` — fixes CVE-2022-27944 (infinite loop DoS on crafted PDF, fixed in 2.0.26) and subsequent 2.x patch CVEs; `pdfbox-tools` and `fontbox` updated in lockstep
- Bumped `poi.ooxml.version` from `5.2.2` to `5.4.1` — fixes CVE-2025-31672 (uncontrolled resource consumption on crafted Office files, affects < 5.4.0)
- Bumped `quartz.version` from `2.3.2` to `2.5.0` — fixes CVE-2023-39017 (code injection via JMS job data deserialization, CVSS 9.8)

## [21.0.0-SNAPSHOT] - 2026-04-14
### Changed
- Bumped version to `21.0.0-SNAPSHOT` for Java 21 / WildFly 34 migration
- Updated parent `cpp-platform-maven-parent-pom` to `21.0.0-SNAPSHOT`
- Updated imported `cp-framework-common-bom` to `21.0.0-SNAPSHOT`
- Removed obsolete `jboss-javaee-7.0` BOM import (conflicted with Jakarta EE 10)
- Replaced `javax:javaee-api` managed dependency with `jakarta.platform:jakarta.jakartaee-api:10.0.0`; retained `javax:javaee-api:8.0.1` entry for legacy backward compatibility
- `weld-core-version`: `1.1.8.Final` → `3.1.9.Final`
- `guava.version`: `32.1.3-jre` → `33.5.0-jre`
- `org.everit.json.schema.version`: `1.3.0` → `1.6.0`
- `mvel2.version`: `2.4.13.Final` → `2.5.2.Final`
- `jboss.resteasy.version`: `4.3.0.Final` → `6.2.15.Final`
- Added `com.github.tomakehurst:wiremock:2.35.2` managed dependency (new framework BOM moved to `org.wiremock:wiremock` 3.x; platform projects still use the 2.x groupId)

## [17.104.0-M2] - 2025-07-24
### Security
- Update Commons Fileupload version to **1.6.0** to fix **security vulnerability CVE-2025-48976**
  Detail: https://cwe.mitre.org/data/definitions/770.html
- Update activemq-client version to **5.16.7** to fix **security vulnerability CVE-2023-46604**
  Detail: https://cwe.mitre.org/data/definitions/502.html
- Update org.hsqldb version to **2.7.1** to fix **security vulnerability CVE-2022-41853**
  Detail: https://cwe.mitre.org/data/definitions/470.html
- Update Quartz-Scheduler version to **2.3.2** to fix **security vulnerability CVE-2019-13990**
  Detail: https://cwe.mitre.org/data/definitions/611.html
- Update ActiveMQ-Client version to **5.16.8** to fix **security vulnerability CVE-2025-27533**
  Detail: https://cwe.mitre.org/data/definitions/789.html
- Update elasticsearch version to **7.17.23** to fix **security vulnerability CVE-2024-23444**
  Detail: https://cwe.mitre.org/data/definitions/311.html
- Update elasticsearch version to **7.17.21** to fix **security vulnerability CVE-2024-43709**
  Detail: https://cwe.mitre.org/data/definitions/770.html
- Update json-smart version to **2.4.9** to fix **security vulnerability CVE-2023-1370**
  Detail: https://cwe.mitre.org/data/definitions/674.html
- Update gson to **2.8.9** to fix **security vulnerability CVE-2022-25647**
  Detail: https://cwe.mitre.org/data/definitions/502.html
- Update jberet-core to **2.2.1.Final** to fix **security vulnerability CVE-2024-1102**
  Detail: https://cwe.mitre.org/data/definitions/532
- Update commons.compress to **1.26.0** to fix **security vulnerability CVE-2024-26308**
  Detail: https://cwe.mitre.org/data/definitions/770.html
- Update drools-core to **7.69.0.Final** to fix **security vulnerability CVE-2022-1415**
  Detail: https://cwe.mitre.org/data/definitions/502.html
- Update commons-net to **3.9.0** to fix **security vulnerability CVE-2021-37533**
  Detail: https://cwe.mitre.org/data/definitions/20.html
- Update jetbrains.kotlin to **1.6.0** to fix **security vulnerability CVE-2022-24329**
  Detail: https://cwe.mitre.org/data/definitions/667.html
- Update xmlunit to **2.10.0** to fix **security vulnerability CVE-2024-31573**
  Detail: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-31573
- Update commons.beanutils version to **1.11.0** to fix **security vulnerability CVE-2025-48734**
  Detail: https://cwe.mitre.org/data/definitions/284.html
- Update resteasy version to **3.15.5.Final** to fix **security vulnerability CVE-2023-0482**
  Detail: https://cwe.mitre.org/data/definitions/378.html
- Update classgraph version to **4.8.112** to fix **security vulnerability CVE-2021-47621**
  Detail: https://cwe.mitre.org/data/definitions/611.html
- Update commons-lang version to **3.18.0** to fix **security vulnerability CVE-2025-48924**
  Detail: https://cwe.mitre.org/data/definitions/674.html

## [17.103.1] - 2025-07-13
### Changed
- Update maven-common-bom to 17.103.1 in order to:
  - Bumped h2.version to 2.3.232
  
## [17.103.0] - 2025-05-29
### Changed
- Update maven-common-bom to 17.103.0 in order to:
  - Add dependencies for Micometer Metrics 1.15.0

## [17.102.2] - 2025-03-28
### Changed
- Include netty-bom instead of individual netty library versions.

## [17.102.1] - 2025-03-17
### Changed
- Bump version to 17.102.x for next release
- Update maven-common-bom to 17.102.0 in order to:
  - Add dependency for commons-codec 1.17.2
  
## [17.102.0] - 2025-02-26
### Changed
- Removed dependency on commons.codec as the dependency has moved to and is imported from maven-common-bom
- Commons-codec upgraded to version 1.17.2

## [17.101.0] - 2025-01-10
### Added
- Add maven-sonar-plugin to pluginManagement (through maven-parent-pom)
- Add dependency for weld-junit5 1.2.2.Final
- Add dependency for org.owasp.encoder 1.2.3
- Add junit-jupiter-engine dependency
### Changed
- Update framework-comon-bom to 17.101.1
- Update parent-pom to 17.10.12
- Update postgresql.driver.version to 42.3.2 (through framework-common-bom/maven-parent-pom)
### Security
- Update commons.io to 2.18.0 to fix **security vulnerability CVE-2024-47554**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2024-47554 and https://cwe.mitre.org/data/definitions/400.html
- Update com.jayway.json-path to version 2.9.0 to fix **security vulnerability CWE-787**
  Detail: https://cwe.mitre.org/data/definitions/787.html

## [17.21.12] - 2024-10-21
### Changed
- service parent pom enforcer rule now checks for latest major and minor versions and ignores patch version (via cpp.platform.maven.parent-pom)

## [17.21.11] - 2024-08-02
### Changed
- Provide capability to configure jgitflow develop branch name through 'jgitflow.maven.developBranchName' property (via cpp.platform.maven.parent-pom)

## [17.21.10] - 2024-07-17
### Fixed
- Downgrade azure-storage-file-datalake to 12.10.1 to stop incompatible netty jars getting included in wars

## [17.21.9] - 2024-07-16
### Added
- Add enforcer rules to verify core domain and service parent pom are on latest release version (via cpp.platform.maven.parent-pom)

## [17.21.8] - 2024-07-16
### Changed
- Updated all azure libraries to latest versions
### Added
- Added azure-storage-blob 12.27.0-beta.1 as replacement for azure-storage
- Added azure-resourcemanager 2.40.0 as replacement for azure
### Removed 
- Removed azure-storage 
- Removed azure

## [17.21.6] - 2024-06-20
- Remove duplicate jgitflow maven plugin (through cpp.platform.maven.parent-pom)

## [17.21.5] - 2024-06-20
- Add sonar-maven-plugin plugin (through cpp.platform.maven.parent-pom)

## [17.21.4] - 2024-06-17
- Add jgitflow maven plugin (through cpp.platform.maven.parent-pom)
- Add docmosis dependency to dependency management

## [17.21.3] - 2023-11-28
### Added
- Added dependency on netty version 4.1.77.Final
- Added dependency on lettuce version 5.2.1.RELEASE
- Added dependency on commons-pool2 version 2.9.0
- Added dependency on fast-classpath-scanner version 2.0.8
- Added dependency on jboss.resteasy version 4.3.0.Final

## [17.21.2] - 2023-11-27
### Added
- Added dependency on javax.el-api version 3.0.0
- Added dependency on random-beans version 3.7.0
- Added dependency on generex version 1.0.2
- Added dependency on sardine version 5.7
### Changed
- Moved io.rest-assured:xml-path to framework common-bom
- Updated framework common-bom to 17.2.1
- Updated pdfbox from 2.0.11 to 2.0.24 and removed fontbox version and referred pdfbox to fontbox
- Update azure-core version from 1.9.0 to 1.16.0
### Removed
- Removed third-party boms in favour of defining them by contexts to avoid dependency version clash

## [17.21.1] - 2023-11-09
### Changed
Remove transformation anonymise dependencies as these will be managed by contexts 

## [17.21.0] - 2023-11-09
### Changed
- Centralise all generic library dependencies and versions into maven-common-bom
- This common bom now depends on and imports the GitHub common-bom
- Update framework common-bom to 17.2.0
### Added
- Added dependency on drools-mvel required by drools
### Changed 
- Update drools-mvel to version 2.4.13.Final
### Security
- Update org.json to version 20231013 to fix **security vulnerability CVE-2023-5072**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2023-5072
- Update plexus-codehaus to version 3.0.24 to fix **security vulnerability CVE-2022-4244**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2022-4244
- Update apache-tika to version 1.28.3 to fix **security vulnerability CVE-2022-30973**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2022-30973
- Update google-guava to version 32.0.0-jre to fix **security vulnerability CVE-2023-2976**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2023-2976
- Updated drools to 7.60.0.Final to fix **security vulnerability CVE-2021-41411**
  Detail: https://nvd.nist.gov/vuln/detail/cve-2021-41411

## [17.10.3] - 2023-08-02
### Changed
- Update to junit5
- Update surefire and failsafe plugin version to 3.1.2 (through parent-pom)
- Update wiremock-test-utils version

## [17.10.2] - 2023-07-06
### Changed
Fix jacoco coverage issue (by releasing 17.10.1 parent-pom)

## [17.0.1] - 2023-06-14
### Changed
- Updated Wiremock version to 2.27.2 to match the new version in the framework wiremock war
- Updated wiremock-test-utils to the latest java 17 framework version
- Updated commons.io to version 2.7 to match version in framework
### Added
- Added junit4-dataprovider dependency
- Added jaxws-api dependency

## [17.0.0] - 2023-05-23
### Changed
- Update to Java 17
- Updated JEE to JEE 8.0
- Updated libraries to Java 17:
  - Jayway JsonPath to 2.4.0
  - OpenEjb to 8.0.6
  - DeltaSpike to 1.9.4
- Upgrade mockito, hamcrest versions
- Update hibernate-types version to 2.20.0
- Update commons.lang to version 3.4
- Update deltaspike to version 1.9.6
- Update openejb to version 8.0.13
- Update plugins.jaxb2.version to 0.15.2
- Update jackson version to 2.12.7
- Update jboss-logging version to 3.5.0.Final
- Update slf4j/log4j bridge jar from slf4j-log4j12 to slf4j-reload4j
- Update hamcrest-optional to 2.0.0
- Update update to liquibase to 4.10.0
- Update update to log4j2 version 2.17.2
- Update update slf4j to 1.7.36
- Update restassured version to 4.4.0
- Update awaitility version to 4.1.0
- Update resteasy version to 3.15.1
- Update activiti version to 5.23.0
### Added
- Added byte-buddy as a replacement for cglib
- Added commons-text dependency
- Added org.apache.activemq:activemq-ra required for deltaspike repository tests
### Removed
- Remove dependencies on log4j 1.x.x
- Removed log4j-over-slf4j as it is now replaced by slf4j-reload4j
### Security
- Updated hibernate to version 5.4.24.Final
- Updated jackson.databind to version 2.12.7.1

## [8.0.3] - 2022-02-17
### Changed
- Bumped version to 8.0.3 to stop classes with erroneous releases

## [8.0.0] - 2022-02-17
### Changed
- Bumped version to 8.0.0 to match framework 8.x.x

## [7.3.0] - 2021-12-24
### Added
- ElasticSearch client upgrade to 7.16.2

## [7.2.1] - 2020-12-04
### Added
- Added to dependency management
  - saaj-impl version 1.3.15
  - jaxp-ri version 1.4.5

## [7.2.0] - 2020-11-13
### Added
- Added to dependency management
  - azure-core version 1.9.0
  - azure-data-appconfiguration version 1.1.6
  - azure-identity version 1.1.3
  - jackson-dataformat-xml 2.8.11

## [7.1.1] - 2020-10-16
### Changed
- Added junit4-dataprovider version 2.6 to dependency management at test scope

## [7.1.0] - 2020-10-15
### Changed
- Updated various library dependencies to fix security vulnerabilities:
  - junit:                4.12    ->   4.13.1      https://github.com/advisories/GHSA-269g-pwp5-87pp
  - commons.beanutils:    1.9.2   ->   1.9.4       https://github.com/advisories/GHSA-6phf-73q6-gh87
  - commons.guava:        19.0    ->   29.0-jre    https://github.com/advisories/GHSA-mvr2-9pj6-7w5j

## [7.0.5] 2020-10-05
###Added
- Upgraded h2.version to 1.4.196 to match the version in the framework-libraries common bom

## 7.0.4 2020-07-26
###Added
-Moved properties and dependencies used by activiti embedded rest to common-bom

### 7.0.2
- Bumped up Wiremock version to 1.5.8
- Introduced Elastic search version 7.4.0 and dependencies

### 7.0.0
- Bump up version to match framework 7.0.0

## [2.2.0] - 2019-05-01
### Changed
- Reverted Deltaspike to version 1.6.1, due to issues with 1.7.0 when testing

## [2.1.3] - 2019-02-12
- Added apache pdfbox

## [2.1.3] - 2019-02-05
- Upgrade Deltaspike to 1.7.0

## [2.1.2] - 2018-05-18
- Upgrade Jackson to 2.8.11 to fix Jackson security issues

## [2.1.0] - 2017-12-11
### Changed
- Removed File Service, Test Utils and Wiremock Test Utils dependencies.  These are now in the Service Parent POM and the Library Parent POM.

## [2.0.29] - 2017-10-26
### Changed
- Updated drools version to 6.5.0.Final

## [1.0.1] - 2017-06-23
### Changed
- Add hamcrest optional dependency
