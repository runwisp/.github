<div align="center">

<img alt="RunWisp logo" src="https://raw.githubusercontent.com/runwisp/runwisp/main/packages/ui/static/runwisp_c.svg" width="110">

# RunWisp

**Self-hosted developer infrastructure that runs on your own machines — no signup required, no telemetry.**

[Website](https://runwisp.com) · [Documentation](https://docs.runwisp.com) · [Flagship repo](https://github.com/runwisp/runwisp)

</div>

---

We build self-hosted tools for people who run their own servers — the kind you drop on a VPS, a Raspberry Pi, or into a Docker image and run yourself. No accounts, no phone-home, no external services required to get the full value; connecting anything to the network is your choice, never a requirement.

RunWisp is built and maintained by **[PoppyCake, s.r.o.](https://poppycake.eu)**

### What we care about

- **See exactly what ran** — every run's exit code, duration, timestamps, and full output, captured, browsable, and streamed live.
- **Self-hosted and offline-complete** — runs on your own hardware and works with the NIC unplugged; hosting is a convenience, never a requirement.
- **Boring in production** — predictable resource use, graceful shutdown, recoverable after a crash or `kill -9`.
- **For the individual and the small team** — no artificial limits, no enterprise gating of the basics.

### What's here

**[runwisp/runwisp](https://github.com/runwisp/runwisp)** — our flagship, and fully open source: a self-hosted replacement for `crond` **and** `supervisord`, with a web dashboard, terminal UI, REST API, live log streaming, and persistent run history.

**[runwisp/station](https://github.com/runwisp/station)** — RunWisp Station, a self-hosted cron dashboard and job scheduler for many servers. The daemons dial out to it, so your servers need no open ports or SSH keys. Free to self-host, Fair Source.

Docs live at **[docs.runwisp.com](https://docs.runwisp.com)**. Found a bug or have an idea? **[Open an issue](https://github.com/runwisp/runwisp/issues).**

---

<div align="center">

Built by [PoppyCake, s.r.o.](https://poppycake.eu) · [runwisp.com](https://runwisp.com)

</div>
