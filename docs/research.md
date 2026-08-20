# Verified implementation sources

Reviewed on 2026-07-24:

- [OpenAI Agents SDK tracing guide](https://openai.github.io/openai-agents-python/tracing/)
- [OpenAI Agents SDK tracing reference](https://openai.github.io/openai-agents-python/ref/tracing/)
- [OpenAI Agents SDK 0.18.3 release](https://github.com/openai/openai-agents-python/releases/tag/v0.18.3)
- [openai-agents 0.18.3 on PyPI](https://pypi.org/project/openai-agents/0.18.3/)
- [OpenAI Agents SDK 0.19.4 release](https://github.com/openai/openai-agents-python/releases/tag/v0.19.4)
- [openai-agents 0.19.4 on PyPI](https://pypi.org/project/openai-agents/0.19.4/)

The official guide states that `set_trace_processors()` replaces the default
processors, while `add_trace_processor()` keeps the OpenAI backend exporter.
The 0.18.3 public `TracingProcessor` interface has synchronous
`on_trace_start`, `on_trace_end`, `on_span_start`, `on_span_end`, `shutdown`,
and `force_flush` methods. The same public processor behavior, exporter
replacement, before-disk redaction, fail-closed conversion, and offline
predicate boundary passed against 0.19.4. ReproSieve therefore supports
`>=0.18.3,<0.20`; CI tests 0.18.3 as the floor and 0.19.4 as the reviewed
ceiling. Versions 0.20 and newer remain fail-closed until separately reviewed.

ReproSieve does not claim record/replay novelty. Its narrow claim is automatic
dependency-aware reduction to a redacted, deterministic, offline, 1-minimal
failure capsule.
