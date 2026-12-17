# Security reviews

We review the design and implementation of applications, APIs and AI systems.

## Architecture

### End-to-end security architecture

We trace how sensitive data moves through APIs, queues, databases and backups. We check who can read or change it at each step and what a compromised service could reach.

## AI agents

### Whose permissions does the agent use?

We trace a user’s request through the tools an agent calls. At each step, we check whether the service enforces the user’s permissions and any required approvals.

### Example — Approving a refund

A supervisor approves a $50 refund for one order. If the agent changes the amount or the recipient, the payment service should require fresh approval.

## Sandboxing

### Running untrusted code

When a user or an AI agent runs code, we check which files, credentials and network services it can access. We also test whether one user’s session can read data left behind by another.

## Payments and APIs

### Payment infrastructure review

We trace payments from authorisation to settlement. We check whether the amount charged matches the amount approved and whether retries or simultaneous requests can charge a customer twice.

## Applications and code

### Access to customer records

We review how web and mobile apps store private data. We also check whether one customer can read or change another customer’s records.

[Read our Android research](https://fallible.co/work/#study)

## Engagements

### What you receive

We agree on the scope before we begin. Our report describes what we tested and what we left out. For each finding, we explain who could be affected and how your engineers can verify a fix.

For enquiries, email hello@fallible.co.

- [Privacy Policy](https://fallible.co/privacy.html)
- [Terms of Service](https://fallible.co/terms.html)
- [Refund Policy](https://fallible.co/refund.html)
