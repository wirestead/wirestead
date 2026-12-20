# v0.10.2 release status

Checked on **2026-12-20**, four weeks after publication. This is a dated
publication snapshot, separate from the reusable
[release checklist](release_checklist.md). A merged packaging PR, a successful
publisher and an installable registry package are different evidence stages.

v0.10.2 is a bug-fix and performance release: idle expiries queued before the
timer was re-armed (#726), a max-length `LineFramer` line whose delimiter is
split across reads (#727), `reset()` from `on_message()` in the line and
length-prefix framers (#728), and geometric growth of the receive staging
buffer (#725). No API was removed or changed.

## Published and merged

| Surface | Verified state | Evidence |
| --- | --- | --- |
| C++ core | v0.10.2 tagged on 2026-11-21 at `8156f483c19d453faddc8fbcd1c079a9ac586ad9`; the release workflow succeeded that day and the GitHub release was published on 2026-11-22 01:49 UTC with eight assets. The CHANGELOG dates the release 2026-11-21, the tag date | [Release](https://github.com/wirestead/wirestead/releases/tag/v0.10.2), [release workflow](https://github.com/wirestead/wirestead/actions/runs/44873940275), [vcpkg package test](https://github.com/wirestead/wirestead/actions/runs/44873940271), [release PR #735](https://github.com/wirestead/wirestead/pull/735) |
| Python | 0.10.2 pins core v0.10.2; GitHub release published on 2026-11-22. PyPI serves 0.10.2 as the latest version with 21 files, uploaded at 2026-11-22 02:25 UTC, which matches the second `Publish to PyPI` run. Every wheel, Ubuntu 20.04-26.04 smoke and consumer-smoke job in it succeeded | [Pin/release PR #87](https://github.com/wirestead/wirestead-python/pull/87), [release](https://github.com/wirestead/wirestead-python/releases/tag/v0.10.2), [release assets](https://github.com/wirestead/wirestead-python/actions/runs/44973763778), [PyPI publication](https://github.com/wirestead/wirestead-python/actions/runs/44975128415) |
| Examples | Source pin and CI core checkout advanced to v0.10.2 | [PR #24](https://github.com/wirestead/wirestead-examples/pull/24) |
| Container | Default core ref advanced to v0.10.2; image workflow succeeded | [PR #19](https://github.com/wirestead/wirestead-container/pull/19), [workflow](https://github.com/wirestead/wirestead-container/actions/runs/44874443689) |
| ROS adapter workspace | Core source pin advanced to v0.10.2; adapter remains at 0.1.0 | [PR #18](https://github.com/wirestead/wirestead-ros/pull/18), [CI](https://github.com/wirestead/wirestead-ros/actions/runs/44875081599) |
| ROS bloom | 0.10.2-1 released for Jazzy and Humble: release, debian (noble, bookworm, jammy) and rpm tags exist in the release repository, and both `distribution.yaml` files on rosdistro `master` list `0.10.2-1`. Both PRs merged on 2026-11-22 | [Jazzy #55721](https://github.com/ros/rosdistro/pull/55721), [Humble #55722](https://github.com/ros/rosdistro/pull/55722), [release repository](https://github.com/ros2-gbp/wirestead-release) |
| vcpkg | Port 0.10.2 merged on 2026-11-23; `versions/w-/wirestead.json` on microsoft/vcpkg `master` lists 0.10.2 first | [microsoft/vcpkg#55236](https://github.com/microsoft/vcpkg/pull/55236) |
| Benchmark | Results published for the exact v0.10.2 core tag on Jetson Orin Nano Super, measured at 2026-11-22 01:56 UTC. See [Benchmark](#benchmark) below | [Benchmark release](https://github.com/wirestead/wirestead-benchmarks/releases/tag/benchmark-wirestead-v0.10.2), [workflow](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44973394612) |
| Documentation | No wirestead-docs change was made for v0.10.2. The CHANGELOG lists no new or changed API, so none was expected; this review did not rerun `check_docs_coverage.sh` or `check_docs_compile.sh` against the tag | - |

## Downstream distribution still to verify

| Surface | Verified state | Remaining evidence or dependency |
| --- | --- | --- |
| ROS Jazzy and Humble binaries | **Unverified.** Metadata is merged (above), but `packages.ros.org` could not be reached from this review's environment, so neither `ros-testing` nor the main repository was checked for `0.10.2-1` | Check both apt repositories for `ros-jazzy-wirestead` and `ros-humble-wirestead` 0.10.2-1 |
| Conan Center | The new-recipe [PR #30653](https://github.com/conan-io/conan-center-index/pull/30653) is still open; last updated on 2026-10-29, so it still carries 0.10.1. By the checklist policy from #736, routine bumps are no longer pushed to it while it is open | Maintainer review and merge; this is not a published Conan Center package |
| Rolling | Not in rosdistro `rolling/distribution.yaml`; the checklist plans it after the Ubuntu 26.04 CI rows (#739, on `main`, unreleased) | A later release |

The vcpkg PR was not rebuilt locally for this snapshot; its merge and the
upstream version database are the evidence.

A vcpkg maintainer left a non-blocking note on #55236: the static pkg-config
file still emits `-lboost_system`, which breaks with Boost 1.89+ (no
Boost.System stub). #739 fixes this on `main`; the port needs the next release
to pick it up. This was relayed from an earlier check and not re-read here.

## Benchmark

### #725 itself

The geometric-growth numbers are the PR's own microbenchmark: real
`prepare_receive()` with `LineFramer`, one frame fed in 64 KiB reads, MSVC
Release, heap bytes counted through `operator new`. They were **not reproduced**
for this snapshot, and they come from Windows, not the Orin reference platform.

| Frame | Before | After |
| --- | --- | --- |
| 256 KiB | 9.3 MiB / 2.8 ms | 2.2 MiB / 1.0 ms |
| 1 MiB (default limit) | 139 MiB / 63 ms | 26.6 MiB / 7.3 ms |
| 4 MiB | 2,188 MiB / 746 ms | 394 MiB / 87 ms |
| 8 MiB | 8,728 MiB / 2,615 ms | 1,556 MiB / 320 ms |

The regression test added with it (`test_bounded_receive_growth.cc`) requires a
1 MiB frame to stage in under 64 MiB; it failed on the old code with
143,686,519 bytes. Source: [PR #725](https://github.com/wirestead/wirestead/pull/725).

**The wirestead-benchmarks suite does not exercise #725.** Its servers and
clients install no built-in framer (`tcp_load_latency.cpp` says so explicitly),
and `prepare_receive()` returns before the staging-buffer code when there is no
built-in framer. Its payloads are also at most 64 KiB. No benchmark run, release
or controlled, measures the #725 path on the Orin.

### v0.10.2 release benchmark against v0.10.1

Same board, same workflow, three runs per cell, medians from the two benchmark
releases.

- **Throughput (received MiB/s):** 32 of 34 cells are within 10% of v0.10.1.
  The two outside are both higher: TCP besteffort 256 B (150%) and UDS
  besteffort 16384 B (113%).
- **Latency p50:** all 15 cells within 10% (95% to 107%).

The TCP 256 B case, the cell v0.10.1 flagged as low:

| TCP 256 B | v0.10.0 | v0.10.1 | v0.10.2 |
| --- | --- | --- | --- |
| besteffort received MiB/s | 116.94 | 84.35 | 126.69 |
| reliable received MiB/s | 83.40 | 84.56 | 88.47 |
| echo latency p50 / p99 (us) | - | 139 / 169 | 139 / 174 |

Besteffort 256 B is back above v0.10.0 and inside the 82-142 MiB/s spread of
v0.10.0's own repeats recorded in the
[v0.10.1 status](release_status_v0.10.1.md). Since the benchmark does not reach
the #725 code, this rise should **not** be credited to #725; it is most likely
the same run-to-run spread. That is an inference: no controlled ABBA comparison
of v0.10.1 against v0.10.2 was run, and the v0.10.1 controlled comparison did
not cover 256 B either. TCP reliable 1024 B (327.69 MiB/s) stays near v0.10.1
(339.38) and below v0.10.0's single run (486.59), still inside the 327-495
spread noted for v0.10.1.

### Controlled runs on 2026-11-22

Eight Controlled Orin Comparison runs followed the release
([PR #26](https://github.com/wirestead/wirestead-benchmarks/pull/26) calls
them the v0.10.2 latency bisect). Their logs show baseline v0.9.6 against
v0.10.0 and six commits from September 2026 (#654, #655, #656, #669, #685,
#687), with payloads 64 B, 1 KiB and 4 KiB. They bisect a change between v0.9.6
and v0.10.0; none compares v0.10.1 with v0.10.2, none includes 256 B, and none
contains #725. Their results exist only as run artifacts, which this review
could not download, so they are **not summarised here**. Runs:
[44980348742](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44980348742),
[44980398456](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44980398456),
[44981788086](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44981788086),
[44981820270](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44981820270),
[44983109475](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44983109475),
[44983148615](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44983148615),
[44984521323](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44984521323),
[44984554497](https://github.com/wirestead/wirestead-benchmarks/actions/runs/44984554497).

## Unreleased on `main` since v0.10.2

Boost 1.89+ and Ubuntu 26.04 builds (#739), the raised compiler floor
for `std::source_location` (#737), ROS 2 apt packages as an install path (#740), the Conan PR policy
(#736) and weekly vcpkg baseline bumps. None has a CHANGELOG entry yet.
