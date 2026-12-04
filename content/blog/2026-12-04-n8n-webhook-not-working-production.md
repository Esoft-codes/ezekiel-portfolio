---
title: n8n webhook not working in production? Fix it by status code
date: 2026-12-04
description: n8n webhook not working in production but fine in test? Read the status code the caller gets back, match it to the cause, and fix it in minutes.
tags: n8n, Integrations, Automation
---

If your n8n webhook is not working in production but runs fine when you click test, the cause is almost always one of three things: the app is still calling the **test URL** (`/webhook-test/`), the workflow is **not published**, or your self-hosted n8n is showing a **localhost address** that the outside world cannot reach. The fastest way to know which one you have is to look at what the caller gets back. A 404, a 403, a 200 with no execution and a timeout each point to a different fix.

Many of the n8n workflows I build start from a webhook: a voice agent posting a call summary, a CRM firing on a new lead, a WhatsApp provider forwarding a message. This is what I check when one goes quiet.

## n8n webhook not working in production: test URL vs production URL

Every Webhook node in n8n has two URLs, and they behave differently. From the [n8n Webhook node docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/common-issues/):

| | Test URL | Production URL |
|---|---|---|
| Path | `/webhook-test/...` | `/webhook/...` |
| When it listens | For 120 seconds after you click **Listen for test event** | From the moment you **publish** the workflow until you unpublish it |
| Where you see the data | On the canvas | Only in the **Executions** tab |

So "it works in test" only proves your workflow logic is fine. It tells you nothing about whether the live URL is registered and reachable. Older n8n versions and most forum answers call publishing "activating" the workflow with an Active toggle. Same idea: no published workflow, no production webhook.

The last row catches people too: the editor looks idle even when everything works, so check Executions before changing anything.

## Step 1: send one request by hand

Before you touch the workflow, call the production URL yourself with the same method and body your app sends. Copy the URL from the node (select **Production URL** at the top of the panel), then:

```bash
curl -i -X POST "https://your-n8n-domain.com/webhook/new-lead" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Lead","phone":"+2348000000000","source":"manual-test"}'
```

The `-i` flag prints the status code and headers. That status code is your diagnosis. Then open the Executions tab and see whether a run appeared.

## Step 2: match the response to the cause

This is the table I keep next to me. It covers what I see most often with n8n webhooks.

| What the caller gets | What it usually means | Fix |
|---|---|---|
| 404, "webhook is not registered" | Workflow not published, the app is calling `/webhook-test/`, the path has a typo, or the HTTP method does not match | Publish, recopy the production URL, check the method |
| Connection refused, DNS error or timeout, and the URL shows `localhost` or port `5678` | Self-hosted n8n behind a reverse proxy without a public webhook URL set | Set `N8N_WEBHOOK_URL` and proxy headers (step 4) |
| 401 | The node has Basic, Header or JWT auth and the caller is not sending it | Add the header in the calling app, or remove auth while testing |
| 403 | The caller's IP is outside the **IP(s) Allowlist**, or n8n sees your proxy's IP instead of the caller's | Fix the allowlist and set `N8N_PROXY_HOPS` |
| 200, but no new execution | The **Only Run If** option filtered the request out | Check the expression against the real payload |
| 524 on n8n Cloud | The workflow took longer than 100 seconds to respond | Respond immediately, do the slow work after |
| Execution appears but shows an error | The webhook works. The problem is a later node | Open the execution and find the red node |

If your hand-made curl request works and creates an execution, n8n is fine. The problem is in the calling app: wrong URL, wrong method, or missing headers. Compare its request to yours line by line.

## Step 3: fix the 404 "webhook is not registered"

This is the most common one, and it has four causes. Go through them in order.

1. **Publish the workflow.** Save first. Unsaved edits are not what the live URL runs.
2. **Recopy the production URL into the app.** Search the app's settings for `webhook-test`. If it is there, that is your bug. This happens a lot when you build fast: you paste the test URL into GoHighLevel, a Vapi assistant's server URL or a WhatsApp provider's webhook field to test, then forget to swap it.
3. **Check the HTTP method.** A Webhook node accepts one method by default. If it is set to GET and your form tool sends POST, you get a 404. If you need both, open the node **Settings** and turn on **Allow Multiple HTTP Methods**.
4. **Check for a path clash.** n8n only allows one webhook per path and method. If publishing complains the path is in use, an older copy of the workflow probably still has it. Unpublish the old one or change one path.

