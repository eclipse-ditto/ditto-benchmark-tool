# Contributing to Eclipse Ditto Benchmark Tool

Thanks for your interest in this project.

## Project description

The Eclipse Ditto Benchmark Tool runs load tests against an [Eclipse Ditto](https://eclipse.dev/ditto)
installation to measure the performance of its main features (reading, searching and modifying things,
and live messages) over HTTP, WebSocket and Kafka. It is based on [Artillery](https://www.artillery.io)
and is part of the Eclipse Ditto project.

* https://projects.eclipse.org/projects/iot.ditto
* Documentation: [README.md](README.md)

## Terms of Use

This repository is subject to the Terms of Use of the Eclipse Foundation

* https://www.eclipse.org/legal/termsofuse.php

## Developer resources

* Source code: https://github.com/eclipse-ditto/ditto-benchmark-tool
* Issues: https://github.com/eclipse-ditto/ditto-benchmark-tool/issues
* Eclipse Ditto developer resources: https://projects.eclipse.org/projects/iot.ditto/developer

### Setting up the development environment

You need Node.js 22.13 or newer (required by Artillery) and npm. Building the container image needs Docker.

```shell
git clone https://github.com/eclipse-ditto/ditto-benchmark-tool.git
cd ditto-benchmark-tool/artillery-test
npm ci      # or: PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 npm ci
npm run build
```

Artillery depends on Playwright, which downloads Chromium during installation. The benchmark does not
use a browser, so set `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1` to skip that download, e.g. when Playwright
does not support Chromium on your platform.

Running a load test also needs a Ditto installation, a Kafka cluster and an MMock instance,
see [README.md](README.md) for the prerequisites, the configuration and how to run the tool.

### Checks to run before opening a pull request

```shell
cd artillery-test
npm run build    # TypeScript compilation
cd ..
docker build -t artillery-test:0.0.1 -f artillery-test/Dockerfile .
```

If you change a scenario, a channel or the setup and cleanup of test data, run a short load test
against a Ditto installation as well.

## Project License

This program and the accompanying materials are made available under the terms of the
Eclipse Public License 2.0 which is available at https://www.eclipse.org/legal/epl-2.0.

SPDX-License-Identifier: EPL-2.0

Contributions are received under the terms of the project licence.

Every new file must start with the license header used in this repository:

```
Copyright (c) <year> Contributors to the Eclipse Foundation

See the NOTICE file(s) distributed with this work for additional
information regarding copyright ownership.

This program and the accompanying materials are made available under the
terms of the Eclipse Public License 2.0 which is available at
http://www.eclipse.org/legal/epl-2.0

SPDX-License-Identifier: EPL-2.0
```

`<year>` is the year the file is created.

## Making your changes

* For new features and larger changes, create a GitHub issue first so the approach can be discussed
  before much work goes into it. Small bugfixes and maintenance changes can go straight to a pull request.
* Fork the repository, create a branch, and make your changes.
* Make sure the checks above pass.
* Open a pull request against `main`. Mark it as draft until it is ready for review.
* Before merging, a pull request needs at least one approval after a code review.

The general rules of the Eclipse Ditto project apply, see
[Ditto's contribution guide](https://github.com/eclipse-ditto/ditto/blob/master/CONTRIBUTING.md).

### Generative AI

If you use generative AI tools for a contribution, follow the
[Eclipse Foundation guidelines](https://www.eclipse.org/projects/handbook/#genai) and mark the
commits with an [`Assisted-by:` trailer](https://www.eclipse.org/projects/handbook/#genai-assisted-by),
e.g. `Assisted-by: [Provider] [Model-Family] ([Version/ID])`.

## Eclipse Foundation Development Process

This Eclipse Foundation open project is governed by the Eclipse Foundation
Development Process and operates under the terms of the Eclipse IP Policy.

* https://eclipse.org/projects/dev_process
* https://www.eclipse.org/org/documents/Eclipse_IP_Policy.pdf

## Eclipse Contributor Agreement

In order to be able to contribute to Eclipse Foundation projects you must
electronically sign the Eclipse Contributor Agreement (ECA).

* https://www.eclipse.org/legal/ECA.php

The ECA provides the Eclipse Foundation with a permanent record that you agree
that each of your contributions will comply with the commitments documented in
the Developer Certificate of Origin (DCO). Having an ECA on file associated with
the email address matching the "Author" field of your contribution's Git commits
fulfils the DCO's requirement that you sign-off on your contributions.

For more information, please see the Eclipse Committer Handbook:
https://www.eclipse.org/projects/handbook/#resources-commit

## Contact

* Chat: https://gitter.im/eclipse/ditto
* Mailing list: https://accounts.eclipse.org/mailing-list/ditto-dev
* GitHub issues: https://github.com/eclipse-ditto/ditto-benchmark-tool/issues
