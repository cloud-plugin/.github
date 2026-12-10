<p><img src="assets/spitzli-cloud.png" alt="Spitzli Cloud" width="72" height="72"></p>

# Spitzli Cloud Plugins

Providers, extensions, and developer tools for [Spitzli Cloud](https://spitzli.cloud/), the open-source cloud platform from Spitzli Development.

## Build a plugin

- [Plugin template and scaffolding CLI](https://github.com/cloud-plugin/template)
- [Plugin manifest and permissions](https://docs.spitzli.cloud/developers/plugin-manifest)
- [Plugin configuration and UI](https://docs.spitzli.cloud/developers/plugin-configuration)
- [Spitzli Cloud Core](https://github.com/spitzli/cloud)

## Greenfield providers and tooling

| Area | Repositories |
| --- | --- |
| Container runtimes | [Docker](https://github.com/cloud-plugin/docker), [Kubernetes](https://github.com/cloud-plugin/kubernetes) |
| Hosting services | [BuildKit](https://github.com/cloud-plugin/buildkit), [RabbitMQ](https://github.com/cloud-plugin/rabbitmq), [Zitadel](https://github.com/cloud-plugin/zitadel) |
| Examples | [Project Status](https://github.com/cloud-plugin/project-status), [Release Checklist](https://github.com/cloud-plugin/release-checklist) |
| Release snapshots | [Provider SDK](https://github.com/cloud-plugin/provider-sdk), [Spitzli UI](https://github.com/cloud-plugin/ui) |

The provider contracts, SDK and UI are developed in
[Spitzli Cloud Core](https://github.com/spitzli/cloud). Providers and examples
can pin the public snapshots as regular versioned dependencies.

## Earlier plugin repositories

| Area | Repositories |
| --- | --- |
| Hosting and compute | [Hosting](https://github.com/cloud-plugin/hosting), [LUMASERV](https://github.com/cloud-plugin/lumaserv-compute) |
| Databases | [PostgreSQL](https://github.com/cloud-plugin/postgres), [Neon](https://github.com/cloud-plugin/neon) |
| Data and backups | [Object Storage](https://github.com/cloud-plugin/object-storage), [Archives](https://github.com/cloud-plugin/archives) |
| Git and email | [GitHub Repository](https://github.com/cloud-plugin/github-repository), [Mail](https://github.com/cloud-plugin/mail), [Mail Relay](https://github.com/cloud-plugin/mail-relay) |
| Native plugin tooling | [SDK](https://github.com/cloud-plugin/sdk), [Echo Demo](https://github.com/cloud-plugin/echo-demo) |

Compatibility depends on the Core and plugin contract version. Each repository carries its own license and setup instructions.
