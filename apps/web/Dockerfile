# syntax=docker/dockerfile:1
FROM oven/bun:1.4.5-alpine AS base
WORKDIR /app

FROM base AS prepare
RUN bun add -g turbo@2.11.14
COPY . .
RUN turbo prune web --docker

FROM base AS builder
ARG APP_VERSION=unknown
ENV NEXT_PUBLIC_APP_VERSION=${APP_VERSION}
COPY --from=prepare /app/out/json/ .
RUN --mount=type=cache,target=/root/.bun/install/cache \
    bun install --frozen-lockfile
COPY --from=prepare /app/out/full/ .
RUN bunx turbo build

FROM base AS runner
ENV NODE_ENV=production
RUN addgroup --system --gid 1001 bunx
RUN adduser --system --uid 1001 nextjs
USER nextjs

COPY --from=builder --chown=nextjs:bunx /app/apps/web/.next/standalone ./
COPY --from=builder --chown=nextjs:bunx /app/apps/web/.next/static ./apps/web/.next/static
COPY --from=builder --chown=nextjs:bunx /app/apps/web/public ./apps/web/public

CMD ["bun", "apps/web/server.js"]
