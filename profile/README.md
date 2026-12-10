<p><img src="assets/spitzli-cloud.png" alt="Spitzli Cloud" width="72" height="72"></p>

# Spitzli Cloud Plugins

Providers, extensions, and developer tools for [Spitzli Cloud](https://spitzli.cloud/), the open-source cloud platform from Spitzli Development.

## Build a plugin

- [Plugin template and scaffolding CLI](https://github.com/cloud-plugin/template)
- [Spitzli Cloud Protobuf contracts on Buf](https://buf.build/spitzli/cloud)
- [Plugin manifest and permissions](https://docs.spitzli.cloud/developers/plugin-manifest)
- [Plugin configuration and UI](https://docs.spitzli.cloud/developers/plugin-configuration)
- [Spitzli Cloud Core](https://github.com/spitzli/cloud)

## Greenfield providers and tooling

| Area | Repositories |
| --- | --- |
| Container runtimes | [Docker](https://github.com/cloud-plugin/docker), [Kubernetes](https://github.com/cloud-plugin/kubernetes) |
| Hosting services | [BuildKit](https://github.com/cloud-plugin/buildkit), [RabbitMQ](https://github.com/cloud-plugin/rabbitmq), [Zitadel](https://github.com/cloud-plugin/zitadel) |
| Domains and routing | [App Domains](https://github.com/cloud-plugin/app-domains) |
| Examples | [Project Status](https://github.com/cloud-plugin/project-status), [Release Checklist](https://github.com/cloud-plugin/release-checklist) |
| Release snapshots | [Provider SDK](https://github.com/cloud-plugin/sdk), [Spitzli UI](https://github.com/cloud-plugin/ui) |

The provider contracts, SDK and UI are developed in
[Spitzli Cloud Core](https://github.com/spitzli/cloud). Providers and examples
can pin the public snapshots as regular versioned dependencies.
