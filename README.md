![Moulik Sharma — AI Engineer in Bengaluru, India](assets/moulik-sharma.png)

[Portfolio](https://mouliksharma7.github.io/) · [LinkedIn](https://www.linkedin.com/in/moulik-sharma-44b2a7253/) · [Email](mailto:mouliksharmamms@gmail.com)

I build AI agents that investigate IT incidents. I also build the gateways they use to reach language models and the rules that decide when a human needs to step in.

## When should an agent ask for permission?

Suppose an agent drafts your team's daily Slack update. After you approve five drafts in a row, should it start posting on its own?

I built **[Trust Engine](https://github.com/MOulikSharma7/trust-engine)** to explore that question. It weighs the risk of each action against its approval history. If someone flags an automatic post, the agent immediately goes back to asking for approval. It then needs stronger evidence to earn that permission again.

[Read the design notes](https://github.com/MOulikSharma7/trust-engine/blob/main/DESIGN_NOTES.md) · [See the decision logic](https://github.com/MOulikSharma7/trust-engine/blob/main/trust_engine/engine.py) · [Explore the simulation](https://github.com/MOulikSharma7/trust-engine/blob/main/simulation/replay.py)

## More projects

**[Helm 3.0](https://github.com/MOulikSharma7/Helm_3.0)** · `FastAPI` `Redis` `OpenTelemetry`<br>
An LLM gateway that redacts personal data, reuses cached answers, and traces requests across local and cloud models.

**[RevOps 2.0](https://github.com/MOulikSharma7/RevOps_2.0)** · `LangGraph` `Ollama`<br>
Agents query infrastructure records and inspect server logs to diagnose an incident and propose a fix. The models run locally.

**[Multi-Source Knowledge Graph](https://github.com/MOulikSharma7/Multi-Source-Knowledge-Graph)** · `Neo4j` `GraphRAG`<br>
Which services did a CPU spike on one VM affect? This prototype connects records from PostgreSQL, MongoDB, and text so you can [trace the impact across a network](https://github.com/MOulikSharma7/Multi-Source-Knowledge-Graph#example-session).