One habit that saves me here: I give every production webhook a readable custom path like `ghl-new-lead` or `vapi-end-of-call`, instead of the random ID. When I audit a client's apps later, I can see at a glance which URL belongs to which workflow. Do not delete and recreate the Webhook node to "reset" it. A new node gets a new random path, and every app pointing at the old one breaks again.

## Step 4: fix the localhost URL on self-hosted n8n

If the URL in the node starts with `http://localhost:5678` or an internal IP, no outside service can reach it. n8n builds that URL from its own host and port, which is wrong when a reverse proxy (Nginx, Caddy, Traefik or a hosting panel) exposes it on port 443.

The fix from the [n8n reverse proxy guide](https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/):

```bash
N8N_WEBHOOK_URL=https://n8n.yourdomain.com/
N8N_PROXY_HOPS=1
```

Then make sure your last proxy passes the `X-Forwarded-For`, `X-Forwarded-Host` and `X-Forwarded-Proto` headers. Restart n8n, reopen the node and confirm both URLs now show your public domain.

On older versions the variable is `WEBHOOK_URL`. The docs say `N8N_WEBHOOK_URL` is available from n8n 2.30.0 and `WEBHOOK_URL` is deprecated from 2.35.0, so check your version before you copy a forum answer. `N8N_PROXY_HOPS` also fixes the 403 problem where your IP allowlist sees the proxy's address instead of the real caller's.

## Step 5: fix the silent ones (200 with no run, and timeouts)

These are the worst, because the calling app thinks everything went well.

**200 with no execution.** The **Only Run If** option runs an expression on the incoming request, and requests that do not match get a 200 with no execution. Check the expression against the real payload in an old execution. The field you expect at `body.type` may actually be at `body.message.type`.

**Timeouts and retries.** On n8n Cloud, a webhook that does not respond within 100 seconds fails with a 524. Even below that, many senders give up early and retry, which can leave you with duplicate leads or double WhatsApp replies. My default for any webhook that kicks off AI calls or several API steps:

1. Set **Respond** to **Immediately**, so the sender gets its 200 straight away.
2. Do the slow work (AI, CRM updates, messages) after that.
3. If the caller needs a result, use a **Respond to Webhook** node early in the flow with a short answer, or n8n's two-webhook pattern: one starts the job, a second one is polled for the result.

If you set Respond to **Using 'Respond to Webhook' Node**, make sure every branch actually reaches one, or the caller may not get the answer it expects.

## Common mistakes

- **Testing only from the editor.** Click test, it works, ship it. Always send one real request to the production URL and check Executions before you hand it over.
- **Assuming your latest edit is live.** Depending on your n8n version, saved changes may not go live until you publish again. Check which version is running.
- **Leaving the test URL in one of five apps.** On agency builds the same workflow is often called from several places. Keep a short list of every app and field where each production URL is pasted.
- **No alert on failure.** Add an error workflow that messages you on Slack, email or WhatsApp. A webhook that carries leads or bookings should never fail quietly.
- **Rebuilding everything at once.** Change one thing, resend the curl request, check Executions, repeat.

## Webhook launch checklist

I run this before any webhook workflow goes live for a client:

```text
[ ] Workflow saved and published
[ ] Production URL (/webhook/) pasted in every calling app, no /webhook-test/ anywhere
[ ] Readable custom path, method matches the sender
[ ] Public domain in the URL, not localhost (self-hosted)
[ ] Auth header or IP allowlist set, and tested from the real sender
[ ] Respond setting matches the flow (Immediately for slow workflows)
[ ] One real request sent and visible in Executions
[ ] Error workflow sends an alert on failure
```

## Next step

Send one curl request to your production URL, read the status code, and use the table above. Once you know which row you are in, the fix is usually quick.

Webhooks are the glue in most of what I build. The [Vapi and Make.com receptionist build](/blog/build-ai-receptionist-vapi-make/) and the [GoHighLevel missed call text back setup](/blog/gohighlevel-missed-call-text-back/) both depend on them, and my [CRM lead management project](/work/crm-lead-management/) shows how leads move between tools once the plumbing is solid.

If you want this built or fixed for your business, [tell me about it](/#contact).
