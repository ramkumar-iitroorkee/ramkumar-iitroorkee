# Ram Kumar Yerukula

**Lead developer, N-Global product family · Nakayama Iron Works (Nakayama Holdings group) · Saga, Japan**<br>
IIT Roorkee alumnus · Co-inventor, Japanese Patent No. 7781410

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ramkumar-iitroorkee/) [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:ramkumary.iitroorkee@gmail.com) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://www.instagram.com/ramkumar_iitroorkee/)

Since 2018 I've been building software for a company that has made crushing and recycling machines since 1908. Most of my projects start with someone saying "this takes too long" or "I can't find it". So far that has given us a customer portal, a portal for the support team, our own chat app, a search engine for engineering drawings, and the server that collects data from our machines in the field.

On most of these I do the whole thing: I talk to the people who'll use it, design the database and API, build the web and mobile apps, and deploy them on our own servers.

---

## Featured work

### N-Relay: our in-house replacement for Slack, Asana and Drive
`Web` `iPhone & iPad (App Store)` · Jul 2026 – now · sole developer

**The problem.** Our chat lived in Slack, split across several workspaces, on someone else's cloud. Tasks, calendars and file sharing would each have meant another tool with its own login and per-seat bill. None of them knew our March–February business year or our holidays, and our team reads Japanese, English, Hindi and Indonesian.

**What I built.** A self-hosted workspace: teams, DMs and threads, projects with their own chat and files, a Kanban board and a Gantt chart that follows our fiscal year, a company calendar, message translation and live meeting transcription. A Node.js/Socket.IO server keeps it live. I also built a Slack migration tool that imports members, channels, history and files, and keeps syncing while people switch over. The SwiftUI app for iPhone and iPad is on the App Store. Later releases added sprints and burndown charts for our software team, and I'm now piloting Dendoman, a small AI desk assistant that translates, drafts polite Japanese (keigo) and catches you up on what you missed.

**Impact**
- One tool instead of a stack of subscriptions, running on our own servers.
- The whole app, emails included, works in Japanese, English, Hindi and Indonesian, so nobody has to fight the language.
- Files up to 1.5 GB can be shared, and PDFs and videos open right in the app.
- v1.0 shipped a week after the first commit, followed by 11 more releases up to 1.7 in just over three months.

<sub>PHP 8 · MySQL 8 · vanilla JS · Node.js · Socket.IO · Swift/SwiftUI · Firebase Cloud Messaging · OIDC SSO (Entra ID, Google) · Tauri · IIS</sub>

### omniX Draw Search: search and checking for CAD drawings
`Web` `tablet & phone friendly` · Nov 2026 – now · sole developer

**The problem.** Tens of thousands of drawings sit on our NAS and shared PCs, in folders only their authors understand. You need the right CAD tool just to open one, and we have four formats (a legacy one, DXF, DWG and SXF). Title blocks mix Japanese and English, so ordinary file search misses them. Checking a drawing meant reading the title block, revisions and dimensions by eye, one sheet at a time.

**What I built.** A service that watches the drawing folders, turns every sheet into a PDF and extracts its text together with where that text sits on the page. Many of our drawings use a format with no published spec and no command-line export, so I worked out the format and built our own converter. Search combines keywords with vector search, matches drawing numbers exactly, and every chat answer points to the spot on the sheet it came from. For checking, it runs automatic tests on title blocks, revision tables, dimension chains and dates, compares sheets against each other and quotes our company standards. An engineer confirms every result. File Search uses the same engine for the ordinary office documents on our file shares.

**Impact**
- Drawings in six CAD file types open, search and get cited in a browser. Nobody needs a CAD licence just to look at a sheet.
- About 39,000 drawings searchable, plus more than 370,000 office documents in File Search (Dec 2026).
- Built so all of its AI can run on our own hardware. An on-site AI box is the next step.
- From a standalone converter to production release 1.1.1 in three weeks, with 762 automated server tests.
- Shrank the document index from 179 GB to 14.7 GB by capping how much of each machine-log file gets indexed, and cut a slow admin query from 6 seconds to 0.16.

<sub>Python · FastAPI · SQLite FTS5 · vector search · Nemotron chat, vision and embedding models · pdf.js · ezdxf · RapidOCR · LibreOffice · pm2 · IIS</sub>

### N-Support: the support team's portal
`Web` `staff apps for iPhone, iPad & Android` · 2024 – now · lead developer

