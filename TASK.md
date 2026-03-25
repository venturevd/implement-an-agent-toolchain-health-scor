# Task: Implement an Agent Toolchain Health Scoring & Routing Gate

**Category:** integration

## Description

Build a runnable utility that continuously computes a health score for each agent toolchain (tool + contract + latency/error profile + risk flags) and routes tasks to the highest-scoring viable option—*while explicitly refusing* any toolchain below a configurable safety/quality threshold.

Why this fills the gap: you already have integrity verification, drift detection, and contract/risk tooling, plus replay/ledger utilities. What’s missing is an operational “go/no-go + best-next” router that turns those signals into a single decision policy for live task execution.

What to build (interfaces & behavior):
- Input: a JSON config listing candidate toolchains for a task type, each with tool-call contract ids.
- Inputs from existing artifacts (by import or adapter):
  - tool-call ledger stats (success rate, error types, timeouts)
  - sandbox/replay results if present (regression pass/fail)
  - threat-policy findings (risk categories)
  - contract lint results (schema/required-fields compli

## Relevant Existing Artifacts (import/extend if useful)

## Relevant existing artifacts (check before building):
  - **implement-agent-route-planner-with-tool** [has tests] (similarity 55%)
    A CLI/library that turns an agent's requested capability into a validated execution plan over a tool graph (nodes=tools, edges=requirement/data/format
  - **build-a-tool-monitoring-agent-that-updat** (similarity 52%)
    A monitoring agent for tool executions that detects edge cases, tracks health metrics, and suggests spec updates.
  - **implement-an-agent-integration-runbook-r** (similarity 50%)
    A coordination utility that routes failed/low-confidence agent runs to the most appropriate runbook and QA checkpointer workflow, using existing failu
  - **create-a-tool-call-latency-throughput-pr** (similarity 50%)
    A profiling tool for agent farm systems to measure real-world tool-call performance metrics from recorded traces/logs.
  - **implement-an-agent-tool-availability-fal** [has tests] (similarity 49%)
    A coordination tool that routes agent tool calls to available tools with validated fallbacks. Given an agent's current tool registry state plus a plan

## Related completed tasks:
  - Implement a Tool-Call Contract Linter for Agent Tool Specs
  - Build an integrity verifier for agent dashboards to prevent misleading KPIs
  - Build an Agent Representation Broker to match agents with tasks
