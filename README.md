# Hi, I'm Mikołaj Leśny

### Hands-on engineering leader | Customer deployments | Data platforms & AI products

I take messy customer data and turn it into production systems that people can rely on. I'm Director of Price Optimization at Fetcherr. I work directly with enterprise customers, lead data engineering and data science teams, and still write and review production code.

## Projects

My professional work is in private repositories. These two projects show how I approach the same problem in public: **a wrong number that looks right is worse than no number, so a system has to know when not to trust itself.**

### [retail-inventory-ledger](https://github.com/Makasz/retail-inventory-ledger)

Store stock from events that arrive twice, late, out of order, or never.

- Marks every balance that a missing event could have changed. In the demo, no wrong balance goes unmarked.
- Exists twice: a small SQLite version that settles the rules, and a [warehouse version](https://github.com/Makasz/retail-inventory-ledger/tree/main/warehouse) on PostgreSQL change capture, ClickHouse and dbt.
- A check compares the two row by row. It found payloads that Python and ClickHouse read differently without an error.

### [plot-scout](https://github.com/Makasz/plot-scout)

Values building plots around Poznań from official sale prices, and lets an AI agent help with the negotiation.

- Cleans 96,000 rows of public data, where dividing price by area gives an answer almost twice too high. Every value comes with a measured error.
- Fixed rules choose the offers, and the agent writes the messages. A person confirms every price and approves every message.
- The agent could once work out the buyer's secret budget by asking about invented prices. [The write-up](https://github.com/Makasz/plot-scout/blob/main/docs/decisions/0003-confirmed-prices.md) covers the leak, the fix and the test that proves it.

I build both with AI coding agents, working from written rules and decisions, with tests that try to break the result.

## How I work

- **Validate before building.** Test the idea cheaply before investing in complex infrastructure.
- **Start from the customer's problem.** Learn the domain, challenge assumptions and agree on a measurable outcome.
- **Own it in production.** Data correctness, reliability, performance and cost are part of the job.

## Technical experience

| Area | At work |
|---|---|
| Languages | Python, SQL, TypeScript |
| Processing | Spark, Ray, Apache Beam, Flink, Kafka |
| Storage | ClickHouse, BigQuery, Apache Iceberg |
| Cloud and orchestration | Google Cloud, Dataflow, Airflow, Dagster, Kubernetes, AWS |
| AI-assisted development | Claude Code, Codex, Cursor, OpenSpec |

In the projects above: dbt, Debezium, and MCP servers for AI agents.

Poznań, Poland · [LinkedIn](https://www.linkedin.com/in/mikolaj-lesny/)
