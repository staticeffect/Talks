# Talks
Slides and Files from talks I have given

| Talk | Venue | Date | File |
|---|---|---|---|
| Creating a Memorable Interview | ShellCon (Career Hall) | Oct 2021 | [PDF](Creating-a-Memorable-Interview-ShellCon-2021.pdf) |
| HTTP2 and You: A Bug Hunter/Pentester's Guide to HTTP2 (Part 1) | — | 2018 | [PDF](HTTP2-and-You-A-Bug-Hunters-Guide-to-HTTP2.pdf) |
| Let's Talk About WAF (Bypass) Baby | — | 2019 | [PDF](Lets-Talk-About-WAF-Bypass-Baby.pdf) |
| It's Just a Flesh Wound: How Low to Medium Vulns Can Own Your Site | — | Aug 2017 | [PDF](Its-Just-a-Flesh-Wound-Low-to-Medium-Vulns.pdf) |
| The Open Web Application Security Project (OWASP Overview) | — | Jun 2017 | [PDF](OWASP-Overview-2017.pdf) |

## Companion files

**Let's Talk About WAF (Bypass) Baby** — nghttpx configs for proxying HTTP/2 through Burp (from slides 25-26):
- [`browser-to-burp.conf`](browser-to-burp.conf) — first nghttpx instance: browser (HTTP/2) → Burp (HTTP/1.1)
- [`burp-to-server.conf`](burp-to-server.conf) — second nghttpx instance: Burp (HTTP/1.1) → server (HTTP/2)
