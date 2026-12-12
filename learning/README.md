# System Design Learning Library

A growing, self-paced study library for system design, from first principles to senior and FAANG-style interviews. Each topic is organized for learning, revision, and interview practice. The question bank is maintained separately so questions can be reviewed across topics.

## Start here

1. Choose a topic from [Topics](topics/README.md).
2. Study from beginner foundations through production and interview depth.
3. Complete the hands-on exercises before reviewing suggested answers.
4. Practice questions from the [Question Bank](question-bank/README.md) aloud, then use the answer rubric to find gaps.
5. Revisit missed questions using the review log in the question bank.

## Learning progression

| Stage | Focus | Evidence of mastery |
|---|---|---|
| 0 · Beginner | Intuition, terms, and simple examples | Explain the problem without jargon |
| 1 · Foundations | Core mechanisms and basic diagrams | Trace a request or data flow |
| 2 · Engineering | Implementation patterns and internals | Explain how to build it |
| 3 · Production | Reliability, scale, failure, security, and cost | Defend trade-offs and failure behavior |
| 4 · Advanced | Edge cases, competing designs, and multi-region effects | Reason from assumptions and constraints |
| 5 · Interview mastery | Timed design, follow-ups, and communication | Make a clear, evidence-based design decision |

## Repository layout

```text
system-design-learning/
├── README.md
├── topics/
│   ├── README.md
│   └── microservices-observability-and-distributed-tracing.md
└── question-bank/
    ├── README.md
    └── microservices-observability-and-distributed-tracing.md
```

## Adding a topic

Create `topics/<topic-slug>.md` using the topic structure in [topics/README.md](topics/README.md). Add tagged questions and model answers to `question-bank/<topic-slug>.md`, then add the topic to the topic index. Keep class-syllabus coverage clearly marked separately from additional interview depth. Update the review log after practice; use dates in `YYYY-MM-DD` format.

## Current progress

- [x] Microservices Observability & Distributed Tracing
- [ ] Distributed Transactions: 2PC, Sagas, and Dual Writes
- [ ] Cassandra Architecture and Data Modeling
- [ ] More syllabus topics to be added as we study them

## Source and attribution

The first topic distinguishes the supplied class notes and syllabus coverage from added interview preparation material. It is written as original study notes and does not include the synced source files.
