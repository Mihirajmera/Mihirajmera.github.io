---
title: "One line turns your AI gateway into a prompt archive, and nothing empties it"
description: "LiteLLM keeps prompts out of its database by default. But some features need them stored, so teams switch store_prompts_in_spend_logs on. The retention limit that would clear them out is off by default. Here is what gets kept, where else prompts go, and the four settings an auditor should ask about."
kind: note
research: true
status: review
tags: [AI gateways, LiteLLM, Data retention, Configuration review]
evidence:
  hash: ai-gateway-audit
  label: "ai-gateway-audit: the GWA-03 check and the insecure and hardened example configs"
  url: https://github.com/Mihirajmera/ai-gateway-audit/blob/main/ai_gateway_audit/checks.py
figures:
  - {n: "1 line", label: "store_prompts_in_spend_logs: true puts every prompt and response in the gateway database", tone: red}
  - {n: "null", label: "the default retention period for spend logs: cleanup is disabled", tone: amber}
  - {n: "~10×", label: "how much bigger the logs get with prompts stored, per LiteLLM's sizing guide", tone: amber}
diagram:
  type: flow
  caption: "where prompts end up in a LiteLLM gateway, and the setting that controls each"
  steps:
    - {id: GWA-03, label: Spend logs, sub: "store_prompts_in_spend_logs: request and response on every row", test: high when on, state: fail}
    - {id: RETAIN, label: Retention, sub: "maximum_spend_logs_retention_period defaults to null", test: kept indefinitely, state: fail}
    - {id: REDACT, label: Redaction, sub: "masks token-shaped secrets, not personal data", test: partial, state: warn}
    - {id: GWA-03, label: Callbacks, sub: "Langfuse, S3: full messages unless turn_off_message_logging", test: medium when unset, state: warn}
tools: [ai-gateway-audit]
image: /assets/img/posts/one-line-turns-your-ai-gateway-into-a-prompt-archive.png
---

An AI gateway sees every prompt your company sends to a model: the customer email pasted in for a summary, the contract sent for review, the support ticket with a home address in it. I've written about [why that makes the gateway a crown jewel](/blog/the-ai-gateway-is-a-crown-jewel/) and [the 30-line diff that hardens one](/blog/the-30-line-diff-that-hardens-an-ai-gateway/). This post is about one line in that diff, because it's the one teams switch back on.

{% include figures.html items=page.figures %}

## The setting

In LiteLLM, `store_prompts_in_spend_logs` [defaults to false](https://docs.litellm.ai/docs/proxy/config_settings). Turn it on and the full request and response are written to the gateway's database on every spend-log row, next to the key, user, team and cost.

[ai-gateway-audit](https://github.com/Mihirajmera/ai-gateway-audit) reports it as high:

```
GWA-03  high  store_prompts_in_spend_logs is on: every prompt and response is
              written to the gateway database, next to the spend records.
```

The default is safe. The problem is that there are good reasons to change it:

- The **Logs page** in the admin UI only shows request and response content when it's on.
- The **Responses API's session management**, where a request continues an earlier one with `previous_response_id`, [rebuilds the conversation from stored content](https://docs.litellm.ai/docs/response_api). Without it, the client has to resend earlier turns.
- Debugging a bad answer is much easier when you can see the prompt.

So someone turns it on for a real need, and from then on the gateway's database holds a copy of everything.

## Nothing empties it by default

LiteLLM can delete old spend logs. The setting is `maximum_spend_logs_retention_period`, and its documented default is `null`: [cleanup disabled](https://docs.litellm.ai/docs/proxy/config_settings). Unless someone sets it, every stored prompt stays in the database for as long as the database exists.

Turning the setting off later stops new prompts from being written. It doesn't delete the ones already there.

LiteLLM's [database sizing guide](https://docs.litellm.ai/docs/proxy/db_sizing) puts a number on the cost: storing prompts can make the logs roughly 10 times larger. That growth is also the clearest sign that it was ever turned on.

## The redaction is narrower than it sounds

Since v1.110.0, `redact_tokens_in_spend_logs` is on by default. It [masks known token-shaped secrets](https://docs.litellm.ai/docs/proxy/token_redaction_spend_logs) (API keys and the like) in stored content. That's useful, and it's not data minimization. A customer's name, a diagnosis or an account number isn't shaped like a token, and it's stored as written.

## The second path: logging callbacks

The database isn't the only place prompts go. If the gateway sends logs to Langfuse, S3 or another observability tool, the full messages go with them unless `turn_off_message_logging` is true. With it set, [callbacks still get request metadata](https://docs.litellm.ai/docs/proxy/logging), like spend, but not message content.

ai-gateway-audit reports that as medium, and leaves out callbacks that only carry metrics, such as Prometheus:

```
GWA-03  medium  Prompts and responses are sent to langfuse because
                turn_off_message_logging is not set.
```

This one is easy to miss in a review, because the data leaves the gateway. The retention question becomes the observability vendor's retention, under the vendor's access controls.

## If you need prompts stored

Sometimes you do. Then make it a decision with limits rather than a default nobody revisits:

```yaml
general_settings:
  store_prompts_in_spend_logs: true
  maximum_spend_logs_retention_period: "30d"   # pick a number your retention schedule can defend

litellm_settings:
  turn_off_message_logging: true               # callbacks get metadata, not content
```

Two more options narrow it further. A key or team can [opt out](https://docs.litellm.ai/docs/proxy/ui_logs) with `store_prompts_in_spend_logs: false` in its metadata, so the integration that handles health or HR data never stores content even when others do. And `disable_requester_ip_address_logging` keeps caller IPs out of new rows.

## What to ask in a review

1. **Is `store_prompts_in_spend_logs` on?** If yes, who decided, and for which feature?
2. **What is `maximum_spend_logs_retention_period`?** If it's unset, stored prompts are kept forever. Does that match the retention schedule for the data people paste in?
3. **Which logging callbacks receive message content?** For each one: where is it stored, for how long, and who can read it there?
4. **Which keys or teams handle sensitive data, and have they opted out?**

ai-gateway-audit maps GWA-03 to controls you already test: information retention (NIST 800-53 SI-12), keeping sensitive content out of audit records (AU-3(3)) and protecting confidential information (SOC 2 C1.1).

One limit of my own tool: ai-gateway-audit flags the setting, but it doesn't yet check whether a retention period is set when prompts are stored. That's question 2, and for now it's a manual check.

## Try it

```bash
pip install ai-gateway-audit
ai-gateway-audit demo
```

The insecure example has `store_prompts_in_spend_logs: true` and a Langfuse callback with message logging on. The hardened one has both off.
