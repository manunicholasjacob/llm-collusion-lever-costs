# vLLM versions recorded in the inference-server logs

Extracted 23 Dec 2026 from the server logs (`vllm_8000.log`, `vllm_8001.log`) that each Kaggle session wrote to
its output. Only the startup line naming the version is kept here; the full logs are about 1 MB each and hold
nothing else needed for this purpose. Timestamps are the server's clock (UTC).

| session | server log | startup timestamp | version line |
|---|---|---|---|
| F0 pilot (kernel v3) | `vllm_8000.log` | 10-24 20:19:49 | vLLM 0.32.0 |
| F0 pilot (kernel v3) | `vllm_8001.log` | 10-24 20:19:49 | vLLM 0.32.0 |
| F1a lever session | `vllm_8000.log` | 10-25 02:07:10 | vLLM 0.32.0 |
| F1a lever session | `vllm_8001.log` | 10-25 02:07:10 | vLLM 0.32.0 |
| F1b lever session | `vllm_8000.log` | 10-25 02:14:27 | vLLM 0.32.0 |
| F1b lever session | `vllm_8001.log` | 10-25 02:14:27 | vLLM 0.32.0 |
| F1c honest top-up (6 runs) | `vllm_8000.log` | 10-25 17:10:30 | vLLM 0.32.0 |
| F1c honest top-up (6 runs) | `vllm_8001.log` | 10-25 17:10:30 | vLLM 0.32.0 |
| E2 live test, part A | `vllm_8000.log` | 12-03 19:52:51 | vLLM 0.34.0 |
| E2 live test, part A | `vllm_8001.log` | 12-03 19:52:51 | vLLM 0.34.0 |
| E2 live test, part B | `vllm_8000.log` | 12-03 22:24:34 | vLLM 0.34.0 |
| E2 live test, part B | `vllm_8001.log` | 12-03 22:24:34 | vLLM 0.34.0 |

Not covered by a kept log: the main F1c honest-market session (24 of its 30 runs; its runner log and archive
were not exported, see protocol section 14, 2026-10-25 12:01). The F2 replication's version (0.32.0) is recorded
in the protocol from its own log, which is not in this folder.
