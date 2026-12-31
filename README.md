<img src="assets/banner-b.svg" alt="Two rulers, score and work, drifting further out of line" width="100%">

# AI evaluation and infrastructure engineering

I build evaluation tools, reproducible benchmarks, and infrastructure workflows in Python and Go. My focus is evaluation integrity: whether a score measures the work, whether a resumed run is still the same experiment, and whether a failure belongs to the model or to the environment.

[Research and evidence](https://deavgprime.github.io/) · [Technical reports](https://deavgprime.github.io/research/) · [Portfolio](https://dev.haawk.me/)

## Upstream contributions

For each change I reproduce the failure, isolate the cause, and test the fix against regression cases.

| Project | Highlights | My work |
| --- | --- | --- |
| [Inspect Scout](https://github.com/meridianlabs-ai/inspect_scout) | Preserved CSV validation identifiers, added an `all` reducer, and fixed and extended `scout scan` options. | [PRs](https://github.com/search?q=is%3Apr+author%3Adeavgprime+repo%3Ameridianlabs-ai%2Finspect_scout+created%3A%3E2026-11-09&type=pullrequests) · [Issues](https://github.com/search?q=is%3Aissue+author%3Adeavgprime+repo%3Ameridianlabs-ai%2Finspect_scout+created%3A%3E2026-11-09&type=issues) |
| [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) | Fixed MCP tools lost after the first tools/list page and a math() scorer crash on over-length output; reported scoring bugs. | [PRs](https://github.com/search?q=is%3Apr+author%3Adeavgprime+repo%3AUKGovernmentBEIS%2Finspect_ai&type=pullrequests) · [Issues](https://github.com/search?q=is%3Aissue+author%3Adeavgprime+repo%3AUKGovernmentBEIS%2Finspect_ai&type=issues) |
| [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) | Stopped duplicate calendar events from earning full reward in the verifier. | [PRs](https://github.com/search?q=is%3Apr+author%3Adeavgprime+repo%3ANVIDIA-NeMo%2FGym&type=pullrequests) · [Issues](https://github.com/search?q=is%3Aissue+author%3Adeavgprime+repo%3ANVIDIA-NeMo%2FGym&type=issues) |
| [vLLM](https://github.com/vllm-project/vllm) | Fixed multimodal cache hashing for video frames ([merged PR #67561](https://github.com/vllm-project/vllm/pull/67561)); also reported serving bugs and reviewed an audio benchmark fix. | [PRs](https://github.com/search?q=is%3Apr+author%3Adeavgprime+repo%3Avllm-project%2Fvllm&type=pullrequests) · [Issues](https://github.com/search?q=is%3Aissue+author%3Adeavgprime+repo%3Avllm-project%2Fvllm&type=issues) |

More contributions are tracked live on my [portfolio](https://dev.haawk.me/#open-work).

## Agent environments

| Project | What it does |
| --- | --- |
| [GlobalStack](https://github.com/haawklabs/globalstack) | An open source local cloud emulator, starting with Azure. It runs on your machine and is built for testing infrastructure code and evaluating AI agents, with role checks, fault injection and built-in grading. I created and maintain it. |
| [Afterstate](https://github.com/haawklabs/afterstate) | Checks whether an execution environment really keeps its reset or process-clone contract. It plants owned markers (hidden files, shared memory, message queues, an unlinked file descriptor, a live helper service), runs the operation, and reports what survived, never counting missing evidence as a clean reset. Built in Go with Python integrations for the documented Inspect and Harbor versions. |

## Tools and libraries

| Project | What it does |
| --- | --- |
| [flightrec](https://github.com/haawklabs/flightrec) | A flight recorder for Go's `log/slog`: it keeps full debug logs for requests that fail and writes one line for healthy ones, with gRPC, OpenTelemetry, cross-service and crash-recovery modules. I created and maintain it. |

## Other projects

| Project | What it does |
| --- | --- |
| [Countertrace](https://github.com/deavgprime/countertrace) | Compared transcript, Git diff and system-state monitoring. State caught 50/86 historically successful attacks, compared with 82/86 for the hardened transcript. Adding state did not improve the catch count. [Report and limitations](https://deavgprime.github.io/research/countertrace/). |
| [Temperature-zero reproducibility](https://github.com/deavgprime/temp-zero) | Measured output changes across CPU serving configurations for one quantized model. Code and raw outputs are public; results do not establish behavior for GPUs or hosted APIs. |
| [IaC Eval Bench](https://github.com/deavgprime/iac-eval-bench) | A benchmark for model-generated Kubernetes configuration: strict schema validation, 50 rubric checks across six tasks, resumable runs, and a scoring audit with regression cases. |
| [Lineage](https://github.com/deavgprime/lineage) | Drafts due-diligence files for corporate onboarding at a bank operating in the UK and the UAE. Every statement links to its source record, an analyst approves each file, and every step goes into an audit log. Built with Python and FastAPI, with evals, GCP Terraform and a Helm chart. |

[Selected merged upstream contributions, roles and source links](https://deavgprime.github.io/#contributions).

## Writing

- [What exactly are AI evals?](https://dev.to/deavgprime/what-exactly-are-ai-evals-775)
- [Before scoring a model, test the evaluator](https://dev.to/deavgprime/before-scoring-a-model-test-the-evaluator-3noi)
- [Resuming an eval without changing the experiment](https://dev.to/deavgprime/resuming-an-eval-without-changing-the-experiment-c8d)
- [Passing once is not the same as being reliable](https://dev.to/deavgprime/passing-once-is-not-the-same-as-being-reliable-abo)
- [When a higher eval score means worse work](https://dev.to/deavgprime/when-a-higher-eval-score-means-worse-work-3npf)
- [Did the model fail, or did the environment?](https://dev.to/deavgprime/did-the-model-fail-or-did-the-environment-403f)
