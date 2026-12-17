<p align="center">
  <img src="assets/banner.png" alt="Spitzli Cloud Plugins — Build your own." width="100%" />
</p>

<p align="center">
  <a href="https://github.com/spitzli/cloud">Spitzli Cloud Core</a> ·
  <a href="https://github.com/cloud-plugin/template">Plugin template</a> ·
  <a href="https://buf.build/spitzli/cloud">Contracts on Buf</a> ·
  <a href="https://docs.spitzli.cloud">Documentation</a>
</p>

**[Spitzli Cloud](https://github.com/spitzli/cloud)** is an open-source,
self-hosted cloud built from plugins. It's a Vercel and Railway alternative
in Rust, growing into a self-hosted Google Cloud and WHMCS alternative.
The Core handles organizations, IAM, audit and the API. **Everything that
touches a real system is a plugin**, and this organization is where they
live.

> 🚧 **Spitzli Cloud is in active development.** Contracts and APIs still
> change. Plugin ideas, issues and pull requests are very welcome.

## Plugins

| Contract | Plugins |
| --- | --- |
| **hosting** | [Kubernetes](https://github.com/cloud-plugin/kubernetes) · [Docker](https://github.com/cloud-plugin/docker) |
| **builds** | [BuildKit](https://github.com/cloud-plugin/buildkit): container images from Git |
| **identity** | [Zitadel](https://github.com/cloud-plugin/zitadel): organizations, login and SSO |
| **queue** | [RabbitMQ](https://github.com/cloud-plugin/rabbitmq): durable event delivery |
| **domains** | [App Domains](https://github.com/cloud-plugin/app-domains): reservations, DNS verification and routing |
| **vm · dns · bucket** | [hetzner](https://github.com/cloud-plugin/hetzner): servers and DNS · [cloudflare](https://github.com/cloud-plugin/cloudflare): DNS, tunnels and EU R2 |
| **runner** | [dedicated-vm](https://github.com/cloud-plugin/dedicated-vm): one VM per offering instance, k3s and Helm |
| **examples** | [Project Status](https://github.com/cloud-plugin/project-status) (provider) · [Release Checklist](https://github.com/cloud-plugin/release-checklist) (UI-only) |

## Build your own

1. **Scaffold** with the [plugin template](https://github.com/cloud-plugin/template):
   `cloud-plugin new` gives you a working plugin with typed settings and
   a declarative UI.
2. **Implement a contract** with the [Provider SDK](https://github.com/cloud-plugin/sdk).
   The versioned Protobuf contracts are on [Buf](https://buf.build/spitzli/cloud):
   [hosting](https://buf.build/spitzli/hosting), [identity](https://buf.build/spitzli/identity),
   [queue](https://buf.build/spitzli/queue), [events](https://buf.build/spitzli/events) and more.
3. **Add UI** with [Spitzli UI](https://github.com/cloud-plugin/ui). UI-only
   plugins run in a sandbox.
4. **Test** against a disposable Core: `just test-plugin DIR PROVIDER`.

A plugin runs either as a Rust library inside Core or as its own gRPC
process. It can declare **feature switches**, so operators turn single
capabilities on or off, and **ownership markers**, so it never touches
resources it didn't create.

Docs: [plugin manifest and permissions](https://docs.spitzli.cloud/developers/plugin-manifest) ·
[configuration and UI](https://docs.spitzli.cloud/developers/plugin-configuration)

## License

The SDK, contracts and plugins here are **Apache-2.0**, so your plugin can
use any license. Spitzli Cloud Core is AGPL-3.0.
