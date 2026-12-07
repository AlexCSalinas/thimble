
# thimble

E2B-style sandboxes on a MacBook. Each sandbox is a small Linux microVM running
on Apple's Virtualization.framework, managed by a Go server that speaks enough
of E2B's API for the regular `e2b` Python SDK to work against it.

I built this to learn how agent sandboxes work under the hood. E2B uses
Firecracker, which doesn't run on Apple Silicon, so this goes through
Virtualization.framework instead.

It can create, pause/resume and fork sandboxes, and it enforces per-sandbox
network rules (allow/deny by IP or domain). The E2B SDK's own test suite
passes 112 of its 114 tests.

## running it

Needs an Apple Silicon Mac and Go.

```
make          # builds everything, downloads the Alpine kernel/rootfs
make serve    # starts the API on :3000
make smoke    # in another terminal: runs a quick end-to-end test through the SDK
```

`make boot` gives you a shell inside a single VM.

## notes

NOTES.md has the design decisions, how they compare to what E2B does on Linux,
and the numbers I measured on my laptop (8 GB M2).

This is a learning project. It runs on one machine with one template, and
there's no GPU support.
