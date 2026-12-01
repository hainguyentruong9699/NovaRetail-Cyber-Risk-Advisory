# Assessment scope

NovaRetail is a fictional e-commerce SME with 30 employees and two IT staff. The lab models product, customer account and order management. All business records are synthetic.

## Environment
Ubuntu VM on VirtualBox; Docker Compose; WordPress/WooCommerce, Apache/PHP and MariaDB. Web access is restricted to loopback; the database port is not published at the recorded checks.

## Assessment boundary
| In scope | Out of scope |
|---|---|
| Host, container, network and application security | Third-party and production systems |
| IAM, vulnerability management, logging, backup and recovery | Real customer records or payment processing |
| Asset, risk, policy and incident-response review | Formal compliance certification |

The assessment was performed in a personally controlled lab. Business roles, impact estimates and policy approvals are simulated.

## Method
Inventory and classify assets by confidentiality, integrity and availability; record technical observations; link findings to business-risk scenarios; assess selected NIST CSF 2.0 outcomes; implement and retest selected controls. CIS Controls v8.1 is a scope reference only.

Risk: likelihood × impact (1–5 each), over an assumed 12-month scenario horizon. Low 1–4; Medium 5–11; High 12–19; Critical 20–25. CSF current/target ratings use a project-defined 0–4 scale (0 not implemented, 1 initial, 2 partial, 3 implemented, 4 managed); unknown outcomes are unscored. These are not NIST Tiers or mandated scoring methods.
