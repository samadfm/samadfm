<p align="center"><img src="assets/banner.svg" alt="Samad Mohiuddin, AI Automation and Infrastructure Specialist" width="100%"></p>

# 𝗔𝗜 𝗔𝘂𝘁𝗼𝗺𝗮𝘁𝗶𝗼𝗻 𝗮𝗻𝗱 𝗜𝗻𝗳𝗿𝗮𝘀𝘁𝗿𝘂𝗰𝘁𝘂𝗿𝗲 𝗦𝗽𝗲𝗰𝗶𝗮𝗹𝗶𝘀𝘁

I help organisations run their own AI, on their own premises, connected to the tools they already use. Your data stays inside your building, your team gets smarter workflows, and you are not tied to a monthly subscription for every user.

I find the right open source tools for a problem, install and host them, test them properly, connect them together and automate the work around them. Behind that are 15+ years in IT infrastructure, networking, security and project delivery.

**Available for hire.** Email [samadmohiuddinfm@gmail.com](mailto:samadmohiuddinfm@gmail.com) and tell me which problem you want solved.

## 𝗪𝗵𝗮𝘁 𝗜 𝗮𝗺 𝗰𝗮𝗽𝗮𝗯𝗹𝗲 𝗼𝗳

| Capability | What that means for you |
|---|---|
| **Private AI on your premises** | An AI assistant for your team that runs on your own hardware, with no company data sent to a public AI service |
| **AI hardware and software selection** | Clear advice on which server, GPU, model and software you need, and what you can skip |
| **AI agents and agentic workflows** | Agents that read, decide, look things up, use your tools and ask a person before anything important |
| **Workflow automation** | Forms, email, CRM, tickets, documents and billing connected so nobody retypes the same data |
| **AI that knows your business** | Search and answers from your own documents and records, using a vector database |
| **Voice AI** | Phone assistants that work on an ordinary SIP line, hold a conversation and send a summary |
| **Open source solutions** | The right self hosted tool found, tested, deployed and secured in place of another subscription |
| **Integration** | MCP servers, REST APIs, webhooks and single sign on, so separate systems work as 1 |
| **Security and infrastructure** | Servers, containers, networks, firewalls, VPN, access control and backups that hold it all up |
| **Project delivery** | Requirements, plan, vendors, testing, training and handover, run by a certified project manager |

## 𝗬𝗼𝘂𝗿 𝗼𝘄𝗻 𝗔𝗜, 𝗶𝗻𝘀𝗶𝗱𝗲 𝘆𝗼𝘂𝗿 𝗼𝘄𝗻 𝘄𝗮𝗹𝗹𝘀

Public AI services are useful, but your data travels over the internet to somebody else and the bill grows with every user. For many organisations a private setup is a better fit. This is how I approach it:

1. **Understand the work.** Which tasks take the most time, and which data must never leave.
2. **Choose the pieces.** The hardware, open models and software that suit your workload and budget.
3. **Host it on site.** AI models, chat interface, knowledge base and automation on servers you control.
4. **Connect your tools.** Email, files, CRM, tickets and phones, with access limited by role.
5. **Automate and improve.** Start with 1 useful workflow, measure it, then add the next.

If a public model is the better choice for a task, I will say so and show you exactly what data it would see.

## 𝗛𝗼𝘄 𝗮 𝗽𝗿𝗶𝘃𝗮𝘁𝗲 𝗔𝗜 𝘄𝗼𝗿𝗸𝗳𝗹𝗼𝘄 𝗳𝗶𝘁𝘀 𝘁𝗼𝗴𝗲𝘁𝗵𝗲𝗿

```mermaid
flowchart TD
  A[Ticket, form, email or call] --> B
  subgraph S[Inside your premises]
    B[Automation workflow] --> C[Private AI model]
    C <--> D[(Your documents and data)]
    C --> E{Staff review}
    E --> F[CRM, email or files]
  end
```

People stay in control. The AI prepares the work, and your team approves what matters.

## 𝗟𝗶𝘃𝗲 𝗻𝗼𝘄

### 𝗰𝗮𝗹𝗹𝗰𝗹𝗲𝗿𝗸

