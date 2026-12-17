<!--
SPDX-License-Identifier: Apache-2.0

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Apache Grails Micronaut

We are looking for a end user of grails-micronaut to help with maintenance.  Please reach out on https://lists.apache.org/list.html?dev@grails.apache.org

[![CI](https://github.com/apache/grails-micronaut/actions/workflows/gradle.yml/badge.svg?branch=8.1.x)](https://github.com/apache/grails-micronaut/actions/workflows/gradle.yml)

This repository contains the Grails Micronaut plugin, its Micronaut-specific BOMs, and focused integration examples.

The build consumes the released Grails artifacts named by `grailsVersion` in `gradle.properties`. This repository's own version stays at `projectVersion` in that file until its release tag. Only the four artifacts owned by this repository are built locally:

- `org.apache.grails:grails-micronaut`
- `org.apache.grails:grails-micronaut-bom`
- `org.apache.grails:grails-hibernate5-micronaut-bom`
- `org.apache.grails:grails-hibernate7-micronaut-bom`

## Requirements

- JDK 25
- The included Gradle wrapper

## Build

```shell
./gradlew build
```

See [the Micronaut integration guide](docs/micronaut.adoc) for consumer configuration.

## Versioning

The Apache Grails versioning scheme is defined in [RELEASE.md](RELEASE.md#versioning).

## Performing a Release

See [RELEASE.md](RELEASE.md). Reproducible-build checks live under `etc/bin/`
(`test-reproducible-builds.sh` and the Liberica 25 verification container).

## Licensing

Apache Grails Micronaut is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
