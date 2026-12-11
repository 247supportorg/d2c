# d2c — Watch the Whole Shebang from One Panel

**d2c** is a monitoring and management platform that's all about keeping an eye on every last bit of data flowing across the internet from one single dashboard. Network traffic, disk churn, monitoring rigs like Zabbix/Prometheus, social media feeds, chat bots, and the Forgejo + Woodpecker CI/CD pipelines — all that stuff that used to be scattered every which way gets rounded up and parked in one spot.

The backend is built, start to finish, in **Go**; the front end is one single web dashboard that's fed by that backend. The whole point? You don't gotta bounce between a million different tool panels no more — you get the state of the whole system on one screen, plain and simple.

---

## The Point

Modern infrastructure is a whole lotta moving parts: servers, monitoring tools, CI/CD lines, social media accounts, automation bots, the works. Every piece has its own interface, its own metrics, and its own alerting shtick. That kinda sprawl? It eats up your time and lets stuff slip right past ya.

**d2c** is out to kill that sprawl:

- Round up data from all over into **one dashboard**,
- Give you **observability** from a single spot,
- Put operational and admin tools under the same roof,
- Make the state of things visible **pretty much in real time**.

---

## What It Does

### Network and Disk Monitoring
- Keeping tabs on network traffic (bandwidth, connections, packet flow)
- Watching disk I/O traffic and how full things are getting
- Visualizing resource usage (CPU, memory, network, disk) on one panel

### Monitoring and Observability Tools
- **Zabbix** integration for tracking host and service status
- Querying and showing **Prometheus** metrics right from the dashboard
- A central view of alerts and anomalies

### Social Media Tracking
- Watching more than one social media account/feed from one place
- A combined view of posts, engagement, and notifications

### Chat Bot Management
- Watching and running your chat bots from one single spot
- Tracking bot status, runtime logs, and interactions

### Admin Tools
- A shared control surface for system and service management
- A central view of config and status info

### CI/CD Tracking
- Keeping tabs on **Forgejo** (the git server / repo wrangler)
- Watching build, test, and deploy (pipeline) runs with **Woodpecker CI**
- Seeing pipeline pass/fail right on the dashboard

---

## Architecture (The Big Picture)

```
 ┌──────────────────────────────────────────────────────────────┐
 │                        d2c Dashboard                          │
 │                  (One Panel / Web Front End)                  │
 └───────────────────────────────▲──────────────────────────────┘
                                 │ HTTP / API
 ┌───────────────────────────────┴──────────────────────────────┐
 │                     Go Backend (API Layer)                    │
 │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐  │
 │  │ Network /  │ │ Monitoring │ │ Social     │ │ CI/CD      │  │
 │  │ Disk       │ │ Adapters   │ │ Media      │ │ Adapters   │  │
 │  │ Collector  │ │            │ │            │ │            │  │
 │  └────────────┘ └────────────┘ └────────────┘ └────────────┘  │
 └───────┬──────────────┬─────────────┬──────────────┬───────────┘
         │              │             │              │
    ┌────▼────┐   ┌─────▼─────┐  ┌────▼─────┐  ┌─────▼──────┐
    │  Host   │   │ Zabbix /  │  │ Social   │  │ Forgejo /  │
    │ Metrics │   │ Prometheus│  │ Media    │  │ Woodpecker │
    └─────────┘   └───────────┘  └──────────┘  └────────────┘
```

The backend uses a separate **adapter/collector** layer for every data source. That way, adding a new tool (say, another monitoring system or another CI rig) is a piece of cake and don't break what's already there.

> Heads up: this repo is still in its early days. The architecture up top is the target layout; this section gets updated as the modules come together.

---

## Tech We're Using

- **Language:** Go (backend)
- **Front end:** one-panel web dashboard
- **Integrations (planned):** Zabbix, Prometheus, Forgejo, Woodpecker CI, social media APIs, chat bot platforms

---

## Getting It Running

> The project's still under construction, so the install steps get locked in once the first release drops. What's below is the target flow.

```bash
# Clone the repo
git clone <repo-url>
cd d2c

# Pull down the dependencies
go mod download

# Fire it up
go run ./...
```

### What You Need
- Go (a current stable release)
- Reachable Zabbix / Prometheus / Forgejo / Woodpecker instances (if you're turning the integrations on)

---

## Using It

Once the dashboard's up, you hit it from your browser; every monitoring source shows up on one screen as tabs or cards. Config and integration settings get spelled out in this section as the modules come along.

---

## Roadmap

- [ ] Core Go backend skeleton and API layer
- [ ] Network and disk metric collectors
- [ ] Zabbix and Prometheus adapters
- [ ] Social media feed integration
- [ ] Chat bot management module
- [ ] Forgejo and Woodpecker CI/CD tracking module
- [ ] One-panel dashboard interface
- [ ] Authentication and authorization
- [ ] Alerting

---

## Contributing

Contributions are more than welcome. Got a bug or an idea? Open an issue. Wanna build something? Send a pull request. Just play nice with the existing code style and project layout, alright?

---

## License

MIT License

Copyright (c) 2026-2027 Masscollabs Services

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
