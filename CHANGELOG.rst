^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package wirestead
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Wirestead is not a ROS package by origin; ``package.xml`` was added in v0.9.4
so the library can be released into a ROS distribution. This file exists for
the ROS release tooling, which reads reStructuredText. ``CHANGELOG.md`` remains
the full changelog and covers every release, including the ones before this
file existed.

0.10.3 (2026-12-20)
-------------------
* Fix configuring against Boost 1.89+ (Ubuntu 26.04), which no longer ships
  the Boost.System stub library: the ``system`` component is now optional in
  the build and in ``wiresteadConfig.cmake``.
* Drop the ``libboost-system-dev`` dependency; ``libboost-dev`` is enough.
* Require GCC 11+, Clang 15+ or MSVC 2022 at configure time. GCC 10 and
  Clang 14 already failed in the build because of ``std::source_location``.
* Document installing from the ROS 2 apt repository.
* Contributors: Jinwoo Sung

0.10.2 (2026-11-21)
-------------------
* Fix an idle timeout closing a connection immediately after data that arrived
  before the deadline, when the expiry was already queued as the timer was
  re-armed.
* Fix ``LineFramer`` dropping a line of exactly ``max_length`` when its
  multi-byte delimiter is split across reads.
* Fix out-of-range reads in ``LineFramer`` and ``LengthPrefixFramer`` when
  ``reset()`` is called from ``on_message()``.
* Grow the receive staging buffer geometrically instead of reallocating on
  every 4 KiB step.
* Contributors: Jinwoo Sung

0.10.1 (2026-10-29)
-------------------
* Fix heap corruption on Windows ARM64 when ``TcpClient::get_executor()`` runs
  concurrently with ``start()``: it now returns the client's strand instead of
  copying the socket's executor while that socket is replaced.
* Fix an intermittent segfault at process exit when a running wrapper is
  destroyed or move-assigned over while a callback holds the last reference.
* Add opt-in Linux serial ``keep_dtr_on_close()``, which retains DTR across
  close and reopen by clearing HUPCL. The default close policy is unchanged.
* Contributors: Jinwoo Sung

0.10.0 (2026-10-02)
-------------------
* Breaking: send and broadcast methods return structured ``SendResult`` /
  ``FanoutResult`` instead of ``bool``, and ABI changed. Rebuild all dependents.
* Breaking: invalid settings are rejected instead of clamped; ``stop()`` from a
  callback only requests shutdown, while outside callers wait for completion.
* Breaking: the Unilink compatibility layer (``unilink`` CMake package,
  ``unilink.pc``, ``include/unilink/``) is removed.
* Add per-request send accounting for every transport and bounded built-in
  receive storage.
* Lower the minimum spdlog version to 1.8.
* Contributors: Jinwoo Sung

0.9.6 (2026-08-30)
------------------
* Install ``package.xml`` to ``share/wirestead/``, so the Debian carries its
  package manifest rather than none, as every released plain-CMake ROS package
  does.
* Declare Boost as a build-time dependency only, and narrow it from
  ``libboost-all-dev`` to ``libboost-dev`` and ``libboost-system-dev``. Asio and
  System are header-only, so the library has no Boost runtime dependency.
* Add getters for the backpressure threshold and strategy on every transport.
* Fix ``set_io_thread_init()`` being unreachable through the umbrella header.
* First release a Bloom-generated Debian is discoverable from; v0.9.5 predates
  both packaging fixes.
* Contributors: Jinwoo Sung

0.9.5 (2026-08-16)
------------------
* Lower the minimum Boost version to 1.74, which is what Ubuntu 22.04 supplies,
  so the library builds on ROS 2 Humble and on RHEL 9.
* Build tests only when asked. ``WIRESTEAD_BUILD_TESTS`` now defaults to OFF, so
  a package build no longer downloads GoogleTest at configure time.
* First release a ROS build farm can build; v0.9.4 predates both changes.
* Contributors: Jinwoo Sung

0.9.4 (2026-08-16)
------------------
* Add optional TLS for the TCP client and server, off by default.
* Add UDP multicast group membership.
* Add a process-wide io thread init hook for scheduling policy and affinity.
* Add serial RS-485 mode, modem control lines, low-latency mode and a receive
  watchdog.
* Add a length-prefixed framer, which unlike the pattern framer can carry an
  arbitrary binary payload.
* Add arrival timestamps and a silence signal to the message and stats API.
* Add per-client stats on the servers.
* Fix server counters being destroyed with the session that produced them, and
  a peak queue depth reported as a sum.
* First release carrying ``package.xml``; the ROS build type is plain CMake.
* Contributors: Jinwoo Sung