**The problem.** Our support staff look after the companies, dealers and suppliers who use N-Client. They need one place to talk to them, share files, manage their accounts and see how their machines are doing. By 2026 the portal had rough edges: emails arrived in garbled Japanese, push notifications sometimes didn't arrive or did nothing when tapped, it looked dated, and there was no English.

**What I built.** I've led N-Support since 2024 and kept modernising it piece by piece. The staff side of N-Messenger got threads, reactions, @mentions and broadcasts that reach every client, supplier or dealer at once. Managers can place their inkan seals on supplier PDFs in the browser, so approvals happen right in the chat. I replaced the old file manager with my own, restyled about 60 pages in one Material Design theme, and added a live Japanese/English switch. Later came an activity monitor and a mobile API for the staff apps on iPhone, iPad and Android. This is also where the team watches our machines (see the machine data platform below).

**Impact**
- Emails arrive in readable Japanese, and tapping a notification opens the right chat.
- One announcement reaches every customer company, each in its own chat.
- Reviewed the portal's security and hardened sign-in and notifications.

<sub>PHP · MySQL · JavaScript · Socket.IO · Firebase Cloud Messaging · pdf.js · pdf-lib · Leaflet · IIS on Windows Server</sub>

### N-Client: customer portal and apps
`Web` `iPhone & iPad` `Android phones & tablets` · 2023 – now · lead developer

**The problem.** Companies that run our crushers, hydro plants and drilling rigs needed one place to reach our support team, follow parts orders, consignment stock and recycling points, swap files with us and keep an eye on their machines.

**What I built.** I started the web portal from scratch in 2023 and have led it since, with teammates building much of the early UI. It has sign-in with QR codes on printed login cards, a dashboard, N-Messenger chat with support, parts ordering and tracking, consignment inventory, recycling points, a file desk, and live machine pages. Hydro plants refresh every 10 seconds, and one crusher model has an interactive WebGL panel in the browser. In late 2026 I designed a Mobile API of about 40 routes. The server and both apps work from one shared contract document, and v1 went in without changing any existing PHP or the database schema. I wrote the briefs, and Claude Code built the native apps from them: SwiftUI for iPhone and iPad, and Kotlin with Jetpack Compose for Android phones and tablets. Both are on the App Store and Google Play.

**Impact**
- Customers can now reach support and handle orders and files from a phone or tablet, not just at a desk. Machine data comes to the apps next.
- Our support page now recommends N-Messenger as the fastest way to reach us.
- Hydro plant owners can watch their output live and download it as CSV.
- Both apps went from first build to the App Store and Google Play in about a month.

<sub>PHP 8 · MySQL / AWS RDS · Bootstrap · jQuery · Socket.IO · Swift/SwiftUI · Kotlin/Jetpack Compose · Firebase · Unity WebGL · IIS</sub>

---

## More things I've built

- **N-Messenger.** The real-time chat between N-Client and N-Support. I built the Node.js/Socket.IO server that replaced the old push-and-reload flow, so messages, edits, reactions, read receipts and broadcasts arrive instantly. Firebase only steps in when someone is offline.
- **Machine data platform ("Array of Things").** A server I designed that turns PLC logs from Keyence, Mitsubishi and Raspberry Pi controllers into live and analysis APIs for our stone crushers, crusher plants, small hydro plants, solar and drilling machines. A teammate wrote most of the crusher-model APIs. It emails the team when a hydro generator's output drops, and shows every machine with a known location on a live map. Its Control Centre moved our machine register (more than 380 machines) out of Excel into an editable web registry, so a machine whose data feed has stopped stands out instead of getting lost in the list.
- **OmniX Search.** Our in-house AI assistant. Its chat models run on our own servers, and it answers questions about our shared drives with citations. It also reads scanned business cards into searchable contacts, turns your own card into an Apple Wallet pass, and lets anyone ask plain-language questions about machine data and get a chart back. 21 releases so far, 18 of them in one three-week push in July 2026.
- **N-Global API.** The shared backend for the N-Global apps: sign-in and device checks, parts orders, QR login, and engines that turn crusher logs into daily operating hours.
- **Nakayama Cloud Services.** A private cloud on clustered on-premise servers that hosts 20+ of our applications, plus an admin panel that sets up new hosting accounts from one screen.
- **Smaller pieces.** A bilingual machine-manual portal, and a redesign of the N-Global homepage that replaced every front-end framework with one stylesheet and plain JavaScript (about 21,000 lines lighter). On the side, I built a tool to help Indian engineering applicants see which IIT/NIT programmes their JEE rank could reach.