[**github.com/samadfm/callclerk**](https://github.com/samadfm/callclerk)

A self hosted AI phone assistant. Tell it who to call and why. It phones the person, says that it is an AI, holds a real 2 way conversation, then emails you the summary, the next action and the transcript. It runs at $0 per month on free AI tiers, and you only pay your phone provider for calls.

Built with Python, FastAPI, Docker, LiveKit, Asterisk, Google Gemini Live, n8n and an MCP server. Safety is built in: AI disclosure that cannot be turned off, daily call limits, calling hours and a do not call list.

<img src="https://raw.githubusercontent.com/samadfm/callclerk/main/docs/images/02-status.png" alt="callclerk console showing all system checks passing" width="620">

### 𝗦𝗮𝗹𝗮𝗵 𝗦𝗰𝗿𝗲𝗲𝗻

[**github.com/samadfm/salah-screen**](https://github.com/samadfm/salah-screen)

A free prayer time display for homes and masjids that turns any spare TV, tablet or old PC into a managed screen. It works offline and has a web admin console, support for several sites with separate admins, and a prayer tracker for children. It runs on Raspberry Pi, Windows, macOS, Linux and Android.

Built with Go and plain web technology, with automated tests and releases.

<img src="assets/salah-screen.png" alt="Salah Screen showing a large clock, the next prayer countdown and the prayer times for the day" width="620">

## 𝗢𝗽𝗲𝗻 𝘀𝗼𝘂𝗿𝗰𝗲, 𝗶𝗻 𝗮𝗰𝘁𝗶𝘃𝗲 𝗱𝗲𝘃𝗲𝗹𝗼𝗽𝗺𝗲𝗻𝘁

### 𝗥𝘂𝗿𝘂 𝗦𝗲𝗰𝘂𝗿𝗶𝘁𝘆

[**github.com/samadfm/ruru-security**](https://github.com/samadfm/ruru-security)

A self hosted endpoint protection platform that a company can run for itself, on its own server. 1 web console manages the devices: antivirus settings, web filtering, firewall, USB control, updates and alerts. On Windows it manages Microsoft Defender instead of adding another antivirus engine.

The code is public, but it is an early version and **not ready to deploy yet**. The first release is being kept simple on purpose: 1 company, 1 installation, easy to use. Hosted editions for home users and for IT service providers are planned for later.

Built with Go, Svelte and PostgreSQL.

<img src="assets/ruru-security.png" alt="Ruru Security console showing the protection overview page" width="620">

*Development build with test data.*

## 𝗖𝗼𝗺𝗶𝗻𝗴 𝘀𝗼𝗼𝗻

### 𝗔𝗜 𝗩𝗶𝗱𝗲𝗼 𝗙𝗮𝗰𝘁𝗼𝗿𝘆

A complete content pipeline for marketing people. It **researches** the topic, **writes** the script, **checks** it, **renders** the video with voice and captions, then **publishes** it to YouTube, Facebook, Instagram and LinkedIn.

It already runs every day for my own channels at zero extra cost. A version for other people to use is on the way. Built with n8n, Docker and Google AI tools.

<img src="assets/ai-video-factory.jpg" alt="Frames from 3 short videos made by the AI Video Factory" width="620">

*Frames from 3 videos it produced.*

### 𝗔𝗜 𝗥𝗲𝗰𝗲𝗽𝘁𝗶𝗼𝗻𝗶𝘀𝘁

The incoming side of callclerk. It is being built to answer calls, understand what the caller needs, take messages and pass the important ones to the right person, with the same aim of $0 per month in software cost.

<img src="assets/ai-receptionist.svg" alt="Planned call flow: the AI answers, understands the need, then takes a message, passes the call on or sends a summary" width="620">

### 𝗣𝗵𝗶𝗹𝗼, 𝘁𝗵𝗲 𝘂𝗻𝗶𝘃𝗲𝗿𝘀𝗮𝗹 𝗰𝗮𝘁𝗮𝗹𝗼𝗴𝘂𝗲

For small shops that sell in more than 1 place. The owner edits a product once, and the price, stock and photos update on the website, marketplaces, Google and Facebook. When something sells on 1 channel, the stock is updated on the others.

It is self hosted, never asks for a platform password, and new sales channels can be added as separate connectors. The connector design, the database and the first 2 connectors are written. The sync engine is next. Being built with Go, PostgreSQL and Svelte.

<img src="assets/philo.svg" alt="Philo design: 1 catalogue connected to a website, marketplaces, Google and Facebook" width="620">

### 𝗪𝗮𝗸𝗮𝗙𝗹𝗼𝘄

A lightweight, self hosted dealer management system for small and medium independent car yards and vehicle importers. Large dealer software gives small yards features they never use, while they still juggle spreadsheets and type the same listing twice. WakaFlow is being built to fix that, as open source.

Planned features:

* Vehicle tracking from import to sale
* Landed cost ledger with the estimated profit on each vehicle
* Automatic photo clean up: rotation, GPS removal and resizing
* Document vault and compliance PDFs
* Stock API for dealer websites, and adverts ready to paste
* Sales paperwork, loan calculator and service logs
* Default and custom reports

The design, architecture and roadmap are done, and the first version of the backend is written. Screens and full testing are under way. Being built with Go, PostgreSQL, SvelteKit, Tailwind CSS, Docker Compose and Caddy.

<img src="assets/wakaflow.svg" alt="WakaFlow planned workflow: import, prepare, list and sell a vehicle, with documents and reports" width="620">

## 𝗦𝗲𝗹𝗲𝗰𝘁𝗲𝗱 𝗰𝗹𝗶𝗲𝗻𝘁 𝗮𝗻𝗱 𝘄𝗼𝗿𝗸𝗽𝗹𝗮𝗰𝗲 𝗽𝗿𝗼𝗷𝗲𝗰𝘁𝘀

Names are kept confidential.

| Industry | Project | Result |
|---|---|---|
| Telecommunications | AI ticket assistant using n8n, Python, Qdrant and an LLM | Classifies each ticket, sets team and severity, looks up context and drafts a reply for staff to review |
| Telecommunications | Supplier invoice reconciliation in Python | Found overcharges that the supplier accepted and agreed to credit |
| Telecommunications | Credit check automation in n8n | Applications go to the credit bureau by API with no retyping |
| Telecommunications | Lead matching | Scores new leads against existing customers by email, phone, name and address |
| Managed IT services | Self hosted project management with Planka | A shared board for the whole team, linked to Microsoft 365 notifications |
| Managed IT services | Internal platform with Vaultwarden, Nextcloud, Tactical RMM, Metabase and VPN | Passwords, files, device management, reporting and remote access on infrastructure the business controls |
| Enterprise IT | Server, storage and cloud migrations, including SAP workloads | Planned and coordinated delivery across technical teams and vendors |
| Broadcast, hospitality and retail | Networks, servers, phone systems, CCTV and AV | Installed, supported and documented across multiple sites |

## 𝗧𝗼𝗼𝗹𝘀 𝗜 𝘄𝗼𝗿𝗸 𝘄𝗶𝘁𝗵

| Area | Tools |
|---|---|
| AI | Local LLMs, Open WebUI, Qdrant, MCP, Gemini, Claude, Groq, OpenRouter |
| Automation | n8n, Power Automate, REST APIs, webhooks, Python |
| Hosting | Docker, Proxmox, VMware, Linux, Windows Server, Azure |
| Data | PostgreSQL, MySQL, SQLite, Metabase |
| Network and security | Fortinet, Cisco, VPN, Entra ID, single sign on, MFA |
| Voice | SIP, Asterisk, LiveKit, cloud PABX |

**Certifications:** PMP, ITIL v3, VMware VCP DCV, Fortinet NSE4, Cisco CCNA

## 𝗛𝗼𝘄 𝗜 𝘄𝗼𝗿𝗸

1. **Research, install, test, then recommend.** I try tools myself before I suggest them, and if a simple workflow solves it I will not sell you an AI agent.
2. **Keep running costs near zero.** Free tiers, open source and hardware you already own come first.
3. **Secure by default.** Secrets stay private, access is limited, and AI actions have limits and logs.
4. **Honest about how it is built.** I use AI assisted development, and I design, review and test what I deliver.
5. **Clean handover.** You own the system, the data and the documentation.

## 𝗪𝗼𝗿𝗸 𝘄𝗶𝘁𝗵 𝗺𝗲

Send me 3 things: the task, the tools you use today, and what a good result looks like. I will reply with a practical way to do it and what it would cost to run.

**Email:** [samadmohiuddinfm@gmail.com](mailto:samadmohiuddinfm@gmail.com)
