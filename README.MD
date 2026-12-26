<img src="https://raw.githubusercontent.com/dacaroglu/dacaroglu/main/deniz.svg" width="100%" alt="Deniz Acaroglu · Python Backend Developer · Toronto, Canada">

[LinkedIn](https://www.linkedin.com/in/dacaroglu/) &nbsp; · &nbsp; [Email](mailto:info@dacaroglu.ca) &nbsp; · &nbsp; [Product walkthrough](https://github.com/dacaroglu/OrderFlow-Showcase) &nbsp; · &nbsp; [Python code sample](https://github.com/dacaroglu/AI-Dev-Orchestrator/blob/main/review_gate/core.py)

I build APIs and background services with **Python, Django, FastAPI and PostgreSQL**. Outside work, I design and 3D print reptile accessories. Two of the projects below started with problems I ran into in my own workshop.

## Selected work

### [OrderFlow](https://github.com/dacaroglu/OrderFlow-Showcase) &nbsp;·&nbsp; Production planning for 3D printing

Five orders, three products, one shared part. I wanted to know how many pieces to print and whether I had enough filament before I started a batch. OrderFlow groups parts across orders, reserves materials and puts failed prints back in the queue.

[Desktop and mobile walkthrough](https://github.com/dacaroglu/OrderFlow-Showcase#orderflow) &nbsp; · &nbsp; [How I handle retries and concurrent writes](https://github.com/dacaroglu/OrderFlow-Showcase#backend-design)

<details>
<summary>Preview the production queue</summary>
<br>

<a href="https://github.com/dacaroglu/OrderFlow-Showcase"><img src="https://raw.githubusercontent.com/dacaroglu/OrderFlow-Showcase/main/images/queue-desktop.png" width="100%" alt="OrderFlow demo showing a 64 g material shortage across five orders"></a>
</details>

### [AI Dev Orchestrator](https://github.com/dacaroglu/AI-Dev-Orchestrator) &nbsp;·&nbsp; Async Python

What if both reviewers pass a change, but another commit lands during review? This runnable example checks the exact revisions, collects code review and QA results concurrently, and holds stale changes for a fresh review. Simulated agents make the race condition easy to reproduce offline.

[Read the implementation](https://github.com/dacaroglu/AI-Dev-Orchestrator/blob/main/review_gate/core.py) &nbsp; · &nbsp; [Run the scenarios](https://github.com/dacaroglu/AI-Dev-Orchestrator#try-the-race-condition) &nbsp; · &nbsp; [Explore the tests](https://github.com/dacaroglu/AI-Dev-Orchestrator/blob/main/tests/test_gate.py)

### [Reptile Command Center](https://github.com/dacaroglu/Reptile_Center) &nbsp;·&nbsp; FastAPI and Home Assistant

I built a service that receives temperature and humidity readings from Home Assistant. The sensors push updates from my local network, and the API stores them by enclosure so I can compare current readings with their history.

---

**Currently interested in** Python backend, API integration and developer tooling roles in Toronto or remotely across Canada.
