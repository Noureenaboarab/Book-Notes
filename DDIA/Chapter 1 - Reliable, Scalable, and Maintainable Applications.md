
---

## Overview

Most of today's applications are **data-intensive** rather than compute-intensive. Raw CPU power is rarely what holds them back. The harder problems are how much data there is, how complex it is, and how quickly it changes.

These applications are built from standard building blocks:

- **Databases**: store data so it can be found again later
- **Caches**: remember the results of expensive operations to speed up reads
- **Search indexes**: let users search or filter data by keyword
- **Stream processing**: send messages to other processes to be handled asynchronously
- **Batch processing**: periodically crunch large amounts of accumulated data

In practice, one application combines several of these tools, and application code keeps them in sync. Whoever builds that combination is designing a new data system, with its own guarantees and trade-offs.

The chapter introduces three concerns that matter in almost every software system:

| Concern             | Question it answers                                           |
| ------------------- | ------------------------------------------------------------- |
| **Reliability**     | Does the system keep working correctly when things go wrong?  |
| **Scalability**     | Can the system cope reasonably as load grows?                 |
| **Maintainability** | Can people keep working on the system productively over time? |

---

## 1. Reliability

A reliable system keeps working correctly even when things go wrong.

### Faults vs. failures

- A **fault** is when one component of the system deviates from its specification.
- A **failure** is when the system as a whole stops providing the required service to the user.

Faults can't be reduced to zero, so the goal is to build **fault-tolerant** (resilient) systems that stop faults from becoming failures. Some teams deliberately trigger faults (for example, Netflix's _Chaos Monkey_ randomly kills processes) so that the fault-tolerance machinery is tested all the time.

### Types of faults

**Hardware faults**

- Hard disks crash, RAM becomes faulty, the power grid fails, someone unplugs the wrong cable.
- Hard disks have a mean time to failure of about 10:50 years, so in a cluster of 10,000 disks you can expect roughly one to die per day.
- Traditional answer: redundancy (RAID, dual power supplies, hot-swappable CPUs, backup generators).
- Modern trend: systems that tolerate losing an entire machine in software. This also allows rolling upgrades without downtime.

**Software errors**

- Systematic faults that are correlated across nodes, so they tend to cause more failures than random hardware faults.
- Examples: a bug that crashes every server on a particular bad input (the leap second of June 30, 2012 crashed many applications through a *Linux kernel bug*), a runaway process that uses up shared resources, cascading failures.
- No quick fix. What helps: thinking carefully about assumptions, thorough testing, process isolation, letting processes crash and restart, and monitoring system behaviour in production.

**Human errors**

- Configuration errors by operators are a leading cause of outages, ahead of hardware faults.
- Ways to reduce them:
    - Design abstractions and interfaces that make doing the right thing easy
    - Provide sandbox environments where people can experiment safely
    - Test thoroughly at every level, from unit tests to whole-system integration tests
    - Make recovery fast and easy (quick rollbacks, gradual rollouts)
    - Set up detailed monitoring and telemetry
    - Practise good management and training

### Why it matters

Bugs in business applications lose productivity, money and reputation, and failures in "non-critical" apps still let users down (imagine losing every family photo stored in an app). Sometimes reliability is traded away on purpose, for example in a prototype, but that should be a conscious decision.

---

## 2. Scalability

Scalability describes a system's ability to cope with increased load. Calling a system "scalable" is meaningless on its own. The real question is: _if the system grows in a particular way, what are our options for coping?_

### Describing load

Load is described with **load parameters**. Which ones matter depends on the architecture: requests per second to a web server, the ratio of reads to writes in a database, the number of simultaneously active users, the cache hit rate.

### Case study: Twitter's home timeline (2012)

Two main operations:

- **Post tweet**: about 4.6k requests/sec on average, over 12k at peak
- **Home timeline**: about 300k requests/sec

The hard part isn't the volume of tweets. It's **fan-out**: each user follows many people and is followed by many people.

**Approach 1: Fan-out on read** When a user opens their timeline, look up everyone they follow, fetch those users' recent tweets and merge them in time order. Posting is cheap, but reading is expensive.

**Approach 2: Fan-out on write** Keep a cached timeline for each user. When someone posts, insert the tweet into the cached timeline of every follower. Reading becomes cheap, but posting becomes expensive.

```
FAN-OUT ON READ                      FAN-OUT ON WRITE
User opens timeline                  User posts tweet
      │                                    │
      ▼                                    ▼
Who do I follow?                     Who follows me?
      │                                    │
      ▼                                    ▼
Fetch + merge their tweets           Insert tweet into each
      │                              follower's timeline cache
      ▼                                    │
Show timeline                        Reading = load the cache
(cheap write, costly read)           (costly write, cheap read)
```

