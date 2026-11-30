# Notices for Eclipse Ditto Benchmark Tool

This content is produced and maintained by the Eclipse Ditto project.

* Project home: https://eclipse.dev/ditto
* Project page: https://projects.eclipse.org/projects/iot.ditto

# Trademarks

* Eclipse Ditto and the Eclipse Ditto project logo are trademarks of the Eclipse Foundation.
* Eclipse and the Eclipse logo are registered trademarks of The Eclipse Foundation.

# Copyright

All content is the property of the respective authors or their employers.
For more information regarding authorship of content, please consult the
listed source code repository logs.

# Declared Project Licenses

This program and the accompanying materials are made available under the terms
of the Eclipse Public License 2.0 which is available at https://www.eclipse.org/legal/epl-2.0/.

SPDX-License-Identifier: EPL-2.0

# Source Code

* https://github.com/eclipse-ditto/ditto-benchmark-tool

# Third-party Content

This project depends on the following third-party npm packages at runtime. They
are not part of the source code repository, but are installed from the npm
registry (and included in the container image built from this repository):

| Package                                     | Version    | License  |
|---------------------------------------------|------------|----------|
| @eclipse-ditto/ditto-javascript-client-node | 3.9.0-M1.1 | EPL-2.0  |
| artillery                                   | 2.0.30     | MPL-2.0  |
| defu                                        | 6.1.5      | MIT      |
| kafkajs                                     | 2.2.4      | MIT      |
| yaml                                        | 2.8.3      | ISC      |

These packages pull in further transitive dependencies under their own licenses;
the exact versions are pinned in [package-lock.json](artillery-test/package-lock.json).

The container image is based on the official `node` Docker image (Node.js, MIT,
on Alpine Linux). The Kubernetes manifests in [kubernetes/](kubernetes/) reference
the `jordimartin/mmock` (Monster Mock, MIT) and `busybox` images, which are pulled
from Docker Hub at deployment time and are not distributed with this project.

# Cryptography

Content may contain encryption software. The country in which you are currently
may have restrictions on the import, possession, and use, and/or re-export to
another country, of encryption software. BEFORE using any encryption software,
please check the country's laws, regulations and policies concerning the import,
possession, or use, and re-export of encryption software, to see if this is
permitted.
