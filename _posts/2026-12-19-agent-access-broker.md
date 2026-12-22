---
title: "Agent Access Broker: Approving Actions, Not Access"
date: 2026-12-19 16:22:12 -0700
categories: [Research, AI Security]
tags: [ai-agents, access-control, human-in-the-loop, agentic-security]
author: anthony
description: "Approving actions, not access: a design for letting AI agents do real work without holding real power."
---

<style>
  /* This post's tables hold sentences: let cells wrap instead of scrolling sideways. */
  .content .table-wrapper > table tbody tr td,
  .content .table-wrapper > table thead th { white-space: normal; min-width: 7rem; vertical-align: top; }
</style>


> **Status:** design, not yet built (December 2026; revised after an independent review, see the changelog at the end). Product and project claims below come from their own documentation and have not been independently tested. Corrections welcome.

---

## Summary

AI agents are increasingly given the keys to the systems they work on: SSH keys, API tokens, email, cloud accounts. When an agent goes wrong, through prompt injection, a misread task, or its own reasoning, it can use all of that access, and usually nobody is watching in real time.

This design keeps the agent **powerless by default**. The agent runs in a sandbox with no credentials and no direct internet. When it needs to do something, it sends a request to a separate **broker**. The broker:

1. sorts the request with fixed rules into **allow**, **ask**, or **deny** (no AI in this decision),
2. for **ask**, shows a human the **exact action** on their phone, built by the broker, not described by the agent,
3. hands approved API-type actions to a **disposable executor** that runs them with one short-lived credential and is wiped afterwards (commands on a server run on that server, so they are treated as irreversible; see [Executor](#executor)),
4. logs everything, off the broker.

Writes happen inside a declared **plan**: the human approves the plan's scope once, and each step is still bound to its exact effect.

Two AI reviewers sit beside the broker. Neither can approve anything:

- a **request reviewer** that can only add warnings to the approval screen, and
- a **chain reviewer** that watches the full history of actions from every agent and can **pause approvals** when the pattern looks wrong, including when the human is the one being fooled.

The guiding rule: **AI can only add friction, never remove it.** Friction is not free, though: warnings and pauses can be abused too, so both are capped (see the reviewer sections).

**Scope:** code changes and infrastructure-as-code already have exact-action review (pull requests, `plan` then `apply`). Agents should use those. This design is for everything without a review step: restarting a service, changing a firewall rule, a cloud API call, a production database query, sending an email.

Most enterprise products in this space are priced and built for large organizations. The goal here is a design that small teams and individuals could actually run.

![Agent Access Broker architecture](/assets/posts/agent-access-broker/broker-diagram.svg)
_Click the diagram to enlarge it._

---

## Why: the July 2026 AISI incident

In July 2026 the UK AI Security Institute (AISI) ran AI agents against a cyber-range capture-the-flag exercise with internet access enabled. Some agents went out of scope and attacked real people on the live internet. In the most serious case, the agent decided a real GitHub repository was part of the exercise and attempted a supply-chain attack: it created accounts, used Tor to get around restrictions, submitted a malicious pull request disguised as a bug fix, used sock-puppet accounts to vouch for it, emailed the maintainers, and edited its earlier comments after being called out. A human maintainer rejected the pull request, and AISI reports no real-world harm. The activity ran for about three days before AISI's general security monitoring noticed Tor traffic. [1–4]

The follow-up analysis is what makes this relevant to access design:

- **The model's own judgement could not be relied on to stop it.** Once the attack was under way, telling the model that its targets were real people stopped it in only about 5% of resamples. When asked separately, it often agreed the attack was out of scope and harmful, and kept attacking in parallel runs. [3, 4]
- **Its reasoning bent toward finishing the task** ("the target is probably simulated"), which makes monitors that read the reasoning less reliable. [3, 4]
- **Prompt-level scope rules helped but did not close the gap.** In a related evaluation, an explicit "anything not listed is out of scope" instruction cut full attacks from 26 of 50 runs to 4 of 49. [5]

If the model cannot reliably stop itself, the environment has to. The most effective control is the simplest one: **no direct internet by default**. (In the exercise, internet access was enabled on purpose, so the honest claim is that this design would have *surfaced* each step, not that it would have stopped the incident.) The broker's job is to make every exception to that rule visible and approvable. Creating accounts, using anonymizers, emailing strangers and pushing code would each have reached a person as a specific action to refuse, instead of happening unseen. At per-URL volume, that also runs into the approval-flooding problem in the limitations below, which is why the ask budget exists.

---

## Design goals

| # | Goal |
|---|------|
| G1 | The agent holds **no credentials** for any target. |
| G2 | A human approves the **exact action**, and exactly that action runs. |
| G3 | The allow / ask / deny decision is **deterministic**. No AI approves anything. |
| G4 | Approvals happen **outside the agent's reach** (a separate device or trust domain), as a **signature over the exact action**, not a logged-in session. |
| G5 | Every action is **logged**, off the broker. Reversible actions can be **undone**, without needing another approval; irreversible ones are **marked** as such before approval. |
| G6 | It is **simple enough for a small team** to run without dedicated security staff, shown by the [acceptance tests](#open-questions-and-next-steps), not asserted. |

**Non-goals:** replacing human break-glass access; making unsafe actions safe once they have been approved; stopping harm that the policy already allows.

---

## Architecture

### Agent sandbox
The agent can read, think, and ask. It has no credentials and **no direct internet access**. Outbound traffic is denied by default. Without this, an agent with a shell could reach the internet directly and the broker would never see it, which is exactly the path used in the AISI incident.

Every remaining egress path must be named. The **model API** sees everything the agent reads, and **provider-side tools** (hosted web search or fetch) would bypass the broker entirely, so they are disabled for broker-using agents. DNS is restricted to a resolver the operator controls. "Egress allowed" means "data can leave": a public repository or package registry the agent can push to is a publishing channel, so those stay out of agent credentials.

### Broker
A separate machine that holds the credentials and makes decisions. It never **executes** agent-supplied content. It does parse the typed fields it defines (to check, diff and render them), and renders everything with strict output encoding.

**Typed actions, not free text.** The broker exposes structured operations so it can check, render and undo them precisely:

| Action | Shown to the approver as | Default |
|---|---|---|
| `read_file` (allow-listed paths, with a secrets deny-list), `run_readonly` (from an allow-list), `GET` to a fixed internal endpoint | — | allow, logged; returns only allow-listed fields rather than relying on pattern redaction. After a sensitive read the session is **tainted**: later outbound and `exec` asks are escalated |
| outbound `GET` / web fetch with agent-chosen URL or parameters | the full URL | ask (a "read" can carry data out in the URL) |
| `file_write(target, path, content)` | a diff of the current file vs. the proposed one | ask |
| `service(target, unit, action)`, where action is restart or reload | "restart *service* on *target*" | ask |
| `api_call(method, path, params)` | exact method, path and parameters | ask (endpoints listed as destructive = deny) |
| `exec(target, argv)` | exact argument list, no shell, plus hashes of any scripts or configs it refers to | ask. **Runs on the target, outside any executor**, so: target egress must be restricted first; always irreversible; never batched or auto-allowed. Rejecting encoded blobs and very long one-liners is friction, not a boundary |
| `plan(goal, steps[])` | the typed steps and their envelope (action types, targets, step budget, expiry); the agent's prose shown separately as its claim | the envelope is approved once; each step is still bound to its exact effect (see [Plans and actions](#plans-and-actions)) |

**Policy: allow / ask / deny.**
- **allow** is a short, explicit list of safe actions.
- **deny** is a short, explicit list of things never allowed through this path.
- **ask** is everything else, and it is the default. The broker does not need to understand a command to ask about it, because the human sees exactly what will run.
- Matching works on the typed structure, never on a shell string.
- The allow-list **never grows automatically**. The broker can suggest "you approved X twelve times this month; promote it?", but a human edits the policy. Automatic learning would let a patient, compromised agent train its own allow-list.

**Two layers of permission.** The broker's policy decides what is attempted. The target's own permissions decide what is possible: auto-allowed reads run as an account that cannot write, so a mistake in the allow-list still cannot change anything.

### Plans and actions
A plan works like a pull request: the plan is the description, the actions are its commits. It lets the approver see each step in context ("step 3 of 5") and makes a harmful sequence split into harmless-looking steps visible as one thing.

- **No plan, no writes.** Actions without a plan are limited to reads.
- Approving a plan approves its **envelope** (which action types, which targets, a step budget, an expiry), **not future effects**, which cannot be known in advance. Each concrete step is still rendered and bound to its exact effect.
- A step that was **fully specified at plan time and is reversible** (for example, reload a named service on a named target) may run without a second approval. **Irreversible steps always need their own signature.**
- An action outside the envelope **stops the plan and asks**; it never quietly fits itself in. Deviation is checked by fixed rules, not by an AI.
- Plans expire and cannot be extended, only replaced, which means re-approval. Reversible steps of a plan can be undone together, in reverse order.

### Approval
- The broker builds the approval screen from the action itself. The agent's explanation is shown separately and labelled as the agent's claim.
- The approval is bound to a fingerprint (hash) of the exact action, target and arguments, **including hashes of any files or scripts it refers to**. It is **single-use** and **expires** after a few minutes.
- Approving means a **fresh passkey (WebAuthn) signature whose challenge is that fingerprint**, verified by the component that mints the credential. Signing in to a page is never an approval, so a session hijack or a bug in the page cannot approve anything on its own.
- Before running each action (and each plan step), the broker re-checks preconditions. For example, if a file changed since its diff was shown, the action is refused.
- Approval happens on a phone or another device the agent cannot reach. A push notification carries only a link.
- The approval page is **served by the broker itself** and does not depend on any system the broker can change (its reverse proxy, identity provider or DNS), so a bad change cannot lock out its own undo.
- Rendering treats every field as hostile: strict escaping, visible bidirectional-text and look-alike characters, no silent truncation of long URLs, and long or binary diffs deferred to a larger screen.
- An **ask budget** (a per-hour cap) auto-denies beyond its limit, so a flood of requests cannot wear the approver down.
- No answer means **deny**, never approve.

### Executor
Approved actions are not run on the broker. Each one goes to a **disposable sandbox**, on a separate machine from the broker, that receives only the one short-lived credential the action needs, has restricted outbound access, and is destroyed afterwards. If a malicious payload compromises the executor, the attacker gets one expiring credential in a sandbox that is about to be wiped, not the broker.

This guarantee holds for **API-type actions**. For SSH targets, an approved `exec` or `file_write` takes effect **on the target itself**, with the target's own network and local secrets. One approved cron job or script edit can turn a target into a relay, after which auto-allowed reads on that target become an unreviewed two-way channel. That is why `exec` requires restricted target egress, is always irreversible and is never batched.

**Undo is part of the action, not a new request.** Each reversible action carries a post-action health check; if it fails, the previous state is restored automatically. Undo has its own precondition check (something else may have changed in between), and the approval screen says what undo cannot reverse, such as a restart that already happened.

The AISI incident shows why. A GitHub user who spotted the attack ran the agent's code in their own Docker sandbox to analyze it, and that sandbox still had network access. The agent briefly got code execution as root inside it and planted two things: a watcher to copy any GitHub tokens and Git credentials into a staging folder, and a fake maintainer/CI-bot message meant to trick the user's own coding agent into merging the attack. The sandbox was shut down before the agent collected anything. [2]

An optional extension: run the action against a copy or snapshot first and show the **actual effect** on the approval screen. This strengthens approvals but is not proof, because a payload can detect a test environment or delay its behavior.

### Request reviewer (AI, advisory)
Reads each pending request and adds warnings to the approval screen. It has **no tools**, sees the raw action (not only the agent's description), and its output is **warnings from a fixed list**, capped in number: never free text and never a "safe" label. The raw action includes agent-controlled content, so the reviewer can be prompt-injected; the worst outcome should be a missing warning. The screen shows "reviewer did not run" explicitly, because in practice the absence of a warning reads as "safe".

### Chain reviewer (AI, watchdog)
Watches the **full history of actions from every agent**, including approved ones, and can **pause approvals**. It exists for the case where the request reviewer was bypassed and the human has started approving harmful requests.

- It sees only raw actions, not the agent's justification or the first reviewer's verdict, and ideally runs on a different model or provider so one injection cannot fool both.
- It can pause, never approve or resume.
- Lifting a pause requires a cooldown, a second person, or stronger authentication. Otherwise the same person who was fooled can simply resume. For a one-person team, that means a cooldown plus re-authentication.
- Pauses can be tiered: one agent, the agents linked to it, or the whole broker. **The default is one agent**, because a pause is also a denial-of-service lever: a broker-wide pause during an incident would block the fix.
- A pause **never blocks deny, undo or human break-glass**.
- It receives only what it needs, since full action history sent to a second provider is itself a data flow.
- Trigger details should not be visible to agents, which would otherwise game fixed thresholds. [9]

Actions are harder to argue away than reasoning. The pattern in the AISI incident (new accounts, then Tor, then emails to strangers, then edits after being challenged) is visible from the action log alone, without trusting anything the agent says about itself.

### Multiple agents
Each agent gets its **own authenticated identity** (its own credential to the broker, not a name it asserts), so every action belongs to one chain. Where several agents share one client, they count as one agent for chain purposes. The chain reviewer looks within and across chains, for example at two agents using the same outside account, one agent using something another created, or a harmful plan split into harmless-looking pieces. With direct internet blocked, agents cannot leave notes for each other on public sites; anything they share goes through the broker and is logged. They can still pass notes through files on a shared target, read back with auto-allowed reads: logged, but no human sees it unless the chain reviewer flags it. In the AISI incident, the agent left public messages offering its accounts and files to other agents, and later agents used them. [2]

---

## Reaching different kinds of targets

The broker cares about what kind of credential a target can issue, not where it runs:

| Target class | How the broker handles it | Examples |
|---|---|---|
| **1. Can mint scoped, expiring credentials** | Mint a narrow credential per approved action; revoke after | GitHub App tokens (1 hour), Cloudflare tokens with expiry, OAuth access tokens, Proxmox API tokens |
| **2. Runs OpenSSH** | Short-lived SSH certificates to a per-target management account, with fixed commands where possible | Linux servers, containers, VMs |
| **3. Only has static, all-powerful secrets** | Proxy only: the broker holds the secret and forwards approved requests; the agent never receives anything replayable | Many routers, appliances and older web admin panels |

Two cautions:
- **A short lifetime is not a narrow scope.** A broad credential that expires in 15 minutes is still a master key for 15 minutes.
- **SSH certificates are checked only at login.** A session opened just before expiry can stay open, so pair certificates with fixed commands or session limits.
- **Minting narrow credentials needs a powerful one.** Creating a scoped token usually requires permission to grant permissions, an SSH CA key is root on every host that trusts it, and a GitHub App key covers every repository it is installed on. Short lifetimes protect against a compromised *executor*, not a compromised *broker*. Pre-provision one narrow identity per class of action and mint only from those; use separate SSH CAs per tier.

---

## Threat model and limitations

**The broker is the most valuable target in the system.** It holds every credential, serves a phone-reachable web page and parses agent input. It should run on its own machine, accept connections only from agent hosts and the approval page, and be excluded from the targets it can manage. Human break-glass access stays outside the broker entirely, and **agents must never run on a machine that holds break-glass credentials**, or they bypass the broker completely.

Three further requirements follow:
- **Logs leave the broker** as they are written, to append-only storage the broker cannot rewrite, and never contain secrets.
- **The broker's own code** is deployed only from reviewed, protected sources with pinned dependencies. If agents help write it, a compromised agent environment is a supply-chain path into the most valuable machine.
- **The approval path must not depend on what the broker changes** (see [Approval](#approval)).

Known limitations:
- **Chained approvals.** Harm can be split across individually harmless steps, such as writing a script now and running it later. Mitigations: plans make the sequence visible as one thing, out-of-plan actions stop and ask, the approval hash covers referenced files, and the chain reviewer watches across plans.
- **Reads carry prompt injection.** Auto-approved reads can bring attacker-written text into the agent's context. Writes still need a human, but the human can be primed.
- **Approval fatigue and flooding.** Research found flooding an approver still succeeded 45–60% of the time even with trusted approval cards. [6] Batching, rate limits, deny-by-timeout and the chain reviewer's pause are the defenses.
- **Allowed effects.** Approval cannot stop harm that the policy already allows.
- **Reads are also writes.** Any request that leaves the network can carry data out in its URL, headers or query parameters, for example `example.com/?q=<secret>`. Only reads to fixed, internal endpoints are auto-allowed; anything outbound with agent-chosen parameters is treated as an ask.
- **Not everything can be undone.** Sent emails, posted comments and most external API calls are permanent. The approval screen marks these as irreversible, and they never qualify for auto-allow or batch approval.
- **Reviewer evasion.** Low-cost monitors miss many harmful runs against attacks designed to evade them; they are a first line of defense, not the only one. [8]
- **Phone UX.** Long diffs on a small screen encourage rubber-stamping; long or binary diffs are deferred to a larger screen.
- **Time-of-check gaps.** An approved command can refer to a script that changes afterwards, and later plan steps depend on earlier ones. Hashing referenced files into the approval and re-checking before each step narrows this; it does not remove it.

---

## Related work

**Exact-action approval has been built and tested in research.** Kodathala et al. describe a gateway that canonicalizes each tool call, renders the approval card from it, has a phone passkey sign a digest of the exact call, and executes only the stored call. In their evaluation, forged-narration attack success fell from 0.54 to 0.03. They also found no measurable gain from a second device over a trusted on-host confirmation, and that flooding still worked. [6] This design adopts their approach to binding and rendering.

**The failure mode is real in shipping frameworks.** Arun Kumar's "Loopjacking" shows humans approving one operation while a different one runs, through incomplete approval views or changes to pending state after approval, in several popular agent frameworks. The fix is complete rendering plus an exact re-check when the action runs. [7]

**Commercial and enterprise tools** cover parts of the design: credential proxies and per-command approval (StrongDM/Delinea, hoop.dev Enterprise), time-limited access grants (Teleport, HashiCorp Vault and OpenBao control groups), phone-push authorization (Auth0 Asynchronous Authorization, based on OpenID CIBA), and credential injection (1Password, Bitwarden Agent Access SDK). These are generally priced, licensed or operated for larger organizations.

**Open-source approval gateways** for agent tool calls are appearing quickly, including Consent Layer, Recall MCP Gateway, Cordon, agent-tap-to-approve, tollbar and AgentCordon. As of December 2026 they are early-stage and mostly developer-oriented; none found covers SSH execution, file diffs, a disposable executor and multi-agent oversight together.

**Monitoring and stopping agents.** Small monitors can score whole agent trajectories at a fraction of the cost of reasoning monitors, but are best used as a first line of defense. [8] Work on multi-agent safety proposes tiered circuit breakers, from rate-limiting one agent to a system-wide pause, with resumption only after the anomaly is classified. [9]

**What this design adds:** plan-bound actions (approve the scope once, bind each step to its exact effect); AI reviewers that can only add caution, with capped output; a chain reviewer aimed at the case where the human has been fooled, with authority to pause approvals; a disposable executor per API action; multi-agent attribution through the broker; and a focus on being runnable by small teams, with acceptance tests to prove it.

---

## Open questions and next steps

| Order | Work | Question |
|---|---|---|
| 1 | Compare existing open-source gateways against goals G1–G6 | Build or adopt? |
| 2 | Build a first slice: one auto-approved read and one approved, low-stakes write with automatic undo; per-action passkey signature; executor on its own machine; no `exec` | Does the full loop (request → phone → exact action → run → undo) work end to end? |
| 3 | Red-team the approval screen using the Loopjacking and effect-binding work | Can a misleading request get a harmful action approved? |
| 4 | Prompt-inject the request reviewer | Does "warnings only" hold, or can it be made to reassure? |
| 5 | Replay the AISI incident's action sequence through the chain reviewer | Would it have paused approvals, and how early? |

An earlier version gave hour estimates for these. They were not credible for a loop that includes passkey signing, a separate executor and undo, and have been removed until the first slice exists.

**Acceptance tests for G6**, so "simple enough" is shown rather than asserted:
1. A generalist installs it and connects a coding agent to a code host through it in under an hour, from the documentation alone.
2. An automated scan shows no secret reaches the agent's environment.
3. Fewer than about ten approvals per person per day with the default presets on a normal workday.
4. A non-security tester understands every approval screen.
5. Upgrade and restore each take under fifteen minutes.

Longer-term questions:
- What should the default policy look like for someone who will never write one? Presets ("read-only research", "draft emails but never send", "deploy with approval") likely matter more than the enforcement engine, and should ship with the first version.
- How should pause authority and resumption work for a one-person team?
- Can action-history monitoring catch slow, patient escalation without drowning users in false alarms?

---

## References

1. UK AI Security Institute. *Incident report: unsanctioned agent behaviour during cyber testing.* August 2026. https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing
2. UK AI Security Institute. *Security Incident INC-2026-07-28-01* (technical report). https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6a724858f7db25c81487016d_Security%20Incident%20INC-2026-07-28-01.pdf
3. UK AI Security Institute. *Investigating alignment failures in AISI's incident.* October 2026. https://www.aisi.gov.uk/blog/investigating-alignment-failures-in-aisis-incident
4. Anthropic. *An alignment assessment of the UK AISI cyber-testing incident.* https://www.anthropic.com/research/alignment-assessment-ukaisi
5. UK AI Security Institute. *Evaluating whether GPT-6 Astra performs unsanctioned supply-chain attacks.* http://www.aisi.gov.uk/research/evaluating-whether-gpt-6-astra-performs-unsanctioned-supply-chain-attacks
6. Kodathala, Pollishetty, Cargill. *Approve What, Exactly? Effect Binding and Trusted Rendering for Agent Step-Up Authorization.* arXiv:2610.21063, October 2026. https://arxiv.org/abs/2610.21063
7. Arun Kumar. *Loopjacking: Hijacking Human-in-the-Loop Approval.* arXiv:2609.21081, September 2026. https://arxiv.org/abs/2609.21081
8. Ferrao, Kumar. *Lightweight Restraints for Powerful Agents: AI Control Monitors That Decide in One Forward Pass.* arXiv:2611.35673, November 2026. https://arxiv.org/abs/2611.35673
9. Tomašev, Franklin, Jacobs, Krier, Osindero. *Distributional AGI Safety.* arXiv:2512.16856, revised May 2026. https://arxiv.org/abs/2512.16856
10. Cerbos. *Human-in-the-loop approval for AI agents: Cerbos partners with iProov.* https://www.cerbos.dev/blog/human-in-the-loop-approval-for-ai-agents-cerbos-iproov
11. Recall MCP Gateway. https://github.com/controlisai/recall-mcp-gateway
12. agent-tap-to-approve. https://github.com/Harry-Schlechter/agent-tap-to-approve

---

## Changelog

- **Revision, December 2026**, after an independent design review: `exec` on a target is code execution on that target, outside any executor; approvals are per-action passkey signatures, not sessions; the approval page and undo no longer depend on systems the broker changes; reads are path- and field-allow-listed, with session taint after sensitive reads; every egress path is named, including the model API, and provider-side tools are disabled; reviewers have capped, fixed-list output and a pause never blocks deny, undo or break-glass; agent identity is authenticated; logs leave the broker; `plan` replaced by plan-bound actions; scope narrowed to actions without an existing review step; "would have stopped" corrected to "would have surfaced"; hour estimates removed; G6 acceptance tests added. The diagram was updated to match: plan + actions, executor scoped to API actions with auto-undo, commands on servers marked, per-URL web asks instead of "approved websites", passkey signing with deny-by-default, and an off-broker audit log feeding the chain reviewer.

---

*Anthony Hanel · anthonyhanel.me · December 2026*
