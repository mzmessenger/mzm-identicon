# 本番リリース runbook

## 安全境界

この手順は、merge済みの正確なrelease SHAを、既存WorkerへVersion-onlyで昇格するためのものです。PR merge、Cloudflareへの昇格、稼働確認は別の証拠として扱います。

- `wrangler deploy`やroute/DNS変更を使わず、`scripts/deploy.ts` wrapperだけを実行します。
- wrapperは昇格前に対象Account、Worker Custom Domain、exposure、secret名を読み戻し、昇格後に同じ状態とactive Deploymentを再確認します。不一致や読取失敗時は停止します。
- Worker exposureは`GET /accounts/{account_id}/workers/workers/{worker_id}`で読み戻します。`result.name`が対象Workerと一致し、`result.subdomain`がobjectであることを確認します。`enabled`と`previews_enabled`の欠落/nullはfalseとして扱い、不正型やsubdomain object欠落は拒否します。旧`/workers/scripts/{name}/subdomain` endpointだけのread-backは採用しません。
- Version-only flowはZone Routes/DNSを読みませんし変更もしません。route/DNSを変更する必要がある場合は別の明示承認と手順が必要です。
- `CLOUDFLARE_ACCOUNT_ID`と`CLOUDFLARE_API_TOKEN`は承認済み1Password service accountから`op run`で解決します。値、`op://`実値、account ID、Version ID、deployログを公開・保存しないでください。
- production credentialをCI、install、test、lint、audit、dry-runへ渡さないでください。

## 1. Merge済みSHAを固定したclean release worktree

GitHubで対象PRの`merged`状態、merge SHA、passing checksをread-backしてから、`RELEASE_SHA`へそのexact 40-character merge SHAを設定します。default branchがさらに進んでいた場合は、勝手に別SHAへ切り替えず停止して再確認してください。以下の手順は同じshell sessionで実行し、別shellを開始しないでください。

```bash
set -Eeuo pipefail
cd "$(git rev-parse --show-toplevel)"
REPOSITORY_ROOT="$(pwd -P)"
RELEASE_SHA='<exact-40-character-merge-sha>'
[[ "$RELEASE_SHA" =~ ^[0-9a-f]{40}$ ]]
git fetch --no-tags origin master
test "$(git rev-parse origin/master)" = "$RELEASE_SHA"
RUN_ROOT="$(mktemp -d "${TMPDIR:-/tmp}/mzm-identicon-release.XXXXXX")"
WORKTREE="$RUN_ROOT/worktree"
BRANCH="verify/$RELEASE_SHA"
git worktree add -b "$BRANCH" "$WORKTREE" "$RELEASE_SHA"
cd "$WORKTREE"
test "$(git rev-parse HEAD)" = "$RELEASE_SHA"
test "$(git branch --show-current)" = "$BRANCH"
test -z "$(git status --porcelain --untracked-files=all)"
```

## 2. CI相当の検証

Node.js 24.xとrepositoryの`min-release-age=7`設定を使い、CI workflowと同じ順序で依存install/build/testを実行します。`test:deploy`はproduction credentialを使わないintegration dry-runです。

```bash
node --version
npm --version
npm ci
npm run build --if-present
npm test
npm run typecheck
npm run lint
npm run test:deploy
npm audit --json
./node_modules/.bin/prettier --check src scripts test vitest.config.ts wrangler.jsonc package.json package-lock.json tsconfig.json
git diff --check
```

全てpassし、`npm audit`の全severityが0であることを確認してください。失敗、未解決alert、lockfile差分、dirty tracked fileがあればdeployしません。

## 3. Credential-free dry-run

`deploy:dry-run`は設定生成とWrangler upload dry-runを検証しますが、Cloudflare APIを読みません。`MZM_IDENTICON_PREFLIGHT_WORKERS_DEV`と`MZM_IDENTICON_PREFLIGHT_PREVIEW_URLS`には、別途確認した意図するtargetの現在値だけを設定してください。両方が`false`と確認できない場合はdry-run/deployを停止します。

```bash
CLOUDFLARE_ACCOUNT_ID='op://<vault>/<item>/<field>' \
MZM_IDENTICON_PREFLIGHT_WORKERS_DEV=false \
MZM_IDENTICON_PREFLIGHT_PREVIEW_URLS=false \
op run -- sh -c 'exec npm run deploy:dry-run'
```

