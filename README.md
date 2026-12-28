# SOAR mini-project

A small SOAR platform that detects, enriches, orchestrates and records security incidents in an isolated lab.

## Components

| Component | Role | Access |
|---|---|---|
| Wazuh 4.14.12 (manager, indexer, dashboard) | SIEM, sends alerts to the workflows | https://localhost |
| Wazuh agent on `ubuntu-victim` (Docker) | EDR on the attack target | - |
| Wazuh agent on the Windows host (`win10-host`) | EDR on the host | - |
| Shuffle | Classic SOAR (2 workflows) | http://localhost:3001 |
| Tracecat | AI-assisted SOAR (analysis, then human-approved response) | http://localhost |
| TheHive 5.8.3 + Elasticsearch 7.17 | Case management | http://localhost:9000 |
| AbuseIPDB, AlienVault OTX | Threat intelligence | external APIs |

Enrichment calls the AbuseIPDB and OTX APIs directly from the workflows. A Cortex service is defined in `compose/cti-cases.yml` but is not used.

## Architecture

![Architecture](docs/architecture.png)

## BPMN 2.0 diagrams

Sources are the `.bpmn` files in `docs/`.

### wazuh-alerts
![wazuh-alerts](docs/wazuh-alerts.png)

### malware-file
![malware-file](docs/malware-file.png)

### new-account-ai
![new-account-ai](docs/new-account-ai.png)

### approve-disable
![approve-disable](docs/approve-disable.png)

## Repository layout

```
compose/            Docker Compose files and configuration
  wazuh.example.yml   Wazuh stack
  cti-cases.yml       TheHive and Elasticsearch
  shuffle/            Shuffle stack
  tracecat/           Tracecat stack
  victim/             Ubuntu target with Wazuh agent
workflows/          Workflow exports (secrets replaced by placeholders)
host-install/       Components installed on the host
docs/               Architecture and BPMN diagrams
```

## Prerequisites

- Docker Desktop with WSL2, and Git Bash
- About 10 GB of memory for Docker. With less than that for everything at once, start only the stacks you need.
- API keys: AbuseIPDB, OTX, Google Gemini
- For the Wazuh indexer: `wsl -d docker-desktop sysctl -w vm.max_map_count=262144`

No secret is stored in this repository. Files named `*.example.*` must be copied to their real name and filled in. The real files are ignored by Git.

## Deployment

Commands are PowerShell, run from the repository root unless stated.

### 1. Wazuh

```powershell
cd compose
Copy-Item wazuh.example.yml wazuh.yml
Copy-Item config\wazuh_cluster\wazuh_manager.example.conf config\wazuh_cluster\wazuh_manager.conf
Copy-Item config\wazuh_dashboard\wazuh.example.yml config\wazuh_dashboard\wazuh.yml
Copy-Item config\wazuh_indexer\internal_users.example.yml config\wazuh_indexer\internal_users.yml
docker compose -f generate-indexer-certs.yml run --rm generator
```

Replace every `CHANGE_ME`:

- Indexer and dashboard passwords: in `wazuh.yml`, with the matching bcrypt hashes in `internal_users.yml`. Generate a hash with:
  `docker run --rm -ti wazuh/wazuh-indexer:4.14.12 bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/hash.sh`
- API password: the same value in `wazuh.yml` and `config/wazuh_dashboard/wazuh.yml`
- `<key>` in `wazuh_manager.conf`: a random 32-character cluster key
- `<hook_url>`: the webhook URLs from step 5

```powershell
docker compose -f wazuh.yml up -d
cd ..
```

### 2. TheHive

```powershell
docker network create soar-net
docker compose -p soar-cti -f compose\cti-cases.yml up -d elasticsearch thehive
```

In TheHive, create an organisation and an analyst user, then generate that user's API key.

### 3. Shuffle

```powershell
cd compose\shuffle
Copy-Item .env.example .env      # set the two OpenSearch passwords
mkdir -Force shuffle-database, shuffle-apps, shuffle-files
docker compose -p shuffle up -d
cd ..\..
```

