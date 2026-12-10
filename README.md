<!-- header:begin (generated from project metadata) -->
<h1 align="center">
  <img src="https://raw.githubusercontent.com/seb5594/Home-Assistant-Docker-Socket-Proxy-App/main/docker-socket-proxy/logo.png" alt="Docker Socket Proxy" width="360" height="90">
  <br>
  Docker Socket Proxy
</h1>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fseb5594%2FHome-Assistant-Docker-Socket-Proxy-App"><img src="https://img.shields.io/static/v1?label=Home%20Assistant&amp;message=Add%20app%20repository&amp;color=18BCF2&amp;logo=homeassistant&amp;logoColor=white&amp;style=for-the-badge" alt="Home Assistant" height="28"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-Docker-Socket-Proxy-App/releases/tag/v1.0.0"><img src="https://img.shields.io/static/v1?label=app%20version&amp;message=1.0.0&amp;color=1877A5&amp;style=for-the-badge" alt="app version" height="28"></a>
  <img src="https://img.shields.io/static/v1?label=image%20pulls&amp;message=10&amp;color=1877A5&amp;style=for-the-badge" alt="image pulls" height="28"><br>
  <img src="https://img.shields.io/static/v1?label=stage&amp;message=stable&amp;color=2F855A&amp;style=flat" alt="stage" height="20">
  <img src="https://img.shields.io/static/v1?label=arch%20%26%20size&amp;message=amd64%2020.2%20%C2%B7%20aarch64%2020.2%20%C2%B7%20armv7%2018.6%20%C2%B7%20armhf%2019.2%20%C2%B7%20i386%2020.0%20MiB&amp;color=157F71&amp;style=flat" alt="arch &amp; size" height="20">
  <a href="https://github.com/seb5594/home-assistant-base-multi-arch"><img src="https://img.shields.io/static/v1?label=base%20image&amp;message=3.25-2026.11.1&amp;color=1877A5&amp;style=flat" alt="base image" height="20"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-Docker-Socket-Proxy-App/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/seb5594/Home-Assistant-Docker-Socket-Proxy-App/ci.yml?branch=main&amp;label=checks&amp;style=flat" alt="checks" height="20"></a>
  <img src="https://img.shields.io/static/v1?label=runtime%20tests&amp;message=47%20passed&amp;color=2F855A&amp;style=flat" alt="runtime tests" height="20">
  <a href="https://github.com/seb5594/Home-Assistant-Apps/issues"><img src="https://img.shields.io/github/issues/seb5594/Home-Assistant-Docker-Socket-Proxy-App?label=issues&amp;style=flat" alt="issues" height="20"></a><br>
  <a href="https://paypal.me/seb5594"><img src="https://img.shields.io/static/v1?label=Support&amp;message=PayPal&amp;color=0070BA&amp;logo=paypal&amp;logoColor=white&amp;style=for-the-badge" alt="PayPal" height="24"></a>
  <a href="https://buymeacoffee.com/seb5594"><img src="https://raw.githubusercontent.com/seb5594/Home-Assistant-Apps/473dc258f963096745aac327df54950eb9b59066/.github/assets/support-beer.svg" alt="Buy me a beer" height="24"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-Apps#license"><img src="https://img.shields.io/github/license/seb5594/Home-Assistant-Docker-Socket-Proxy-App?label=license&amp;style=flat" alt="license" height="20"></a>
</p>
<!-- header:end -->

**🇬🇧 English** · [🇩🇪 Deutsch](README.de.md)

Read-only access to the Docker API over TCP, for Home Assistant. It is made for
[Monitor Docker](https://github.com/ualex73/monitor_docker), which can only talk to Docker through a
socket or a TCP port, and it keeps everything else out: no start, no stop, no logs, no shell.

The whole app is one small C file. It compiles to a static binary of roughly 40 KB and needs under 1 MB of
memory, so it is light enough for old 32-bit hardware as well.

## Quick start

1. Add the [app repository](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fseb5594%2FHome-Assistant-Apps)
   and install **Docker Socket Proxy**.
2. On the **Info** tab, turn **Protection mode** off and start the app.
3. Tell Monitor Docker where to find it (the hostname is shown on the Info tab):

   ```yaml
   monitor_docker:
     - name: Docker
       url: http://a0d7b954-docker-socket-proxy:5594
       switchenabled: false
   ```

Every option, the list of allowed endpoints and troubleshooting are in the [app documentation](docker-socket-proxy/DOCS.md).

## Why Protection mode has to be off

Home Assistant only mounts the Docker socket into an app when `docker_api` is set **and** Protection mode is
off. The Supervisor enforces this, so no app can work around it. What this app does instead is shrink the
exposure: the socket stays inside the app, and the outside only gets a short allowlist of `GET` endpoints.

## How it stays read-only

For every connection the proxy reads one HTTP request and checks it:

- Only `GET` and `HEAD` pass. Everything else gets `405`.
- The path must be one of a handful of status endpoints (list, details and stats of containers, events, version,
  info, images). Everything else gets `403`. Logs, archive, export, exec and attach are not on the list because a
  plain `GET` on them can read files or open a shell in a container.
- Only method, path and query are forwarded, in a request the proxy builds itself. Client headers and bodies are
  dropped, so request smuggling has nothing to work with.

The checks are covered by [`runtime.sh`](.github/tests/runtime.sh), which runs against the built image in CI and
also tries malformed and hostile requests.

## Supported architectures

`amd64`, `aarch64`, `armv7`, `armhf` and `i386`. The legacy architectures are built on
[the multi-architecture base image](https://github.com/seb5594/home-assistant-base-multi-arch), because the
official Home Assistant base images dropped them.

## Building by hand

```bash
docker build -t docker-socket-proxy docker-socket-proxy/
docker run --rm --entrypoint bash -v "$PWD/.github/tests/runtime.sh:/runtime.sh:ro" docker-socket-proxy /runtime.sh
```

The program itself is [`proxy.c`](docker-socket-proxy/proxy.c); `gcc proxy.c -o proxy` is all it takes.

<!-- support:begin (generated, shared text) -->
## Say thanks ☕

I spend a lot of my free time building these projects because I genuinely enjoy turning new Home Assistant ideas into something useful and sharing them with the community. Many of the smart home gadgets I buy end up here sooner or later – preferably local and cloud-free! As much as I enjoy it, there is still a lot of time and work behind each project.

If you like one of my projects or it makes your everyday life a little easier, a GitHub star ⭐, feedback or a hot drink for my next sleepless night would mean a lot to me. Every bit of support keeps me motivated to bring more ideas to life!

[![PayPal](https://img.shields.io/static/v1?label=Support&message=PayPal&color=0070BA&logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/seb5594) [![Buy me a beer](https://raw.githubusercontent.com/seb5594/Home-Assistant-Apps/473dc258f963096745aac327df54950eb9b59066/.github/assets/support-beer.svg)](https://buymeacoffee.com/seb5594)
<!-- support:end -->

<!-- license:begin (generated from the license file) -->
## License

[![license](https://img.shields.io/static/v1?label=license&message=MIT&color=5B6770&style=flat)](LICENSE)

Published under the [MIT License](LICENSE).
<!-- license:end -->