上の`op://`部分は説明用placeholderです。実際のvault/item/field名を公開文書へ記載しないでください。dry-run成功だけではproduction target stateの証明になりません。

## 4. Production Version-only昇格

cleanな`verify/<release>` worktree上でのみ実行します。production wrapper自身がupload前にCloudflare targetをread-backし、Worker名・Custom Domain・exposure・secret名・Accountの一致を確認します。昇格は明示Version IDを100%に固定し、active Deploymentをread-backしてから成功を返します。

```bash
CLOUDFLARE_ACCOUNT_ID='op://<vault>/<item>/<field>' \
CLOUDFLARE_API_TOKEN='op://<vault>/<item>/<field>' \
op run -- sh -c 'exec npm run deploy'
```

exit statusが0でも、wrapperのactive Deployment read-backが成功したことを確認します。credential、Account/Version ID、raw command logをPR本文や公開issueへ転記しません。

## 5. 公開endpointの稼働確認

wrapperのcontrol-plane read-back後、設定済みcustom-domain routeのroot endpointへcache-bypass GETを行います。release marker headerとbodyだけを比較し、host名・body・SHAそのものは出力しません。

```bash
RELEASE_SHA="$(git rev-parse HEAD)" node --input-type=module - <<'NODE'
import { readFileSync } from 'node:fs'
import { parseStrictJsonc } from './scripts/deploy.ts'

const releaseSha = process.env.RELEASE_SHA
if (!releaseSha || !/^[a-f0-9]{40}$/.test(releaseSha)) {
  throw new Error('RELEASE_SHA must be a full commit SHA')
}
const config = parseStrictJsonc(readFileSync('wrangler.jsonc', 'utf8'))
if (!config || typeof config !== 'object' || !Array.isArray(config.routes)) {
  throw new Error('wrangler.jsonc has no route list')
}
const customRoutes = config.routes.filter(
  (route) => route && typeof route === 'object' && !Array.isArray(route) && route.custom_domain === true
)
if (customRoutes.length !== 1) throw new Error('expected exactly one custom-domain route')
const hostname = customRoutes[0].pattern
if (typeof hostname !== 'string' || hostname.includes('*') || hostname.includes('/')) {
  throw new Error('custom-domain route is not an exact hostname')
}
const url = new URL('/', `https://${hostname}`)
url.searchParams.set('release-probe', String(Date.now()))
const response = await fetch(url, {
  cache: 'no-store',
  redirect: 'manual',
  signal: AbortSignal.timeout(10_000),
  headers: { 'cache-control': 'no-cache', pragma: 'no-cache' }
})
const body = await response.text()
const result = {
  status: response.status,
  contentType: response.headers.get('content-type'),
  releaseMarkerMatches: response.headers.get('x-mzm-identicon-release') === releaseSha,
  bodyMatches: body === 'identicon',
  redirected: response.redirected
}
console.log(JSON.stringify(result))
if (
  result.status !== 200 ||
  result.contentType !== 'text/plain; charset=utf-8' ||
  !result.releaseMarkerMatches ||
  !result.bodyMatches ||
  result.redirected
) process.exitCode = 1
NODE
```

Deploy successとlive HTTP successを別に記録します。HTTP status、Content-Type、release marker、bodyの期待値が揃わない場合は完了としません。

## 6. 一時worktreeのcleanup

成功とread-backを確認した後だけ、runbook自身が作成したrelease worktree/branchをcleanupします。検証失敗時は原因調査が終わるまで保持し、force cleanupしません。remote default branchが進んでいてもrelease SHAがそのancestorであることを再確認し、local branchは記録済みSHAとのcompare-and-deleteでのみ削除します。

```bash
cd "$REPOSITORY_ROOT"
test "$(git -C "$WORKTREE" rev-parse HEAD)" = "$RELEASE_SHA"
test "$(git -C "$WORKTREE" branch --show-current)" = "$BRANCH"
test -z "$(git -C "$WORKTREE" status --porcelain --untracked-files=all)"
git -C "$REPOSITORY_ROOT" fetch --no-tags origin master
git -C "$REPOSITORY_ROOT" merge-base --is-ancestor "$RELEASE_SHA" origin/master
git -C "$REPOSITORY_ROOT" worktree remove "$WORKTREE"
git -C "$REPOSITORY_ROOT" update-ref -d "refs/heads/$BRANCH" "$RELEASE_SHA"
rmdir "$RUN_ROOT"
```
