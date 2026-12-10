# Echo Protocol

A state-based agent harness. Instead of carrying a growing conversation transcript, Echo keeps a persistent task tree and runs the model once per task, giving each invocation a bounded, windowed brief of the tree around that task.

Status: specification only. See [specs/spec.md](specs/spec.md).
