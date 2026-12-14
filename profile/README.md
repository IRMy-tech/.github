### IRMy — self-hosted on-call & incident response

Alerts from any monitoring tool → on-call → escalation → incident → postmortem.
Runs on your infrastructure. Free for internal use, no per-seat fees.

[Website](https://irmy.tech) ·
[Docs](https://irmy.tech/docs/1.0.0/introduction/first-steps) ·
[Try it (Docker Compose)](https://github.com/IRMy-tech/compose) ·
[Helm chart](https://github.com/IRMy-tech/helm)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/alerts.png">
  <img src="./assets/dark/alerts.png" alt="IRMy alerts list with an open P1 alert">
</picture>

#### Why IRMy

Built for SRE, DevOps and platform teams leaving **Opsgenie** or **Grafana OnCall OSS**
who want to keep on-call in-house.

- **Any monitoring tool** — a visual pipeline maps any webhook payload; dry-run it on a sample.
- **On-call** — rotations, overrides, escalation chains, inherited per service.
- **Less noise** — deduplication and silence rules at four levels.
- **Incidents** — roles, timeline, action items, postmortems with review and approval.
- **Analytics** — MTTA, MTTR, false-positive rate, flapping, alert-to-incident conversion.
- **Integrations** — email built in, Slack and more as plugins, SMS/voice via your provider.
- **Automation** — API for service accounts, Terraform provider, plugin SDK (MIT).
- **Access** — SSO (OIDC), roles, per-service access, full audit log.

#### Try it in 2 minutes

```bash
git clone https://github.com/IRMy-tech/compose.git irmy-compose
cd irmy-compose && cp .env.example .env
docker compose up -d
# open http://localhost:8080 and sign up — the first user becomes the owner
```

For production, use the [Helm chart](https://github.com/IRMy-tech/helm).

<table>
<tr>
<td width="50%"><picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/oncall.png">
  <img src="./assets/dark/oncall.png" alt="On-call schedule with rotations and an override">
</picture><br><b>On-call</b> — rotations, overrides, effective schedule</td>
<td width="50%"><picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/pipeline.png">
  <img src="./assets/dark/pipeline.png" alt="Alert pipeline routing by label">
</picture><br><b>Pipelines</b> — map any webhook, route by its fields</td>
</tr>
<tr>
<td width="50%"><picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/incident.png">
  <img src="./assets/dark/incident.png" alt="Incident with roles, action items and timeline">
</picture><br><b>Incidents</b> — roles, action items, timeline</td>
<td width="50%"><picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/analytics.png">
  <img src="./assets/dark/analytics.png" alt="Incident analytics dashboard">
</picture><br><b>Analytics</b> — volume, MTTR, MTTA, post-mortems</td>
</tr>
</table>

#### Repositories

| Repo | What |
|---|---|
| [compose](https://github.com/IRMy-tech/compose) | Single-machine install for evaluation |
| [helm](https://github.com/IRMy-tech/helm) | Production install on Kubernetes |
| [terraform-provider-irmy](https://github.com/IRMy-tech/terraform-provider-irmy) | Manage IRMy as code |
| [irmy-sdk](https://github.com/IRMy-tech/irmy-sdk) | Build your own plugins (MIT) |
| [extensions](https://github.com/IRMy-tech/extensions) | Plugin catalog |

#### Licensing

Platform services and catalog plugins: **PolyForm Internal Use 1.0.0** — free to run and modify
inside your organisation. SDK and shared libraries: **MIT** — build, publish and sell your own
integrations. Telemetry: [what is sent](https://irmy.tech/docs/1.0.0/installation/telemetry).
