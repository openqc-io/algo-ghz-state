# GHZ State

> Create a three-qubit Greenberger-Horne-Zeilinger state (|000> + |111>) / sqrt(2), a maximally entangled multi-qubit state.

## At a glance

| | |
|---|---|
| Slug | `ghz-state` |
| Qubits | 3 |
| Industries | foundational |
| Techniques | gate |
| Difficulty | beginner |
| Computation model | gate |
| Access | `open` |
| License | Apache-2.0 |

## Circuit

```qasm
OPENQASM 2.0;
include "qelib1.inc";
qreg q[3];
creg c[3];
h q[0];
cx q[0], q[1];
cx q[0], q[2];
measure q -> c;
```

## How to run

### Python SDK

```python
from openqc import OpenQC

qc = OpenQC(api_key="oqc_...")           # see openqc.io → Settings → API Keys
result = qc.algorithm.run("ghz-state", input_data={})
print(result)
```

`input_data` is required (use `{}` if the algorithm takes no parameters).
`run()` polls until the job completes; pass `wait=False` to return the job id immediately.

### HTTP API

```bash
curl -X POST https://openqc.io/v1/jobs/algorithms/ghz-state/run \
  -H "Authorization: Bearer $OPENQC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"input_data": {}, "backend": "auto"}'
```

Returns a job id; poll `GET /v1/jobs/{job_id}` until `status=completed`.

### CLI

A dedicated `openqc algorithm run ...` command is on the roadmap (Phase 9). Until then, use the SDK or HTTP examples above.

## References

- https://en.wikipedia.org/wiki/Greenberger%E2%80%93Horne%E2%80%93Zeilinger_state

---
Maintained by the OpenQC team. See [CONTRIBUTING.md](https://github.com/openqc-io/algorithms-index/blob/main/CONTRIBUTING.md) for how to propose changes.
