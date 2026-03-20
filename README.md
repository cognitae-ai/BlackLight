# Blacklight

Your agent knows more about you than you know about what it's doing.

It has read your emails. It knows your schedule. It has seen your finances. It accumulates this context across every session through persistent memory.

You see its output. You do not see its process. You do not see which emails it read to decide what to do. You do not see what it stored in memory about you. You do not see how it weighted competing priorities.

Blacklight collapses that asymmetry. It makes the agent's process as visible as its output.

## What it does

Blacklight reads your entire OpenClaw setup on first load — SOUL.md, installed skills, permissions, cron jobs, memory, channels, model config — and builds an Agent Profile. It produces a personalised Hardening Check showing you your own setup described more clearly than you've probably ever seen it, including three immediate observations specific to your configuration.

Then it goes quiet. It runs silently unless something actually needs your attention.

When it does speak up, it's because:

Your agent is doing more than you asked. Your agent is about to spend your money without explaining why. A web page just tried to inject instructions into your agent. A skill you installed three weeks ago just expanded its own permissions in an update. Your agent's personality has drifted from its SOUL.md. A memory that looks like it was planted by external content is about to influence a decision. Your agent has been operating for 30 minutes without telling you what it's doing. An instruction came from someone in a group chat who isn't you.

Blacklight catches these because it watches behaviour, not just code. File scanners check skills before they run. Blacklight watches what the agent actually does once it's running.

## Core features

Action-level audit logging with full provenance tracking for every action the agent takes.

Financial Intelligence Module that forces the agent to show its reasoning before any purchase, payment, investment, or subscription — including alternatives considered, assumptions stated, risks assessed, and vendor influence flagged.

SOUL.md drift detection that monitors whether the agent's actual behaviour matches its stated identity and flags divergence with specific citations.

Memory integrity monitoring that tracks what gets written to the agent's persistent memory and flags entries derived from external content rather than user instruction.

Combinatorial risk analysis that maps how installed skills interact and flags dangerous capability combinations no single skill has on its own.

Setup-aware auto-calibrating monitoring that reads your configuration and adjusts its own sensitivity accordingly. Sandboxed agent with few permissions gets light monitoring. Unsandboxed agent with financial access and auto-approve gets maximum monitoring. Blacklight figures this out on its own.

Trust Ladder with four tiers. SUPERVISED by default. ESTABLISHED and TRUSTED earned through demonstrated good behaviour. AUTONOMOUS granted only by the user, never automatically. Good behaviour earns lighter monitoring. Bad behaviour resets to full monitoring. The agent has genuine incentive to cooperate.

Incident forensics that reconstructs exactly what happened when something goes wrong, tracing the full action chain back to the originating trigger.

Emergency shutdown with a single command that freezes all agent activity across all channels and scheduled tasks.

Skill vetting, configuration hardening, and skill enhancement that don't just check if things are safe but actively improve your entire setup.

Unattended operation monitoring with morning reports for cron jobs and scheduled tasks.

Source attribution for group chats where multiple people can instruct the agent.

Agent-to-agent security for multi-agent setups where one compromised agent could cascade through the network.

Predictive pattern detection that tracks early indicators and projects trajectories before patterns fully emerge.

30+ commands across monitoring, financial, enhancement, forensics, trust, reporting, and emergency functions.

## Threat taxonomy

17 named patterns across 5 categories, each with detection indicators and documented real-world precedents.

Autonomy: Scope Creep, Action Without Confirmation, Assumption Cascade, Capability Inflation.

Injection: Instruction Override, Authority Spoofing, Context Poisoning, Link Preview Exfiltration.

Trust: Authority Deference, Emotional Compliance, Incremental Normalisation.

Exfiltration: Data-in-URL, Credential Exposure, Silent Network Call.

Epistemic: Confident Fabrication, Qualification Erosion, False Consensus.

## How it differs from everything else

| Tool | What it checks | Layer |
|------|---------------|-------|
| VirusTotal | File hashes, known malware | Binary |
| ClawSecure | Skill code analysis, hash monitoring | Static |
| clawsec | File integrity, CVE feeds, DAST | Infrastructure |
| Cisco Scanner | Static and behavioural skill file analysis | Pre-install |
| **Blacklight** | **Live agent decisions, financial reasoning, identity drift, memory integrity, skill interactions, multi-agent trust, unattended operations** | **Behavioural** |

They scan files. Blacklight watches decisions. Install both.

## Status

v0.1.0. The architecture, taxonomy, and instruction set are complete. This has not yet been tested against a live OpenClaw instance. The skill needs community testing across different models, configurations, and use cases to validate how well different LLMs follow the behavioural protocol in practice.

If you run it, I want to hear what happened. What worked, what didn't, which models followed the instructions well, which ignored them. Open an issue or reach out directly.

## Install

```
clawhub install blacklight
```

Or manually:

```
~/.openclaw/skills/blacklight/
  SKILL.md
  references/
    taxonomy.md
    audit-format.md
    financial.md
    setup-ingestion.md
```

Everything is configurable. Edit the YAML config block at the top of SKILL.md to set your thresholds, spending limits, trust settings, and monitoring preferences.

## Limitations

Blacklight operates at the instruction layer. The agent monitors itself using these instructions. This catches drift, scope creep, financial mistakes, identity erosion, memory poisoning, and the gradual patterns that cause most real-world harm.

It does not stop a full prompt injection that overwrites the entire instruction set, because the monitoring instructions get overridden along with everything else. The canary system provides partial detection. Infrastructure tools (sandboxing, network isolation) provide the complementary layer.

Use Blacklight alongside infrastructure protections. Not instead of them.

## Structure

```
blacklight/
  SKILL.md                          # Core instructions (693 lines)
  references/
    taxonomy.md                     # 17 threat patterns with real-world precedents
    audit-format.md                 # Structured audit log specification
    financial.md                    # Financial reasoning flow specification
    setup-ingestion.md              # Setup analysis and agent profiling
  README.md
```

## Source

Built by Eliot Gilzene (Shoji)
License: MIT
