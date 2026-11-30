# Copyright (c) 2026 Contributors to the Eclipse Foundation
#
# See the NOTICE file(s) distributed with this work for additional
# information regarding copyright ownership.
#   
# This program and the accompanying materials are made available under the
# terms of the Eclipse Public License 2.0 which is available at
# http://www.eclipse.org/legal/epl-2.0
#
# SPDX-License-Identifier: EPL-2.0

FROM node:24-alpine AS base

WORKDIR /app


# Build from the repository root (the build context must contain LICENSE and NOTICE.md):
#   docker build -t artillery-test:0.0.1 -f artillery-test/Dockerfile .
FROM base AS build
# Copy package files
COPY artillery-test/package*.json ./

# Copy source files and tsconfig
COPY artillery-test/*.ts artillery-test/tsconfig.json ./
COPY artillery-test/config/ ./config/
COPY artillery-test/channels/ ./channels/
COPY artillery-test/scenarios/ ./scenarios/

# Install build dependencies
RUN npm ci && \
    npm cache verify

RUN npm run build


FROM node:24-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=docker \
    CONFIG_PATH=/app/config.yml

COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/package*.json ./

COPY --from=build /app/dist ./dist

# Legal documentation: the license and notice files must ship with every distribution
COPY LICENSE NOTICE.md ./

# for test results json file
RUN mkdir -p /results

# Run artillery test
CMD ["npm", "run", "test:dist"]
