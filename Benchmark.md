# ExpressoTS Benchmark

Two measurements of ExpressoTS. The harnesses, the tasks and every recorded run are in [expressots/benchmark](https://github.com/expressots/benchmark), so anyone can run them again.

We are working to improve the framework: to be token efficient for coding agents, more secure and more performant. These measurements show where it stands today.

| Measurement | Question | Status |
| --- | --- | --- |
| [Agent benchmark](#agent-benchmark) | Does a release make the framework easier for a coding agent to work with? | Recovery tasks: 4.3.1 and 4.4.0. Build tasks with two agents: 4.3.1 and 4.4.1. 3 Dec 2026 |
| [HTTP comparison](#http-comparison-2026) | How fast does ExpressoTS answer requests, next to Fastify, Express and NestJS? | Measured 3 Dec 2026; the [2024 comparison](#http-comparison-2024) is kept below |

## Agent benchmark

An agent is given a small ExpressoTS project and a short task, the way a person would ask for it. In the **recovery** tasks the project has one mistake in it ("POST /api/users answers 500. Fix it."); in the **build** tasks the agent adds a feature ("Add PATCH /api/users/:id ..."). A check the agent cannot see is run against the finished application and decides whether it succeeded. The same agent does the same tasks on two versions of the framework.

### Recovering from mistakes: 4.3.1 against 4.4.0

Claude Code solved every task on both versions. On 4.4.0 it needed half the model turns and a third of the tokens, and most of that difference comes from one task.

| | 4.3.1 | 4.4.0 | Change |
| --- | --- | --- | --- |
| Runs passed | 15 of 15 | 15 of 15 | none |
| Model turns, all runs | 130 | 65 | -50% |
| Tokens, all runs | 4,947,980 | 1,623,565 | -67% |
| Cost, all runs | $2.45 | $1.17 | -52% |

By task, medians of three runs:

| Task: the mistake in the project | Turns, 4.3.1 | Turns, 4.4.0 | Tokens, 4.3.1 | Tokens, 4.4.0 |
| --- | --- | --- | --- | --- |
| The body's validation rules are not applied | 24 | 6 | 1,253,721 | 131,843 |
| No body parser is registered | 5 | 4 | 128,658 | 98,511 |
| A constructor parameter has no `@inject` | 5 | 4 | 133,777 | 100,923 |
| A dependency is injected and nothing provides it | 6 | 4 | 132,590 | 101,130 |
| A controller is in no module | 4 | 4 | 95,739 | 97,589 |

- **One task carries most of it.** Fifty of the 65 turns saved come from it. In 4.3.1 the framework could not load class-validator, so validation written the documented way did nothing. The agent found that and worked around it, in 16 to 26 turns. 4.4.0 fixes the fault, and the same task took 4 to 6.
- **Three tasks are one or two turns shorter.** With three runs each, that is a direction and not a measurement.
- **One task is the same.**

What was run: Claude Code with `claude-sonnet-5-5`, inside a sandbox that hides everything but the project. Five tasks, three runs each, on each version, both from npm. The 4.3.1 runs are of 2 Dec 2026 with Claude Code 2.1.334 and the 4.4.0 runs of 3 Dec 2026 with 2.1.336, so the columns differ by two patch versions of the agent as well as by the framework. A build of 4.4.0 measured before the release gave 66 turns and 1,659,713 tokens.

What this does not show:

- **Nothing about success rate.** Every run passed. These tasks are too easy for this model to separate the versions by whether the agent succeeds, only by how much work it took.
- **Nothing about other agents or models.**
- **Nothing about writing new code.** Every task is a small project with one mistake to recover from; the build tasks below are the agent writing something.

The notes on [the first run](https://github.com/expressots/benchmark/blob/main/agent/results/2026-12-02-first-run.md) and on [the published 4.4.0](https://github.com/expressots/benchmark/blob/main/agent/results/2026-12-03-published-4.4.0.md), the per-task summary and the 45 run records of these tasks are in [`agent/results`](https://github.com/expressots/benchmark/tree/main/agent/results).

### Building features, two agents: 4.3.1 against 4.4.1

Three tasks where the agent adds a feature rather than fixes a planted mistake: an update endpoint whose body must be validated, an audit log wired through the container into a service and a new controller, and creating users only with an API key. The check tests every rule the prompt states, so a partial answer fails. Two agents, three runs per task and version.

Claude Code did the same work on 4.4.1 with 15% fewer turns and 22% fewer tokens. Codex took more of both on 4.4.1. Every run passed but one, and that one failed in the harness, not in the agent's code.

| | Claude Code, 4.3.1 | Claude Code, 4.4.1 | Codex, 4.3.1 | Codex, 4.4.1 |
| --- | --- | --- | --- | --- |
| Runs passed | 9 of 9 | 9 of 9 | 9 of 9 | 8 of 9 |
| Turns, all runs | 87 | 74 | 100 | 118 |
| Tokens, all runs | 3,030,128 | 2,350,971 | 2,229,227 | 2,709,556 |
| Cost, all runs | $2.04 | $1.60 | not reported | not reported |

By task, medians of three runs, with the range of turns:

| Task | Agent | Turns, 4.3.1 | Turns, 4.4.1 | Tokens, 4.3.1 | Tokens, 4.4.1 |
| --- | --- | --- | --- | --- | --- |
| An update endpoint with a validated body | Claude Code | 13 (12–18) | 10 (10–13) | 599,937 | 379,387 |
| | Codex | 14 (11–14) | 17 (16–18) | 367,272 | 433,440 |
| An audit log through the container | Claude Code | 5 (5–6) | 5 (5–6) | 130,846 | 137,176 |
| | Codex | 7 (7–9) | 8 (6–11) | 131,351 | 212,449 |
| Creating users only with an API key | Claude Code | 10 (7–11) | 7 (6–12) | 262,211 | 214,993 |
| | Codex | 13 (9–16) | 13 (12–17) | 251,634 | 251,050 |

- **The tasks still do not fail.** They were written so that an agent could fail them, and none of these did, so they separate the versions by effort only. Tasks agents do fail are the next work: the gate before 5.0 is judged on pass rate first (see the [Roadmap](Roadmap)).
- **For Claude Code, the update endpoint carries most of the difference.** On 4.4.1 all three runs validated the body with the framework's `@validatedBody`; on 4.3.1 none did, and each wrote its validation another way.
- **For Codex, 4.4.1 took more**, most of it on the update endpoint and the audit log. With three runs per cell this is a direction and not a measurement, but it is the first result in which 4.4 did not help an agent.
- **Turns do not compare across agents.** Claude Code counts its model turns; Codex reports none, so its turns are its commands and edits plus the final answer.
- **The failed run.** In one Codex run on 4.4.1 the finished application did not answer the harness within 45 seconds; the machine was busy with other work. Its code is correct: scored again three times, it passed every time. The run is recorded as it was.

What was run: Claude Code 2.1.336 with `claude-sonnet-5-5`, and Codex CLI 0.174.0 with `gpt-6.1-terra` at its default reasoning effort, without the configuration of the person running it. Both in the sandbox, against 4.3.1 and 4.4.1 from npm, on 3 Dec 2026. Other work ran on the machine, so times are not comparable; turns and tokens are not affected.

The [notes on this run](https://github.com/expressots/benchmark/blob/main/agent/results/2026-12-03-build-tasks.md) and every run record are in [`agent/results`](https://github.com/expressots/benchmark/tree/main/agent/results).

## HTTP comparison, 2026

ExpressoTS's controllers served 5,835 requests a second on 4.3.1 and 7,060 on the code of 4.4.0, 21% more. That takes them from 22.0% behind NestJS to 6.5% behind. `micro()`, the framework's functional API, is level with NestJS on both.

Five servers answer `GET /hello` with the same small JSON object. Requests per second with 100 connections sending as fast as they are answered:

| Server | With ExpressoTS 4.3.1 | With the code of 4.4.0 |
| --- | --- | --- |
| Fastify 5.12.8 | 40,493 | 41,317 |
| Express 5.2.1 | 8,780 | 8,817 |
| ExpressoTS `micro()` | 7,482 | 7,646 |
| NestJS 12.6.3 | 7,477 | 7,548 |
| ExpressoTS, controllers | 5,835 | 7,060 |

- **What changed in 4.4.0** is the path a request takes to a controller. The framework wrote five fields onto every request object, which slows every later read of it, and repeated for each request work it can do once. Both are gone ([#1033](https://github.com/expressots/expressots/pull/1033)). Nothing changes for an application.
- **The controllers are still behind NestJS, by 6.5%, and behind Express by 20%.** Most of what is left is the design: ExpressoTS makes a container and a controller instance for every request.
- **Fastify leads by a wide margin.** ExpressoTS and NestJS, as measured here, both run on Express.

What was run: autocannon 9.0.0 on the same machine as the servers, three rounds of 20 seconds per server, medians. One process per server, `NODE_ENV=production`, logging off. Intel Core i7-9750H, Node 22.22.1. ExpressoTS 4.3.1 from npm, and 4.4.0 as a build of `main` at commit `aedfcb4f`, the commit it was published from later that day.

What this does not show:

- **Not an application.** One route returning a small object measures the framework's own request path. An application spends most of its time in its database, its validation and its own code.
- **Not a deployment.** The load generator shares the machine with the servers, so the figures compare the servers with each other and predict nothing about a deployment.
- **Not yet a clean measurement of the packages on npm.** The published 4.4.0 was measured the same day and gave the controllers 92.2% of NestJS's requests per second, against 93.5% for the build. Other programs were running on the machine during that session and its rounds differ by up to 21%, so the table keeps the build's figures.

The servers, the runner and every recorded round are in [`http`](https://github.com/expressots/benchmark/tree/main/http), with [the notes on this measurement](https://github.com/expressots/benchmark/blob/main/http/results/2026-12-03-request-path.md).

## HTTP comparison, 2024

> The 2024 comparison, kept for the record. That test sent every server about 1,000 requests a second, so all of them show the same request rate and it could not tell how many requests each can serve. The [2026 measurement](#http-comparison-2026) can.

### Methodology

#### Objective
The primary objective of this comparison is to evaluate the performance, scalability, and reliability of four API frameworks under consideration. By analyzing key metrics, we aim to provide a data-backed report that will guide the decision-making process for adopting a framework for our next project.

#### Tools and Setup
The performance testing is executed using the [k6 library from Grafana](https://k6.io/), a powerful tool that allows for distributed load testing with detailed real-time insights. It is known for its ability to simulate complex scenarios and varied traffic patterns, making it a go-to choice for API testing.

#### Hardware Specification
The tests are conducted on a machine equipped with an Intel with 8 cores running at 4.20 GHz and 32GB RAM. This ensures that the tests themselves are not bottlenecked by hardware limitations, providing a fair testing ground for the evaluated frameworks.

#### OS
Ubuntu 20.04.5 running on Windows Subsystem

#### Frameworks & HTTP Servers
Frameworks/HTTP servers to be compared.

- ExpressoTS (Framework)
- Nestjs (Framework)
- Expressjs (HTTP Server)
- Fastify (HTTP Server)

#### Metrics
We have chosen several key metrics to provide a comprehensive view of how each framework performs under load, as well as its efficiency and reliability.

- `http_req_duration`: The total time taken for a request to complete from the client's perspective. It is the sum of `http_req_connecting`, `http_req_sending`, `http_req_waiting`, and `http_req_receiving`. It measures how long it takes to make an HTTP request, and it's one of the most critical indicators of the API's performance.
  - Min: Minimum time observed.
  - Max: Maximum time observed.
  - Average: Arithmetic mean of the observed times.

- `http_req_waiting`: The time spent waiting for the server to send a response. This is essentially the server processing time, and it’s the part of the request where your application code will run.

- `http_req_connecting`: Time spent establishing a TCP connection to the remote host. This generally should be a low value unless there are network issues or the remote host is slow to respond.

- `http_req_tls_handshaking`: Time spent handshaking the TLS session. This should be a relatively low value, but if it’s too high, you may want to consider optimizing your TLS settings. A dash "-" here usually indicates that the metric is not applicable, perhaps because the connection is not using TLS.

- `http_req_sending`: Time spent sending data to the remote host. This generally includes sending request headers and any request body.

- `http_req_receiving`: Time taken to read the response from the remote host. This is the time taken after the first byte is received and until the last byte of the response body is received.

- `http_req_blocked`: Time spent blocked before initiating the request. This could be time spent waiting for a free TCP connection or time spent doing a DNS lookup.

- `iteration_duration`: This is the total time taken for one full iteration of the script to be executed, including any setup and teardown functions. It gives you an idea of how long each user simulated by k6 takes to go through the scripted actions.

#### Benchmark
scenarios: (100.00%) 1 scenario, 1000 max VUs, 1m30s max duration

**ExpressoTS**

| Metric                      | Average  | Minimum  | Median    | Maximum   | 90th Percentile | 95th Percentile | Count  | Rate          |
|-----------------------------|----------|----------|-----------|-----------|-----------------|-----------------|--------|---------------|
| data_received               | -        | -        | -         | 14 MB     | -               | -               | -      | 236 kB/s      |
| data_sent                   | -        | -        | -         | 4.8 MB    | -               | -               | -      | 79 kB/s       |
| http_req_blocked            | 1.51 ms  | 600 ns   | 1.4 µs    | 1.14 s    | 2.8 µs          | 4.3 µs          | -      | -             |
| http_req_connecting         | 1.48 ms  | 0 s      | 0 s       | 1.14 s    | 0 s             | 0 s             | -      | -             |
| http_req_duration           | 6.20 ms  | 137.9 µs | 802.1 µs  | 403.08 ms | 5.2 ms          | 8.9 ms          | 59985  | 986.73/s      |
| http_req_receiving          | 39.71 µs | 8.1 µs   | 34.1 µs   | 1.24 ms   | 57.4 µs         | 69.2 µs         | -      | -             |
| http_req_sending            | 62.35 µs | 2.7 µs   | 5.4 µs    | 92 ms     | 17.8 µs         | 26.1 µs         | -      | -             |
| http_req_tls_handshaking    | 0 s      | 0 s      | 0 s       | 0 s       | 0 s             | 0 s             | -      | -             |
| http_req_waiting            | 6.12 ms  | 108.2 µs | 757.79 µs | 402.85 ms | 2.93 ms         | 6.25 ms         | -      | -             |
| http_reqs                   | -        | -        | -         | -         | -               | -               | 59985  | 986.73/s      |
| iteration_duration          | 1 s      | 1 s      | 1 s       | 2.15 s    | 1 s             | 1 s             | 59985  | 986.73/s      |
| vus                         | -        | 395      | -         | 1000      | -               | -               | 395    | -             |
| vus_max                     | -        | 1000     | -         | 1000      | -               | -               | 1000   | -             |

**NestJs**

| Metric                      | Average  | Minimum | Median  | Maximum   | 90th Percentile | 95th Percentile | Count  | Rate          |
|-----------------------------|----------|---------|---------|-----------|-----------------|-----------------|--------|---------------|
| data_received               | -        | -       | -       | 14 MB     | -               | -               | -      | 231 kB/s      |
| data_sent                   | -        | -       | -       | 4.8 MB    | -               | -               | -      | 79 kB/s       |
| http_req_blocked            | 2.08 ms  | 700 ns  | 2.2 µs  | 1.24 s    | 3.5 µs          | 4.4 µs          | -      | -             |
| http_req_connecting         | 2.05 ms  | 0 s     | 0 s     | 1.23 s    | 0 s             | 0 s             | -      | -             |
| http_req_duration           | 6.88 ms  | 172 µs  | 895 µs  | 506.51 ms | 2.99 ms         | 6.32 ms         | 59959  | 983.43/s      |
| http_req_receiving          | 47.09 µs | 9.9 µs  | 44.6 µs | 5.07 ms   | 69.9 µs         | 81.69 µs        | -      | -             |
| http_req_sending            | 84.43 µs | 2.8 µs  | 7.6 µs  | 32.21 ms  | 20.6 µs         | 27.7 µs         | -      | -             |
| http_req_tls_handshaking    | 0 s      | 0 s     | 0 s     | 0 s       | 0 s             | 0 s             | -      | -             |
| http_req_waiting            | 6.74 ms  | 145 µs  | 839.5 µs| 506.42 ms | 5.15 ms         | 6.84 ms         | -      | -             |
| http_reqs                   | -        | -       | -       | -         | -               | -               | 59959  | 983.43/s      |
| iteration_duration          | 1 s      | 1 s     | 1 s     | 2.24 s    | 1 s             | 1 s             | 59959  | 983.43/s      |
| vus                         | -        | 668     | -       | 1000      | -               | -               | 668    | -             |
| vus_max                     | -        | 1000    | -       | 1000      | -               | -               | 1000   | -             |

**ExpressJs**

| Metric                      | Average   | Minimum  | Median    | Maximum    | 90th Percentile | 95th Percentile | Count  | Rate          |
|-----------------------------|-----------|----------|-----------|------------|-----------------|-----------------|--------|---------------|
| data_received               | -         | -        | -         | -          | -               | -               | 15 MB  | 243 kB/s      |
| data_sent                   | -         | -        | -         | -          | -               | -               | 4.8 MB | 79 kB/s       |
| http_req_blocked            | 1.4ms     | 700ns    | 1.6µs     | 267.82ms   | 3µs             | 5.3µs           | -      | -             |
| http_req_connecting         | 1.34ms    | 0s       | 0s        | 265.39ms   | 0s              | 0s              | -      | -             |
| http_req_duration           | 5.78ms    | 120.1µs  | 792.7µs   | 298.9ms    | 5.65ms          | 11.34ms         | -      | -             |
| { expected_response:true }  | 5.78ms    | 120.1µs  | 792.7µs   | 298.9ms    | 5.65ms          | 11.34ms         | -      | -             |
| http_req_failed             | -         | -        | -         | -          | -               | -               | 0.00%  | ✓ 0 ✗ 60000   |
| http_req_receiving          | 38.6µs    | 7.9µs    | 32.5µs    | 2ms        | 57.5µs          | 70.2µs          | -      | -             |
| http_req_sending            | 106.53µs  | 2.7µs    | 5.5µs     | 36.14ms    | 19.4µs          | 27µs            | -      | -             |
| http_req_tls_handshaking    | 0s        | 0s       | 0s        | 0s         | 0s              | 0s              | -      | -             |
| http_req_waiting            | 5.64ms    | 103µs    | 746.3µs   | 298.84ms   | 5.6ms           | 11.3ms          | -      | -             |
| http_reqs                   | -         | -        | -         | -          | -               | -               | 60000  | 987.586604/s  |
| iteration_duration          | 1s        | 1s       | 1s        | 1.51s      | 1s              | 1.01s           | -      | -             |
| iterations                  | -         | -        | -         | -          | -               | -               | 60000  | 987.586604/s  |
| vus                         | -         | -        | -         | max=1000   | -               | -               | 247    | min=247       |
| vus_max                     | -         | -        | -         | max=1000   | -               | -               | 1000   | min=1000      |

**Fastify**

| Metric                      | Average  | Minimum  | Median    | Maximum    | 90th Percentile | 95th Percentile | Count  | Rate          |
|-----------------------------|----------|----------|-----------|------------|-----------------|-----------------|--------|---------------|
| data_received               | -        | -        | -         | -          | -               | -               | 11 MB  | 181 kB/s      |
| data_sent                   | -        | -        | -         | -          | -               | -               | 4.8 MB | 79 kB/s       |
| http_req_blocked            | 1.39ms   | 600ns    | 1.6µs     | 293.67ms   | 3.4µs           | 6.4µs           | -      | -             |
| http_req_connecting         | 1.36ms   | 0s       | 0s        | 293.38ms   | 0s              | 0s              | -      | -             |
| http_req_duration           | 3.81ms   | 37.9µs   | 497.9µs   | 201.49ms   | 2.63ms          | 4.66ms          | -      | -             |
| { expected_response:true }  | 3.81ms   | 37.9µs   | 497.9µs   | 201.49ms   | 2.63ms          | 4.66ms          | -      | -             |
| http_req_failed             | -        | -        | -         | -          | -               | -               | 0.00%  | ✓ 0 ✗ 60000   |
| http_req_receiving          | 26.11µs  | 5.8µs    | 16.6µs    | 10.17ms    | 47.6µs          | 68µs            | -      | -             |
| http_req_sending            | 80.41µs  | 2.6µs    | 6.2µs     | 71.73ms    | 25.4µs          | 49µs            | -      | -             |
| http_req_tls_handshaking    | 0s       | 0s       | 0s        | 0s         | 0s              | 0s              | -      | -             |
| http_req_waiting            | 3.71ms   | 25.9µs   | 465.59µs  | 196.53ms   | 2.56ms          | 4.56ms          | -      | -             |
| http_reqs                   | -        | -        | -         | -          | -               | -               | 60000  | 990.430788/s  |
| iteration_duration          | 1s       | 1s       | 1s        | 1.44s      | 1s              | 1s              | -      | -             |
| iterations                  | -        | -        | -         | -          | -               | -               | 60000  | 990.430788/s  |
| vus                         | -        | -        | -         | max=1000   | -               | -               | 1000   | min=1000      |
| vus_max                     | -        | -        | -         | max=1000   | -               | -               | 1000   | min=1000      |

### Comparison

| Framework  | Average Duration (ms) | Median Duration (µs) | Maximum Duration (ms) | 90th Percentile (ms) | 95th Percentile (ms) | Count | Rate (req/s) |
|------------|-----------------------|----------------------|-----------------------|----------------------|----------------------|-------|--------------|
| Fastify    | 3.81                  | 497.9                | 201.49                | 2.63                 | 4.66                 | 60000 | 990.43       |
| ExpressJs  | 5.78                  | 792.7                | 298.9                 | 5.65                 | 11.34                | 60000 | 987.59       |
| ExpressoTS | 6.20                  | 802.1                | 403.08                | 2.93                 | 6.25                 | 59985 | 986.73       |
| NestJs     | 6.88                  | 895                  | 506.51                | 5.15                 | 6.84                 | 59959 | 983.43       

#### Performance Graphs

**Request Rate**

| Framework  | Request Rate (req/s)  |
|------------|-----------------------|
| Fastify    | ▮▮▮▮▮▮▮▮▮▮▮   |
| ExpressJs  | ▮▮▮▮▮▮▮▮▮▮▮   |
| Nest       | ▮▮▮▮▮▮▮▮▮▮     |
| ExpressoTS | ▮▮▮▮▮▮▮▮▮▮     |

**Average Request Duration**

| Framework  | Request Duration      |
|------------|-----------------------|
| Fastify    | ▮▮▮▮               |
| ExpressJs  | ▮▮▮▮▮▮            |
| ExpressoTS | ▮▮▮▮▮▮▮▮▮       |
| Nest       | ▮▮▮▮▮▮▮▮▮▮     |

![image](https://github.com/expressots/expressots/assets/4088378/2ca23c89-77aa-4f77-8c6b-c172e349a293)



### Conclusion

It's crucial to note that both frameworks leverage either Expressjs or Fastify under the hood. As such, their performances are inherently interrelated and are likely to exhibit similarities.

However, our intent is not to crown one framework as categorically superior to the other. Each framework comes with its own set of trade-offs, encapsulating both advantages and intrinsic costs. As you integrate more advanced functionalities or abstraction layers to simplify development processes, the performance characteristics may shift. What we aim to highlight is the importance of finding an optimal balance between performance and usability—this equilibrium is what defines an exceptional framework.

Moreover, while performance is undeniably a critical metric, it is by no means the sole consideration in the context of application development. Factors such as development velocity, ease of maintenance, and the range of available features are equally impactful. Therefore, when selecting a framework, it's imperative to undertake a comprehensive evaluation that accounts for both quantitative performance metrics and qualitative attributes like developer experience and ecosystem support.

In conclusion, making an informed choice of a framework involves a nuanced understanding of the unique requirements of your project and how each tool can best meet those needs. It is this multifaceted approach to framework selection that leads to sustainable and efficient application development.

### References

- The 2024 test's code is no longer kept. The current harnesses, servers and recorded runs are in [expressots/benchmark](https://github.com/expressots/benchmark).

Happy coding 🎉 🎉 🎉 