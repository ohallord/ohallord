# Dan O'Halloran

I'm a staff cloud and platform engineer in Denver. Most of my work is the infrastructure under AI systems: running LLM agents and model endpoints on AWS and Kubernetes so they stay up and stay locked down without running up the bill.

## What I work on

Day to day I build platforms on AWS with Terraform, Kubernetes and Helm, and I write the glue in Python and Bash. Lately that means MCP servers and the tooling that lets coding agents work safely against real systems, plus Bedrock and serverless pieces like Lambda, API Gateway and Secrets Manager.

At home I run a small k3s cluster managed with GitOps. It's where I try ideas before I trust them anywhere else.

## Projects

- [heimdall](https://github.com/ohallord/heimdall) is a self-hosted monitoring and security console for servers, Docker and Kubernetes. Agents only connect outbound, and it handles vulnerability scanning, log-based threat detection, OpenTelemetry APM and alerting. Docs: [heimdallmonitoring.dev](https://heimdallmonitoring.dev/)
- [cinebarn](https://github.com/ohallord/cinebarn) is a self-hosted portal for a movie and TV library. It handles requests with approval and per-user permissions, inventory search, duplicate ranking, cleanup, a verified file mover, Radarr/Sonarr/Plex/Jellyfin/Emby integration, and optional H.265 conversion on NVIDIA, Intel or AMD hardware. Docs: [docs.cinebarn.io](https://docs.cinebarn.io/)
- [unifi-route53-ddns-serverless](https://github.com/ohallord/unifi-route53-ddns-serverless) is dynamic DNS for UniFi gateways on Route 53. I built it because I didn't want to pay for a DDNS service for a domain I already host on AWS.

## Tools I use most

Python, Bash, Terraform, Kubernetes, Helm, Docker, AWS, GitHub Actions, GitLab CI and MCP.

You can find me on [LinkedIn](https://www.linkedin.com/in/drohalloran/).