OpenSearch is published on port 9201 to avoid a clash with the Wazuh indexer. Swarm mode is disabled.

### 4. Tracecat

In Git Bash:

```bash
cd compose/tracecat
./env.sh        # creates .env and generates the internal keys
```

Set `TRACECAT__AUTH_SUPERADMIN_EMAIL` in `.env`, then run `docker compose -p tracecat up -d` and sign up with that address.

### 5. Workflows

| File | Tool | Trigger |
|---|---|---|
| `workflows/wazuh-alerts.json` | Shuffle | Wazuh rule 5712 |
| `workflows/malware-file.json` | Shuffle | Wazuh rule 554 |
| `workflows/new-account-ai.yaml` | Tracecat | Wazuh rule 5902 |
| `workflows/approve-disable.yaml` | Tracecat | Manual run by the analyst |

1. Import each file in its tool.
2. Replace the placeholders (`<ABUSEIPDB_API_KEY>`, `<OTX_API_KEY>`, `<THEHIVE_API_KEY>`, `<GEMINI_API_KEY>`, `<WAZUH_API_PASSWORD>`).
3. Copy each new webhook URL into the matching `<hook_url>` of `wazuh_manager.conf`, using `host.docker.internal` instead of `localhost`.
4. Restart the manager: `docker restart compose-wazuh.manager-1`

Re-importing the sanitised exports into a fresh installation has not been tested.

### 6. Target machine

```powershell
docker build -t soar-victim compose\victim
docker run -d --name soar-victim --hostname ubuntu-victim --network compose_default soar-victim
```

Check the agent ID in the Wazuh dashboard. `approve-disable` expects `002`; change `agents_list` if yours differs.

For the host agent, see `host-install/wazuh-agent-notes.md`.

## Workflows and patterns

**wazuh-alerts:** webhook, then AbuseIPDB and OTX lookups in parallel, then score summary, TheHive case and IP observable. A score above 75 raises the severity, otherwise the case is tagged `low-risk`. Both paths end by tagging the case `triaged`.

| Pattern | Where | Why |
|---|---|---|
| Sequence | Case, then observable | The observable needs the case ID |
| Parallel split (AND) | AbuseIPDB and OTX | The two lookups are independent |
| Synchronization (AND) | Score summary | Both results are needed before deciding |
| Exclusive choice (XOR) | `escalate` / `low_risk` | One treatment per risk level |
| Simple merge (XOR) | `triaged` | Common closing step after either branch |

**malware-file:** file alert, OTX hash lookup, summary, TheHive case (severity 3), hash observable.

**new-account-ai:** sends the alert to Gemini, which returns a summary, a risk level, the MITRE technique and a recommendation.

**approve-disable:** obtains a Wazuh API token, then disables the account with an active response.

## AI step and human control

The model helps the analyst read the alert and decide. It cannot act: the response is a separate workflow that only a person can start, because disabling an account can lock out a legitimate user.

Limitations:

- The model's answer is advice and can be wrong. The analyst must check it against the alert.
- `approve-disable` does not read the model's answer. The account and agent are set by hand in the workflow.
- Alert content is sent to an external service. The prompt asks the model to treat it as data only, which reduces but does not remove the risk of prompt injection.
- The new-account case in TheHive is created by the analyst, not by the workflow.
- The test username contains "backdoor", which the model cited as suspicious. Its verdict may be less firm for a neutral name.

## Scenarios and validation

Run these only against the `soar-victim` container.

| # | Scenario | MITRE ATT&CK | Workflow | Detection |
|---|---|---|---|---|
| 1 | SSH brute force | Credential Access (TA0006), T1110 Brute Force | wazuh-alerts | rule 5712 |
| 2 | Test malware file dropped | Command and Control (TA0011), T1105 Ingress Tool Transfer | malware-file | rule 554 |
| 3 | Backdoor account created | Persistence (TA0003), T1136.001 Create Account: Local Account | new-account-ai, approve-disable | rule 5902 |

