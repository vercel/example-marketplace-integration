# Example Marketplace Integration

Welcome to the Example Marketplace Integration. This repository contains a reference implementation for a Vercel Marketplace Integration.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fvercel%2Fexample-marketplace-integration&env=INTEGRATION_CLIENT_ID,INTEGRATION_CLIENT_SECRET,CRON_SECRET&envDescription=Integration%20credentials%20from%20the%20Vercel%20Integrations%20Console&envLink=https%3A%2F%2Fvercel.com%2Fdocs%2Fintegrations%2Fcreate-integration)

## Getting Started

1. Clone the code to your machine

```sh
$ git clone git@github.com:vercel/example-marketplace-integration.git example-marketplace-integration
Cloning into 'example-marketplace-integration'...
remote: Enumerating objects: 318, done.
remote: Counting objects: 100% (81/81), done.
remote: Compressing objects: 100% (57/57), done.
remote: Total 318 (delta 29), reused 53 (delta 15), pack-reused 237
Receiving objects: 100% (318/318), 120.25 KiB | 552.00 KiB/s, done.
Resolving deltas: 100% (120/120), done.
```

2. Deploy the example Marketplace integration to your Vercel team.

```sh
$ cd example-marketplace-integration
$ vc link
Vercel CLI 33.5.5
? Set up “~/src/example-marketplace-integration”? [Y/n] y
? Which scope should contain your project? My Team
? Link to existing project? [y/N] n
? What’s your project’s name? example-marketplace-integration
? In which directory is your code located? ./
Local settings detected in vercel.json:
Auto-detected Project Settings (Next.js):
- Build Command: next build
- Development Command: next dev --port $PORT
- Install Command: `yarn install`, `pnpm install`, `npm install`, or `bun install`
- Output Directory: Next.js default
? Want to modify these settings? [y/N] n
✅  Linked to my-team-name/example-marketplace-integration (created .vercel)
```

