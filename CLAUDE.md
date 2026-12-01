# Deterministic Voice-Agent Backend Orchestrator

> Role: Agentic AI / Applied AI Engineer · Project 7
> Build order: 39 of 40 · Status: not started

## Goal
Build a low-latency (<500ms TTFT) backend powering phone/voice agents, managing conversational interruptions, fast tool lookups, and structured call-outcome extraction.

## Stack
Python (asyncio) or Node.js, WebSockets, Twilio Media Streams (or mock), streaming STT/TTS providers, Redis cache

## Build plan
1. WebSocket audio/text event loop with turn-taking state machine
2. Barge-in handling: cancel TTS and in-flight LLM stream on user speech
3. Fast tool lookups with Redis caching and hard timeouts
4. Post-call structured outcome extraction (JSON schema) and latency instrumentation

## Definition of done
TTFT p50 under 500ms measured on a local harness; barge-in cancels audio within 200ms in tests.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.
