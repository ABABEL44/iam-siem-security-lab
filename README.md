# IAM + SIEM Security Lab

A hands-on home lab that combines **identity management (Keycloak)**, **security monitoring (Wazuh SIEM)**, a **pfSense firewall**, **OpenVPN remote access**, and intentionally vulnerable targets (**DVWA** and **OWASP Juice Shop**) for attack-and-defend practice.

The centerpiece is a set of **custom Wazuh detection rules** that turn Keycloak login events into brute-force and account-compromise alerts, mapped to MITRE ATT&CK.

> Built by a cybersecurity student as a learning project. Lab use only.

---

## What's in the lab

| Component | Role |
|---|---|
| **Kali Linux** | Host machine, runs the Docker services |
| **Keycloak** (Docker) | Identity and access management; login events written to a JSON log |
| **Wazuh 4.9.2** (Docker: manager, indexer, dashboard) | SIEM: collects logs, runs detection rules, shows alerts |
| **Wazuh agents** | One on an Ubuntu VM (monitored endpoint), one on Kali (forwards the Keycloak log) |
| **pfSense** | Firewall for the lab network |
| **OpenVPN** | Secure remote access into the lab |
| **DVWA** and **OWASP Juice Shop** | Intentionally vulnerable web apps for offensive practice |

## Detection pipeline

```
Keycloak (Docker)
   |  login events as JSON (KC_LOG_FILE_OUTPUT=json)
   v
keycloak.log
   |  read by the Wazuh agent on Kali
   v
Wazuh manager  -->  custom rules (wazuh/local_rules.xml)
   v
Wazuh dashboard: alerts
```

## Custom detection rules

Defined in [`wazuh/local_rules.xml`](wazuh/local_rules.xml).

| Rule ID | Level | Detects | MITRE |
|---|---|---|---|
| 100100 | 5 | Failed Keycloak login (`LOGIN_ERROR`) | |
| 100101 | 10 | **Brute force:** 5 failed logins within 2 minutes | T1110 |
| 100102 | 3 | Successful Keycloak login | |
| 100103 | 12 | **Possible account compromise:** successful login after repeated failures (within 5 minutes) | T1110 |

## Repository layout

```
.
├── keycloak/
│   ├── docker-compose.yml
│   └── .env.example
├── wazuh/
│   ├── docker-compose.yml     (adapted from the official Wazuh Docker single-node deployment)
│   ├── local_rules.xml        (custom detection rules)
│   └── .env.example
├── docs/
└── screenshots/
```

Secrets are **not** in this repo. Passwords live in `.env` files, and certificates, databases and logs are excluded by `.gitignore`.

## Setup

### 1. Keycloak

```bash
cd keycloak
cp .env.example .env        # then set a strong admin password in .env
docker compose up -d
```

Keycloak runs at `http://localhost:8080`. Events are written as JSON to `keycloak-logs/keycloak.log`.

### 2. Wazuh

Generate the certificates with the official Wazuh Docker repo (they are intentionally not included here):

```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.9.2
cd wazuh-docker/single-node
docker compose -f generate-indexer-certs.yml run --rm generator
```

Then use `wazuh/docker-compose.yml` from this repo with your own `.env` (copy `wazuh/.env.example`):

```bash
cp .env.example .env        # set your own passwords
docker compose up -d
```

The dashboard is available at `https://localhost`.

### 3. Load the custom rules

```bash
docker ps    # find the Wazuh manager container name
docker cp wazuh/local_rules.xml <manager-container>:/var/ossec/etc/rules/local_rules.xml
docker exec <manager-container> /var/ossec/bin/wazuh-control restart
```

### 4. Forward the Keycloak log

On the machine running the Wazuh agent, add this to the agent's `/var/ossec/etc/ossec.conf` and restart the agent:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/path/to/keycloak/keycloak-logs/keycloak.log</location>
</localfile>
```

## Testing the detections

1. Open the Keycloak login page and enter a wrong password for a test user **5 times within 2 minutes**.
2. In the Wazuh dashboard, search for `rule.id: 100101`. You should see the brute-force alert.
3. Log in with the correct password within 5 minutes. Rule `100103` should flag the successful login after repeated failures.

## Offensive practice

Hands-on practice on both **OWASP Juice Shop** and **DVWA**, covering:

- SQL injection (on both targets) and blind SQL injection
- Cross-site scripting (XSS)
- Cross-site request forgery (CSRF)
- Cryptographic issues
- API security issues
- Broken access control
- Brute-force attacks

The brute-force practice is the offensive side of the Keycloak detection rules above (MITRE T1110).

> Run vulnerable apps only on an isolated lab network. Never expose DVWA or Juice Shop to the internet.

## What this project demonstrates

- Identity and access management with Keycloak
- SIEM deployment and log onboarding with Wazuh
- Detection engineering: custom rules, frequency-based correlation, MITRE ATT&CK mapping
- Network security with pfSense and secure remote access with OpenVPN
- Docker-based deployment and secrets hygiene
- Attack-and-defend practice on DVWA and Juice Shop

## Limitations and next steps

- Rule 100103 correlates by time only. It does not yet check that the failures and the success are for the **same user or source IP**.
- Monitor Keycloak **admin events**.
- Forward pfSense firewall logs into Wazuh for network-level detections.
- Add Wazuh vulnerability detection.

## Credits

`wazuh/docker-compose.yml` is adapted from the official [wazuh-docker](https://github.com/wazuh/wazuh-docker) deployment by Wazuh Inc. (GPLv2).

## Author

GitHub: [ABABEL44](https://github.com/ABABEL44)
