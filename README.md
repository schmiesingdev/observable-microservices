# observable-microservices

A small multi-service application instrumented with distributed tracing, structured metrics, and a live dashboard — built to demonstrate production observability patterns.

## Purpose

Running multiple services is straightforward. Knowing what they are doing at any given moment — and why one of them is slow — is not. This project focuses on that second problem.

The goal is a working multi-service system where:

- Each service emits structured logs, metrics, and distributed traces
- A request that touches multiple services can be followed end-to-end in a single trace
- Dashboards surface latency, error rate, and throughput without manual log digging
- Alerting rules fire when defined thresholds are breached

## Services

The application is intentionally simple — the services exist to create realistic inter-service communication and failure scenarios, not to solve a complex business problem. Think: a small API that calls a downstream service, which reads from a cache, which falls back to a database.

## What This Project Is Meant to Demonstrate

- Distributed tracing across service boundaries (trace propagation, span relationships)
- Metrics collection and dashboard design
- Structured logging and log correlation
- Observability as an engineering practice, not an afterthought
- Running a local cloud-like environment with containers and networking

## Status

Work in progress. See issues and project board for planned milestones.