3. Add your `INTEGRATION_CLIENT_ID` and `INTEGRATION_CLIENT_SECRET` to your Vercel project. You can find these values on your Integration in the [Integrations Console](https://vercel.com/dashboard/integrations/console). If you do not have an existing Vercel integration, [please create one](https://vercel.com/docs/integrations/create-integration#creating-an-integration).

```sh
$ vercel env add INTEGRATION_CLIENT_ID
Vercel CLI 33.5.5
? What’s the value of INTEGRATION_CLIENT_ID? my-client-id
? Add INTEGRATION_CLIENT_ID to which Environments (select multiple)? Production, Preview, Development
✅  Added Environment Variable INTEGRATION_CLIENT_ID to Project example-marketplace-integration [234ms]
$ vercel env add INTEGRATION_CLIENT_SECRET
Vercel CLI 33.5.5
? What’s the value of INTEGRATION_CLIENT_SECRET? my-secret
? Add INTEGRATION_CLIENT_SECRET to which Environments (select multiple)? Production, Preview, Development
✅  Added Environment Variable INTEGRATION_CLIENT_SECRET to Project example-marketplace-integration [211ms]
```

4. Secure cron jobs with `CRON_SECRET`

```sh
$ vercel env add CRON_SECRET
Vercel CLI 41.6.2
? What’s the value of CRON_SECRET? my-cron-secret
? Add CRON_SECRET to which Environments (select multiple)? Production, Preview,Development
✅  Added Environment Variable CRON_SECRET to Project example-marketplace-integration [103ms]
```

See [Securing cron jobs](https://vercel.com/docs/cron-jobs/manage-cron-jobs#securing-cron-jobs) for more information.

5. On your Vercel project, visit the Storage tab (Vercel Dashboard > (Your Project) > Storage tab) and create a new Upstash Redis database. You should be prompted to connect your new store to your project, if not, connect it manually. Once connected, you should see the `KV_URL`, `KV_REST_API_URL`, `KV_REST_API_TOKEN`, `KV_REST_API_READ_ONLY_TOKEN` environment variables in your project. This database is used to store state for your example marketplace integration.

![](/docs/assets/storage-upstash-redis.png)

6. Return to your Vercel Integration in the [Integrations Console](https://vercel.com/dashboard/integrations/console) and update the Marketplace Integration Settings (near the bottom of the page).

- Set the "Base URL" to your deployed project's URL e.g. https://example-marketplace-integration.vercel.app
- Set the "Redirect Login URL" to your deployed projects URL with the path `/callback` e.g. https://example-marketplace-integration.vercel.app/callback
- Click the "Update" button at the bottom to save your changes.

7. In the same Marketplace Integration Settings, create a product for your Vercel Integration using the "Create Product" button. A "product" maps to your own products you want to sell on Vercel. Depending on the product type (e.g. storage), the Vercel dashboard will understand how to interact with your product.

- Fill out relevant metadata for your product like product name and logo.

8. If you created a "storage" product type, you should be able to:

- Create a database for your product in the Storage tab via the "Create Store" button.
- View and manage your new database for your product.;
- When you've created a database, you should be able to click the "Open in <Product Name>" button on the store detail page to open the database on your integration's dashboard.

## Import Existing Resources

The [Import existing resources flow](https://vercel.com/docs/integrations/create-integration/marketplace-flows#import-existing-resources-flow)
lets a user bring a resource that already exists on the provider's platform
into their Vercel installation instead of provisioning a new one. To try it,
set the **Import Resource URL** in the Integrations Console to
`https://<your-host>/import`. Native marketplace installations also need
importing enabled by Vercel.

```
Vercel ──GET /import?installation_id&product_id&state&return──▶ app/import/route.ts
                                                                  │ validate, store pending import (12h)
                                                                  ▼
                                     /import/<id>  sign in to the provider account, pick a resource
                                                                  │
               PUT /v1/installations/<id>/resources/<resourceId>  │ ownership: "linked", status, secrets
Vercel ◀──────────────────────────────────────────────────────────┤ (must complete before redirecting)
                                                                  │
Vercel ◀──302 return?installation_id&resource_id&state────────────┘
```

| Step | Where |
| --- | --- |
| Import Resource URL handler. Requires `installation_id`, `state`, and `return`; `product_id` is optional. Refuses a `return` that is not `https://vercel.com` or a subdomain, and installations this integration does not hold. | [`app/import/route.ts`](app/import/route.ts), [`lib/partner/resource-import.ts`](lib/partner/resource-import.ts) |
| Authenticating the user against the provider's own accounts and selecting a resource. When Vercel sends no `product_id`, the user enters the product slug. | [`app/import/[importId]/page.tsx`](app/import/[importId]/page.tsx), [`lib/partner/provider-accounts.ts`](lib/partner/provider-accounts.ts) |
| Registering the resource with `ownership: "linked"`, its secrets, and no Vercel billing plan, then redirecting to `return` with the original `state` and the selected resource ID. | `completeResourceImport` in [`lib/partner/resource-import.ts`](lib/partner/resource-import.ts) |

The provider platform is simulated. Signing in with any email address creates
an account with two seeded resources, and the selection page can create more.
A real integration would use its existing login here. Before importing, the
page shows the Vercel team the resource will be linked to. That matters because
the Import Resource call shares the resource's credentials with that team
before Vercel validates `state`.

Linked resources:

- Return `ownership: "linked"` from Get Resource. When Vercel syncs after a
  `resource.updated` event, it copies ownership from that response, and
  leaving it out resets the resource to owned.
- Are left out of billing data and invoices (`isBilledThroughVercel` in
  [`lib/partner/index.ts`](lib/partner/index.ts)), and cannot be transferred.
- Are disconnected by Vercel on removal without a call to Delete Resource.

Tests: [`lib/partner/resource-import.test.ts`](lib/partner/resource-import.test.ts).

## Platform Organizations

When Vercel sends parent organization context, the example integration stores the parent account and installation relationship on child installations and resources. Child dashboards show the received parent context, while parent dashboards show a count and compact list of child installations with resource counts.

The integration records requests whose parent claims are missing or disagree with the stored child relationship. Child plan listings return only the plan selected on the parent installation, and resource provisioning enforces that selection. Every installation submits its own manual invoices. Parent installation invoices include aggregate lines for the current number of child installations and child resources.

Child parent relations resolve to one of three states: no parent, resolved, or invalid. A relation is invalid when it has no parent installation ID or when the referenced parent record is missing. Invalid relations still fail closed—plan listings are empty and provisioning-shaped writes are refused—but the refusal is a structured `parent_relation_unavailable` error instead of an unhandled failure, each invalid reason is counted separately, and the installation dashboard shows the relation state and refusal counts.

## Marketplace Resource Tokens (OIDC)

A customer's Vercel deployment can mint a short-lived, resource-scoped OIDC token
for one of our resources and present it to us instead of a long-lived secret. The
token is Vercel-signed, expires in 300s, and names the resource it is good for —
so nothing durable has to sit in the customer's environment variables.

The customer side of this demo lives in
[`vercel/vercel-marketplace-oidc-client-demo`](https://github.com/vercel/vercel-marketplace-oidc-client-demo).

### The two hops

```
customer deployment ──1── POST api.vercel.com/v1/integrations/marketplace/resources/<store id>/token[?role=<role>]
                     │         Authorization: Bearer $VERCEL_OIDC_TOKEN
                     │     → { token, tokenType, expiresIn: 300, expiresAt }
                     │
                     └──2── POST <this integration>/oidc/resource-token
                               Authorization: Bearer <minted resource token>
                           → { accepted: true, identity: { … }, checks: [ … ], claims: { … } }
```

Hop 1 is Vercel's; we never see the deployment's own OIDC token. Hop 2 is ours:
[`app/oidc/resource-token/route.ts`](app/oidc/resource-token/route.ts) stands in
for this integration's data plane, taking the token exactly the way a database
would take a password. `GET` on the same path returns the issuer, JWKS URL, and
claim guide.

### What we verify

[`lib/vercel/resource-token.ts`](lib/vercel/resource-token.ts) does the checking.
One Vercel key signs resource tokens for **every** integration, so a valid
signature proves nothing about who the token was minted for — isolation comes
entirely from three claim checks:

| Claim      | Check                                                          |
| ---------- | -------------------------------------------------------------- |
| `iss`      | pinned to `https://integrations.vercel.com/$INTEGRATION_CLIENT_ID` |
| `aud`      | must be an installation this integration holds, not uninstalled |
| `resource` | must name a resource **under that installation**                |

`sub` is the role the deployment minted for, or our resource id when the
resource defines no roles; when it defines roles, `sub` must be one of them.
`project`, `deployment`, and `act.sub` (the deployment identity that asked Vercel
to mint) do not gate access — they are the audit trail, and are recorded and
displayed.

`INTEGRATION_CLIENT_ID` is already our integration id — it is what Vercel puts in
`aud` on SSO tokens — so the issuer needs no new configuration. Set
`VERCEL_INTEGRATIONS_ISSUER_BASE` only to point verification at a non-production
Vercel.

### Custom claims

We decide what else a token carries, per resource, with `customClaims`:

```json
{
  "roles": ["readonly", "readwrite"],
  "defaultRole": "readwrite",
  "claimRules": [
    { "claims": { "database": "acme-production", "scope": "read" } },
    { "when": { "role": ["readwrite"] }, "claims": { "scope": "read write" } },
    {
      "when": { "role": ["readwrite"], "environment": ["production"] },
      "claims": { "scope": "read write ddl" }
    },
    {
      "when": { "environment": ["preview", "development"] },
      "claims": { "branch": "preview" }
    }
  ]
}
```

Rules resolve in order at mint time and shallow-merge, later wins; `null`
removes a claim. A deployment picks a role with `?role=` on the mint call, else
it gets `defaultRole`, and the role becomes `sub`. `iss`, `act`, `iat`, `nbf`,
and `exp` are Vercel's and cannot be set.

Claims reach Vercel two ways:

| Scope | How | Here |
| --- | --- | --- |
| Resource | `customClaims` on the provision response, on `PUT /v1/installations/:id/resources/:id` (import), or on `PATCH /v1/installations/:id/resources/:id` | Every provisioned resource starts with [`lib/partner/resource-claims.ts`](lib/partner/resource-claims.ts). **Dashboard → resource → Resource Token Claims** edits and PATCHes them. |
| Deployment | A `resource-claims` outcome when succeeding a deployment action, `PATCH /v1/deployments/:id/integrations/:icfg/resources/:id/actions/:action` | **Dashboard → Webhook Events → Succeed with resource claims** on a `deployment.integration.action.start` event sets `branch` and `commit` from the deployment's git source. Its rules apply after the resource's. |

The deployment path needs a deployment action declared on the product in the
Integrations Console, and a minting token that carries `deployment_id` — the
rules are looked up by the deployment that mints. Only succeeded actions count.

The verifier checks `sub` against the roles we stored for the resource, and
`/oidc/resource-token` returns everything beyond the default claims as
`identity.grants` — what a real data plane would authorize against.

### Seeing it

Presented tokens — accepted and rejected — are logged to Redis and rendered at
**Dashboard → Resource Tokens** with each claim, each check and its outcome, and
the raw JWT. Persisting the token is a demo affordance; a real integration would
keep the claims and drop the credential.

`lib/vercel/resource-token.test.ts` signs tokens with a real RSA key the same way
`api-integrations` does and runs them through the real verification path, so the
claim contract is covered without a deployment. It is the partner-side mirror of
`packages/util-integrations/src/marketplace/resource-token-signature.test.ts` in
`vercel/api`.

### Prerequisites for a live end-to-end run

Minting is gated, and both gates are Vercel-internal:

1. `resourceTokenMintEnabled: true` in the integration's admin settings
   (backoffice → `update-integration-admin-settings`).
2. The `marketplace-resource-token-mint-team` flag enabled for the customer's team.

With either off, hop 1 returns `404` by design — a stealth 404, so rollout state
does not leak. The resource must also be connected to the calling project in the
environment the deployment is running in.

## Resource Credential Types

Each resource declares which credentials it accepts: `static` for its
long-lived secret (`TOP_SECRET`), `oidc` for resource tokens. Vercel mints
resource tokens only for resources that accept `oidc`; otherwise the mint call
returns `409 resource_oidc_not_enabled`. A resource without `credentialTypes`
resolves to the integration's default on Vercel's side, and here it keeps
both, as before.

| Flow | Vercel sends | Here |
| --- | --- | --- |
| Provision | `credentialTypes` on `POST /v1/installations/:id/resources`, when the user picked one of the integration's `allowed.create` sets | Stored on the resource. Without `static`, the response has no secrets. |
| Change | `credentialTypes` on `POST .../resources/:id/secrets/rotate`, an `allowed.update` end state | The change is recorded as pending. Secrets are rotated to the target: new ones with `static`, none without. Then `PATCH /v1/installations/:id/resources/:id` with the same `credentialTypes` confirms it. |
| Backfill | Nothing | `PATCH` sets `credentialTypes` on a resource that has none. |

**Dashboard → resource → Credential Types** shows what the resource accepts and
the latest requested change, and has two controls:

- **When Vercel requests a change**: *Rotate, then confirm* (the default),
  *Rotate, leave pending* so you can see Vercel block other changes until
  confirmation, or *Reject with 400* so Vercel restores the previous state.
- **Send to Vercel**: `PATCH`es the selected credential types. Use it to confirm
  a held change, backfill an unset resource, or confirm that Vercel rejects
  anything else.

Rotation completes after a 5–10s delay, or right away with `?sync=1`. This demo
confirms as soon as the rotation is done. A real provider would wait until the
old secrets expire (`delayOldSecretsExpirationHours`) before confirming a change
that drops `static`. Regular rotations, and **Rotate Credentials**, are refused
for resources without `static`. `/oidc/resource-token` rejects tokens for
resources that accept only `static`.

### Prerequisites

All gates are Vercel-internal and build on the resource token gates above:

1. `resourceCredentialTypes` on the integration (its Marketplace OIDC page in
   admin), for example:

   ```json
   {
     "allowed": {
       "create": [["static", "oidc"], ["oidc"]],
       "update": [{ "start": ["static", "oidc"], "end": ["oidc"] }]
     },
     "default": ["static", "oidc"]
   }
   ```

2. Creating resources with `credentialTypes` needs
   `marketplace-resource-token-new-create-team` for the team.
3. Changing them needs `supportsSecretsRotationRequest` and
   `marketplace-resource-token-migration-team` for the team.

### Getting started snippets and guides per credential type

A resource that uses OIDC tokens shouldn't be told to copy `TOP_SECRET` into
its environment. Each Quickstart snippet and each framework guide on a product
can be limited with **Show For** to the resources whose credential types match:

| Show For | `credentialTypes` set |
| --- | --- |
| OIDC tokens only | `["oidc"]` |
| OIDC tokens and long-lived secrets | `["static", "oidc"]` |
| Long-lived secrets only | `["static"]` |

All three are checked by default, which leaves `credentialTypes` off the item
so it shows for every resource. Otherwise the item stores the checked sets, for
example `"credentialTypes": [["oidc"], ["static", "oidc"]]` on an entry of the
product's `snippets` or `guides`, and shows only for a resource whose credential
types equal one of them.

A resource's credential types are its own `credentialTypes`, else the
integration's default, else `["static", "oidc"]`. Vercel drops `oidc` when it
can't mint resource tokens for the resource: minting has to be on for the
integration and the team. So a `["static", "oidc"]` resource on a team without
minting counts as long-lived secrets only. Each kind of resource can show up to
8 snippets. This is product configuration, so it lives in the Integrations
Console, not in this server.

To try it, open the product in the
[Integrations Console](https://vercel.com/dashboard/integrations/console) and
add these under **Snippets**:

1. **Name** `Node.js`, **Language** `ts`, **Show For** *OIDC tokens only* and
   *OIDC tokens and long-lived secrets*. Replace `<alias>` with the product's
   integration token alias (Integrations Console → product → **Integration
   Token Aliases**), or with a resource ID, and `<host>` with this deployment's
   host:

   ```ts
   import { getIntegrationToken } from "@vercel/integrations";

   const token = await getIntegrationToken("<alias>");
   const res = await fetch("https://<host>/oidc/resource-token", {
     method: "POST",
     headers: { Authorization: `Bearer ${token}` },
   });
   ```

2. **Name** `Node.js`, **Language** `ts`, **Show For** *Long-lived secrets
   only*:

   ```ts
   const secret = {{process.env.TOP_SECRET}};
   ```

3. **Name** `Migrate`, **Language** `md`, **Show For** *OIDC tokens and
   long-lived secrets*:

   ```md
   Switch your app to OIDC tokens. Then rotate this resource's secrets and
   choose Change to OIDC tokens to retire TOP_SECRET.
   ```

Then, with the [prerequisites](#prerequisites) in place:

1. Create a resource with `["oidc"]`. Its **Getting Started** tab shows the
   first snippet.
2. Create a resource with `["static", "oidc"]`. With the default above, a
   resource without its own credential types counts. It shows the first and
   third snippets.
3. Create a resource with `["static"]`, or use **Dashboard → resource →
   Credential Types → Send to Vercel** to backfill an unset resource with
   `["static"]`. It shows the second snippet, with **Show secret** for
   `TOP_SECRET`.
4. Turn `marketplace-resource-token-mint-team` off for the team. The
   `["static", "oidc"]` resources now show the second snippet, and the
   `["oidc"]` ones show neither.

Guides work the same way: add frameworks with the same title under **Guides**,
each with its own **Show For**.

## Disabled Billing Plans

A provider can keep a resource off some plans, for example blocking a downgrade
while the resource still uses features of its current plan, and tell the user
why.

| Flow | Here |
| --- | --- |
| List plans | `GET /v1/installations/:id/resources/:id/plans` returns each restricted plan with `disabled: true` and, when set, `disabledReason`. Vercel shows the reason on the disabled plan. The resource's current plan is never disabled. |
| Change plan | `PATCH /v1/installations/:id/resources/:id` with a restricted `billingPlanId` returns `409 conflict` with the reason as `error.user.message`, which Vercel shows to the user. |

**Dashboard → resource → Plan Restrictions** picks the plans to disable for that
resource, each with an optional reason. Leave the reason empty to see a plan
disabled without one.

Vercel caches a resource's plans for up to 10 minutes, so a new restriction may
not show in the plan picker right away. Choosing a plan that was restricted after
the picker loaded is a quick way to see the `409` message.

## Short-lived installation access tokens

This first rollout uses the OAuth client-credentials grant ([RFC 6749 §4.4](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.4)) with the integration client secret. Public-key assertions and Vercel KMS signing will be added later; do not enable `accessTokenMustUseJwks` for this version of the example.

By default, installation API calls use the stored installation access token. The short-lived token implementation is enabled only when `SHORT_TERM_TOKENS` is exactly `"true"`; an unset variable or any other value keeps the legacy behavior.

1. Set `SHORT_TERM_TOKENS=true` in the example's server environment and redeploy. Keep `INTEGRATION_CLIENT_ID` and `INTEGRATION_CLIENT_SECRET` configured server-only.
2. Make a request for an existing installation. The example exchanges `client_id`, `client_secret`, and `installation_id` at `https://api.vercel.com/v2/oauth/access_token` with `grant_type=client_credentials`.
3. Verify token acquisition and renewal, then enable short-lived access tokens in the integration console. Existing permanent tokens will stop working within one hour. Keep `SHORT_TERM_TOKENS=true` after cutover.

When enabled, tokens are cached separately per integration and installation in Redis and renewed 60–90 seconds early, with concurrent requests sharing an exchange within a process. Exchange failures are surfaced without falling back to the installation's original credential. Existing webhook verification continues using the client secret. Authorization-code exchange accepts the new `expires_in` response and optional `user_id` field; subsequent installation API calls use client credentials when `SHORT_TERM_TOKENS=true`. `/login/oauth/token` is not required.

The provider's local uninstall marker does not end Vercel's billing-finalization window. When short-lived tokens are enabled, final invoices, refunds, and finalization calls continue through the same token helper; Vercel validates the installation lifecycle on exchange and API access, and renewal failures remain errors.

Run `pnpm test` and `pnpm typecheck` to validate the example. A staging rollout should exercise installation, API access, renewal, and API access after the original permanent-token cutoff.