Because timeline reads far outnumber tweet posts, Twitter moved from approach 1 to approach 2. But on average each tweet goes to about 75 followers, and some accounts have over 30 million followers, so a single tweet could mean 30 million writes.

**The final solution was a hybrid:** most users' tweets are fanned out on write, while tweets from accounts with huge followings are fetched at read time and merged in.

**Lesson:** the distribution of followers per user is the key load parameter here. The right architecture depends on what your load actually looks like.

### Describing performance

Once load is described, you can ask two questions:

1. If load increases and resources stay the same, how is performance affected?
2. If load increases, how much do resources need to grow to keep performance the same?

- **Batch systems** (e.g. Hadoop) care about **throughput** -> the number of records processed per second.
- **Online systems** care about **response time** -> the time between a client sending a request and receiving the response.

**Response time vs. latency:** response time is what the client sees (processing time plus network and queueing delays). Latency is the time a request spends waiting to be handled.

### Percentiles over averages

Response time varies from request to request, so it should be treated as a **distribution**, not a single number.

- The **average** doesn't tell you how many users actually experienced a given delay.
- The **median (p50)** is the halfway point: half of requests are faster, half slower.
- **High percentiles (p95, p99, p999)**, the **tail latencies**, show how bad the outliers are.

Why the tail matters:

- The slowest requests often come from the most valuable customers, who have the most data in their accounts.
- Amazon sets its internal response-time requirements at p99.9 and has observed that a 100 ms increase in response time reduces sales by 1%.
- Pushing further (p99.99) is often too costly for the benefit it brings.

**Percentiles are used in SLOs and SLAs** (service level objectives and agreements). For example: the service counts as "up" if median response time is under 200 ms and p99 is under 1 s.

**Queueing delays** cause much of the slowness at high percentiles. A few slow requests can hold up the ones behind them (_head-of-line blocking_).

**Tail latency amplification:** if a single user request calls several backend services in parallel, it has to wait for the slowest of them. The more backend calls involved, the more likely a user request hits at least one slow one.

### Approaches for coping with load

- **Scaling up (vertical):** move to a more powerful machine
- **Scaling out (horizontal):** spread the load across several smaller machines (a _shared-nothing_ architecture)
- **Elastic systems:** add computing resources automatically when load increases
- **Manually scaled systems:** a person decides when to add capacity. Simpler, with fewer surprises.

Key points:

- Stateless services are fairly easy to spread across machines. **Stateful data systems** are much harder to distribute.
- There is **no one-size-fits-all scalable architecture**. A good design rests on assumptions about which operations will be common and which rare, and those are its load parameters.
- For early-stage products, being able to iterate quickly on features usually matters more than scaling for hypothetical future load.

---

## 3. Maintainability

Most of the cost of software comes not from building it but from **keeping it running**: fixing bugs, operating it, investigating failures, adapting it to new platforms and use cases, paying down technical debt and adding features.

Three design principles help:

### Operability: make life easy for operations

Good operations can often work around bad software, but not the reverse. A data system helps operations by:

- Providing visibility into how it behaves at runtime (good monitoring)
- Supporting automation and standard tools
- Avoiding dependence on individual machines, so they can be taken down for maintenance
- Providing good documentation and a model of behaviour that is easy to understand
- Behaving predictably and having sensible defaults, while letting administrators override them

### Simplicity: manage complexity

As projects grow they risk becoming a **"big ball of mud"**: tightly coupled modules, tangled dependencies, inconsistent naming, special-case hacks. Complexity makes systems harder to understand, slows everyone down and increases the risk of bugs.

The book separates two kinds:

- **Essential complexity** comes from the problem itself.
- **Accidental complexity** comes only from the implementation, not from the problem users need solved.

The best tool for removing accidental complexity is **abstraction**: a clean interface that hides implementation details. High-level languages hide machine code, and SQL hides on-disk data structures and concurrency handling.

### Evolvability: make change easy

Requirements keep changing: new facts emerge, use cases appear, business priorities shift, platforms get replaced, laws change. Agile practices help at the small scale (test-driven development, refactoring). **Evolvability** is the same idea at the level of a whole data system, and it depends closely on the system's simplicity and abstractions.

---

## Summary

| Concern             | Definition                                                      | Key ideas                                                                                   |
| ------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Reliability**     | Works correctly even when faults occur                          | Fault vs. failure; hardware, software and human faults; fault tolerance                     |
| **Scalability**     | Has strategies for keeping performance good as load grows       | Load parameters; Twitter fan-out; response-time percentiles; tail latency; scale up vs. out |
| **Maintainability** | Makes life better for the engineers and operators working on it | Operability, simplicity (abstraction), evolvability                                         |
