# Supported Software Composition Analysis (SCA) frameworks and languages

Path: Cortex Cloud Application Security > Code Security > Code Security scanners > Software Composition Analysis (SCA ) scanners > Supported Software Composition Analysis (SCA) frameworks and languages
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/code-security-scanners/software-composition-analysis-sca-scanners/supported-software-composition-analysis-sca-frameworks-and-languages
Products: cortex-cloud, appsec
Summary: SCA scan types supported for each language.
## Supported SCA scan types by language

The following table details the specific Software Composition Analysis (SCA) scan types supported for each language in Cortex Cloud.

**JavaScript**
- Vulnerabilities: Yes
- Operational Risk: Yes
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: Yes

**Python**
- Vulnerabilities: Yes
- Operational Risk: Yes
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: Yes

**Go**
- Vulnerabilities: Yes
- Operational Risk: Yes
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: Yes

**Java**
- Vulnerabilities: Yes
- Operational Risk: Yes
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: Yes

**Kotlin**
- Vulnerabilities: Yes
- Operational Risk: Yes
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: Yes

**Ruby**
- Vulnerabilities: Yes
- Operational Risk: No
- License Detection: No
- Transitive Dependencies: Yes
- Root Fix Detection: No

**.NET (C#)**
- Vulnerabilities: Yes
- Operational Risk: Yes
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: Yes

**PHP**
- Vulnerabilities: Yes
- Operational Risk: No
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: No

**Rust**
- Vulnerabilities: Yes
- Operational Risk: Yes
- License Detection: Yes
- Transitive Dependencies: Yes
- Root Fix Detection: Yes

## SCA language support matrix

The following table provides a high-level overview of Cortex Cloud SCA's language support, mapping out the specific package managers, manifest files, and framework versions supported for each language.

| Language | Package Managers | Manifest Files | Supported Versions |
| --- | --- | --- | --- |
| JavaScript | npm | package.json |  |
package-lock.json
                                                              | Lockfile v1, v2, v3                                                                                       |
| yarn       | package.json
yarn.lock
               | Yarn v1, v2, v3, v4                                                                                      |                                                                                                           |
| Python     | pip
uv
                               | requirements.txt
Pipfile
Pipfile.lock
pyproject.toml
uv.lock
              | Python v3.9 and above                                                                                     |
| GO         | Go                                                | go.mod
go.sum
Gopkg.lock
                                                              | Go v1.11 and above                                                                                        |
| Java       | Maven                                             | pom.xml                                                                                                  | Maven v3.x and v4.x                                                                                       |
| Gradle     | build.gradle
settings.gradle
         | Gradle v4.x through v9.x                                                                                 |                                                                                                           |
| Kotlin     | Maven                                             | pom.xml                                                                                                  | Maven v3.x and v4.x                                                                                       |
| Gradle     | build.gradle.kts
settings.gradle.kts
 | Gradle v4.x through v9.x                                                                                 |                                                                                                           |
| Ruby       | —                                                 | Gemfile
Gemfile.lock
gemspec
                                                          | Ruby v2.5.x through v3.4.x                                                                                |
| .NET       | —                                                 | .csproj
packages.config
project.assets.json
packages.lock.json
paket.lock
 | .NET v5.0 through v10.0
.NET Framework v4.6 through v4.8.x
.NET Core v2.0 through v3.x
 |
| PHP        | Composer                                          | composer.json
composer.lock
                                                                 | PHP v8.3 and above                                                                                        |
| Rust       | Cargo                                             | Cargo.toml
Cargo.lock
                                                                       | Any version of Rust                                                                                       |
