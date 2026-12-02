<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1f6feb&height=170&section=header&text=Ishak%20Hasan%20Sabbir&fontColor=e6edf3&fontSize=44&fontAlignY=40&desc=%40sabhckr&descAlignY=64&descSize=18" alt="Ishak Hasan Sabbir — @sabhckr" width="100%" />

**Full-Stack Developer &nbsp;·&nbsp; Application Security Engineer**

*I build secure web products end to end, and I test them the way an attacker would.*

📍 Dhaka, Bangladesh &nbsp;·&nbsp; Open to roles in **Sweden / EU (willing to relocate)** or remote

[LinkedIn](https://www.linkedin.com/in/ishak-hasan-sabbir-44071a2b6/) &nbsp;·&nbsp; [Email](mailto:sabhckr3301hackerone@gmail.com)

</div>

---

## About

I started in security: bug bounty on HackerOne and part-time penetration testing of web and SaaS products. Now I work remotely for **Privacy Management Group** (Cyprus), where I redesigned the client portal (96 screens in three languages), audited the live portal (79 accessibility, privacy, security and performance findings, each with a fix) and redesigned the website and Flutter mobile app.

On my own I ship open-source projects with automated tests, CI and design docs; AbyssInject alone has 1,000+ tests running on every push.

---

## Security reviews

I review my own apps the way I'd test a client's: every finding is reproduced first, fixed with a regression test that fails without the fix, and written up. December 2026: **13 confirmed issues across four projects, all fixed.** Each result is backed by a test.

| Project | Confirmed | Highlights | Write-up |
| :-- | :-: | :-- | :-- |
| **Help Lagbe?** | 7 | **High:** a password-only session could replace a staff member's authenticator and bypass MFA. Also: open redirect via a scheme-only `next` value, a broken two-person publishing rule, and a missing per-role scope on request details. | [Report](https://github.com/sabhckr/help-lagbe/blob/main/docs/security/2026-12-audit.md) |
| **Stranger** | 3 | A client-supplied `X-Forwarded-For` defeated the per-IP cap, IP bans and rate limits. One person could trigger the auto-ban with self-minted identities. | [Report](https://github.com/sabhckr/stranger/blob/security-audit/docs/security/2026-12-audit.md) · [PR](https://github.com/sabhckr/stranger/pull/1) |
| **Blood Donation** | 2 | Open redirect via control characters (`/%09/evil.example`) after a real sign-in. Password re-checks had no attempt limit, which bypassed the sign-in lockout. | [Report](https://github.com/sabhckr/blood-donation/blob/main/docs/security/2026-12-audit.md) |
| **AbyssInject** | 1 | Archive safety checks passed on macOS only because APFS refused the files. Linux CI exposed Unicode look-alike duplicates and unbounded path depth. | [Note](https://github.com/sabhckr/abyssinject/blob/main/docs/security/2026-12-archive-extraction.md) |

---

## Featured projects

| Project | What it is | Stack |
| :-- | :-- | :-- |
| **Candor** · [demo video](https://www.linkedin.com/feed/update/urn:li:activity:7533892079391768577/) | Interview integrity for remote hiring: on-device face, gaze and audio measurement shown to the interviewer as evidence, never as a verdict. One monitoring agreement, encrypted recordings, audited replay. In development (private repo). | FastAPI, Next.js, WebRTC, MediaPipe, PostgreSQL |
| [**STRANGER**](https://github.com/sabhckr/stranger) | Anonymous text and WebRTC video chat with interest matching and built-in moderation. Stores no chat content. Unit, integration and two-browser Playwright tests. | React 19, Fastify 5, WebSocket, WebRTC, Redis, PostgreSQL |
| [**NEWSWIRE**](https://github.com/sabhckr/newswire) | Self-hosted newsroom platform: watches feeds, matches stories with transparent scoring, clusters duplicates, publishes to WordPress or signed webhooks. Bangla-aware. | FastAPI, Next.js, PostgreSQL |
| [**CLIPFORGE**](https://github.com/sabhckr/clipforge) | Turns long videos into vertical clips by snapping cuts to scene changes. SHA-256 hashes and an Ed25519-signed provenance manifest per project. Desktop + Android, v1.0 with CI. | Python, FFmpeg, Node.js, Kotlin |
| [**DHAKA: AFTER DARK**](https://github.com/sabhckr/dhaka-after-dark-unity) | Solo-built open-world Dhaka from OpenStreetMap data, with traffic, police, jobs and saves. Automated play-through tests. | Unity 6, C# |
| [**Help Lagbe?**](https://github.com/sabhckr/help-lagbe) | Confidential support and wrongdoing reporting with TOTP MFA, an encrypted identity store and role-based staff access. | Python, Flask |
| [**Blood Donation**](https://github.com/sabhckr/blood-donation) | Bangla-first community donor network with a server-enforced service area and privacy-safe donor profiles. | TypeScript |

### Security tooling

| Project | What it is |
| :-- | :-- |
| [**AbyssInject**](https://github.com/sabhckr/abyssinject) | Offline SQL injection analysis: tree-sitter parsing, control-flow and call graphs, interprocedural taint analysis. Never touches a live target; hash-chained audit log; human review required for every finding. |
| [**Stranger Inspector X**](https://github.com/sabhckr/stranger-inspector-x) | Black-box security, privacy and WebRTC assessment: HTTP surface checks (headers, CSP, cookies, TLS), a CORS probe, WebRTC candidate analysis and scope-limited packet capture. Scope enforced on every request; encrypted evidence; hash-chained audit log. |
| [**AutoXSS**](https://github.com/sabhckr/autoxss) | The XSS scanner I wrote for my bug bounty work. |

---

## Stack

**Languages:** Python · TypeScript · JavaScript · Kotlin · C# · PHP
**Backend:** FastAPI · Flask · Node.js / Fastify · PostgreSQL · Redis · SQLAlchemy
**Frontend:** React · Next.js · Vite · accessibility (WCAG)
**Security:** OWASP Top 10 · threat modelling · Burp Suite · Nmap · static analysis
**DevOps:** Linux · Docker · Nginx · Caddy · GitHub Actions · AWS (EC2, S3, IAM)
**Also:** Flutter · Electron · Unity 6 · Godot 4 · FFmpeg

<div align="center">
<br/>
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:0d1117&height=90&section=footer" alt="" width="100%" />
</div>