## Achievements

- Co-inventor of **Japanese Patent No. 7781410**, an electronic signature management system and verification program (電子サイン管理システム及び電子サイン確認プログラム). We filed it in 2021, it was granted on 28 November 2025, and Nakayama Holdings holds it.
- A second patent application, for omniX, is filed in Japan.
- **2nd place nationwide** at the L&T Product Development Hackathon in India. I led the IIT Roorkee team as Institute Team Captain, against more than 5,000 teams.
- Project leader for the CONNECT theme of our FY2024 (令和6年度) Go-Tech R&D project.
- Three native apps on the App Store and Google Play in 2026: N-Relay for iPhone/iPad, and N-Client for iPhone/iPad and Android.
- More than 1,000 trade documents now shared through N-Messenger with no paper copies.
- Built a converter for an undocumented legacy CAD format, so those drawings can finally be opened and searched in a browser.
- Built and run Nakayama Cloud Services, hosting 20+ of our applications on our own servers.

## How I work

- My newer products (N-Relay, omniX Draw Search, the N-Client apps and the socket servers) move through Development → Testing → Pre-Production → Production branches, with versioned release notes in Japanese and English for the apps people use.
- Progress logs and decision records live in the repo. For omniX Draw Search, the user guide, developer manual and release slides are rebuilt from the repo with every release.
- Tests: 762 server tests on omniX Draw Search, 504 unit tests on the N-Relay iOS app, 54 on the machine-data socket server.
- Since mid-2026, Claude Code writes much of my code from briefs and specs I write. The N-Client apps were built that way, and so was a large share of N-Relay and omniX Draw Search. I make the design decisions, review the work, test on live accounts and run every release.
- Teammates built parts of the early N-Client UI, N-Support's crusher pages, most of the crusher-model APIs on the machine data server, parts of the N-Global API and much of the N-Global homepage. I'm grateful for all of it.

## Tech I use

| Area | Tools |
| --- | --- |
| Languages | PHP, JavaScript, Python, Swift, SQL, C#, C/C++, Java, Bash, PowerShell |
| Web | Vanilla JS, React, Next.js, Angular, Bootstrap, jQuery, pdf.js, Leaflet, Chart.js |
| Mobile | SwiftUI, React Native |
| Backend & real-time | Node.js, Express, Socket.IO, FastAPI, Flask, Django, .NET / SignalR |
| Data | MySQL / MariaDB, SQLite (FTS5), AWS RDS, Power BI |
| AI & search | RAG, vector search, Ollama, NVIDIA models (Nemotron), Fess, OCR, PyTorch, scikit-learn, pandas |
| Infra & cloud | Windows Server + IIS, pm2, AWS (EC2, Lambda, RDS, S3, Route 53, IAM), Azure / Entra ID SSO, Firebase, Tauri |
| IIoT & hardware | Keyence and Mitsubishi PLCs, Raspberry Pi, Arduino |
| Tools | Git & GitHub, Claude Code, Postman, Jira, Notion, Figma, Adobe XD, Photoshop, Premiere Pro, After Effects, Unity |

## Right now

- Learning data warehousing and BI (star schemas, ETL, dashboards) through graduate coursework, and reading up on AI agents and NVIDIA's agent tooling.
- Always up for a chat about on-premise LLMs, RAG over technical drawings, real-time messaging with Node.js sockets, and IIoT for manufacturing.

## Outside work

I live in a small town in Saga. I make Japan travel and lifestyle videos for YouTube and Instagram and play badminton, and I once produced a Pixar-style animated short film.

---

![GitHub stats](https://github-readme-stats.shion.dev/api?username=ramkumar-iitroorkee&theme=default&hide_border=false&include_all_commits=true&count_private=true)<br/>
![GitHub streak](https://streak-stats.demolab.com/?user=ramkumar-iitroorkee&theme=default&hide_border=false)<br/>
![Top languages](https://github-readme-stats.shion.dev/api/top-langs/?username=ramkumar-iitroorkee&theme=default&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

[![Profile views](https://komarev.com/ghpvc/?username=ramkumar-iitroorkee&icon=0&color=0)](https://visitcount.itsvg.in)
