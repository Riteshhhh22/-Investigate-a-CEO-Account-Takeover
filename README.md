# Executive Account Takeover Investigation

> Investigated an executive account takeover during a simulated client engagement: **password spray → account takeover → MFA persistence → BEC staging**.
>
> **Tools:** KQL (Microsoft Sentinel / Azure Data Explorer) · Microsoft Entra ID sign-in and audit logs
> **Mapped to MITRE ATT&CK:** T1110.003 · T1078 · T1098.005 · T1564.008

*Training scenario from MyFirstHack. Cloudora is a fictional company and all data is synthetic. This is a simulated client engagement, not employment.*

---

## Scenario

Cloudora is a fictional 150-person B2B HR software company in London, days from closing its biggest enterprise deal. At 08:55 UTC, the IT admin flagged that the CEO appeared to have signed in from Lagos, Nigeria at 03:12, while he was asleep in London.

As the SOC analyst, my job was to:

- Confirm or refute the compromise
- Establish the full timeline
- Find any persistence left by the attacker
- Check whether other accounts were affected
- Write the incident report for the client

## Attack chain

```
Password spray        Valid account         MFA persistence        BEC staging
(3 IPs, 26 accounts,  → login as CEO   →    (attacker's own   →    (hidden inbox rule
 3 nights)              (03:12 UTC)          authenticator)         for invoice mail)
                              ↓
                      Second account compromised
```

## Investigation approach

| Step | Question | Method |
|------|----------|--------|
| 1. Triage | Is the Lagos sign-in real? | Built the CEO's sign-in timeline for the incident day |
| 2. Baseline | Could it be travel or a VPN? | Compared the CEO's normal locations against the anomaly, and against a benign case (a colleague's legitimate travel) |
| 3. Initial access | How did the attacker get the password? | Grouped failed sign-ins by source IP and distinct accounts targeted to identify a password spray |
| 4. Persistence | What did the attacker change? | Queried audit logs for actions from attacker IPs |
| 5. Scope | Is anyone else compromised? | Listed every account successfully accessed from attacker infrastructure |
| 6. Contain | How do we remove the attacker? | Defined the order: revoke sessions, reset credentials, remove attacker MFA, delete inbox rule, block IPs, verify |
| 7. Report | What does the client need to know? | Wrote the incident report with timeline, IOCs, scope and recommendations |

## MITRE ATT&CK mapping

| Tactic | Technique | ID |
|--------|-----------|----|
| Credential Access | Brute Force: Password Spraying | T1110.003 |
| Initial Access | Valid Accounts | T1078 |
| Persistence | Account Manipulation: Device Registration | T1098.005 |
| Defense Evasion | Hide Artifacts: Email Hiding Rules | T1564.008 |

## Repository contents

| Path | Description |
|------|-------------|
| `report/` | Completed incident report (PDF) |
| `queries/01_investigation_queries.kql` | Step-by-step investigation queries with short comments |
| `queries/02_task_queries.kql` | Additional queries: second victim, near-miss accounts, password spray detection rule |

## How to run the queries

1. Open [Azure Data Explorer](https://dataexplorer.azure.com) and sign in with a Microsoft account to use the free cluster.
2. Create a database and load the sign-in and audit logs as tables named `CloudoraSignIn_CL` and `CloudoraAudit_CL`.
3. During ingestion, set `TimeGenerated` to `datetime` and `ResultType` to `string`.
4. Paste the queries from the `queries/` folder and run them.

The same KQL runs unchanged in Microsoft Sentinel.

## Key takeaways

- **A password reset is not containment.** The attacker registered their own MFA device and created a hidden inbox rule, so both had to be removed and sessions revoked first.
- **Baselining separates compromise from travel.** Comparing the CEO against a colleague's legitimate Dubai sign-ins prevented a false accusation.
- **The spray was detectable early.** Failures per IP across many accounts in a short window would have alerted before the breach.
- **Scope past the first victim.** The same query that found the CEO surfaced a second compromised account.

## Skills demonstrated

KQL · Entra ID sign-in analysis · Threat hunting · Account takeover investigation · Incident response · MITRE ATT&CK mapping · Incident reporting

## Credit

Scenario and dataset by [MyFirstHack](https://myfirstcyberjob.com) (myfirstcyberjob community). Investigation and report are my own work.