Justification:

- **T1110:** repeated login attempts try to guess valid credentials.
- **T1105:** a file is brought onto the target from an outside source.
- **T1136.001:** a new local account gives an attacker a way back in.

### Scenario 1

```powershell
docker exec soar-victim bash -c 'for i in $(seq 1 10); do ssh -o BatchMode=yes -o StrictHostKeyChecking=no fakeuser@localhost; done'
```

Expected: alert 5712, then a TheHive case with an IP observable.

### Scenario 2

Uses the harmless EICAR antivirus test file.

```powershell
docker exec soar-victim curl -sS -o /tmp/malware/eicar.com https://secure.eicar.org/eicar.com.txt
```

Expected: alert 554, then a TheHive case with a SHA256 observable.

### Scenario 3

```powershell
docker exec soar-victim useradd backdoor_test2
docker exec soar-victim bash -c "echo 'backdoor_test2:<throwaway-password>' | chpasswd"
docker exec soar-victim passwd -S backdoor_test2   # second field P = usable password
```

A new account without a password already shows `L`, so a password is set first to make the effect of the response visible.

Expected: alert 5902 and an AI analysis in Tracecat. After reviewing it, run `approve-disable`, then check:

```powershell
docker exec soar-victim passwd -S backdoor_test2   # second field L = locked
```

### Results obtained

| TheHive case | Content | Outcome |
|---|---|---|
| #12 | Scenario 1 | Case and IP observable created |
| #14 | Scenario 2 | OTX returned 50 pulses, hash observable created |
| #21 | Scenario 3 | AI rated the risk High, account went from `P` to `L` after approval |
| #19 | Branch test, IP 162.216.18.99 | Score 100, 50 pulses: escalated, then triaged |
| #20 | Branch test, IP 8.8.8.8 | Score 0, 0 pulses: low risk, then triaged |

## Execution traces

Screenshots of real runs, stored in `docs/traces/`.

### Scenario 1: SSH brute force

This run used an earlier, sequential version of `wazuh-alerts`, so case #12 has an empty pulse count and no `triaged` tag. The current version is shown in the pattern traces below.

![s1-wazuh](docs/traces/s1-wazuh.png)
![s1-shuffle](docs/traces/s1-shuffle.png)
![s1-thehive](docs/traces/s1-thehive.png)

### Workflow patterns (current `wazuh-alerts`)

Test request with IP 8.8.8.8: parallel lookups, synchronization, `escalate` skipped, `low_risk` run, then `triaged`.

![patterns-shuffle1](docs/traces/patterns-shuffle1.png)
![patterns-shuffle2](docs/traces/patterns-shuffle2.png)
![patterns-shuffle3](docs/traces/patterns-shuffle3.png)
![patterns-shuffle4](docs/traces/patterns-shuffle4.png)
![patterns-shuffle5](docs/traces/patterns-shuffle5.png)

### Scenario 2: test malware file

![s2-wazuh](docs/traces/s2-wazuh.png)
![s2-shuffle-1](docs/traces/s2-shuffle-1.png)
![s2-shuffle-2](docs/traces/s2-shuffle-2.png)
![s2-shuffle-3](docs/traces/s2-shuffle-3.png)
![s2-shuffle-4](docs/traces/s2-shuffle-4.png)
![s2-thehive](docs/traces/s2-thehive.png)

### Scenario 3: new local account

Account state before approval: [`s3-before.txt`](docs/traces/s3-before.txt) (`P`).

![s3-wazuh](docs/traces/s3-wazuh.png)
![s3-ai](docs/traces/s3-ai.png)
![s3-approve](docs/traces/s3-approve.png)
![s3-after](docs/traces/s3-after.png)
![s3-thehive](docs/traces/s3-thehive.png)

## Lab choices

- Wazuh vulnerability detection is disabled to save disk space.
- TLS certificate verification is disabled for calls to the self-signed Wazuh API. Do not do this in production.
- The environment is local and used only for authorised testing.
