# Vaishak Rajeev's Guide to Cryptography & Network Security

An interactive guide to cryptography and network security, with simulators for the core algorithms: frequency analysis, Playfair, the extended Euclidean algorithm, square-and-multiply, CRT, GF(2⁸), AES-128 round by round, block-cipher modes, LFSRs, SHA-256, Diffie–Hellman, RSA, elliptic curves, signatures, Shamir secret sharing, S-box difference/linear tables, a power-analysis attack, the TLS 1.2 and 1.3 handshakes, a toy LWE cipher and an AUTOSAR SecOC-style MAC builder. A timeline chapter charts 55 cryptosystems and milestones from the scytale to ML-KEM, with strengths, weaknesses, how each was broken and how long it lasted.

It is the cryptography companion to the [Guide to Automotive Electronics](https://vaishakrajeev.github.io/Guide-to-Automotive-Electronics/). The content follows the NPTEL course *Internetwork Security / Cryptography and Network Security* (Prof. Sourav Mukhopadhyay, IIT Kharagpur), reordered by dependency and extended with current standards (AES-GCM, ChaCha20, SHA-3, TLS 1.3, ML-KEM, ML-DSA, SLH-DSA).

Live site: https://vaishakrajeev.github.io/Guide-to-Cryptography-and-Network-Security/

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site (HTML, CSS and JavaScript in one file) |
| `img/vaishak-portrait.jpg` | Photo on the About page |
| `favicon.svg` | Browser-tab icon |
| `robots.txt` | Allows search engines to index the site |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

No build step, no server code, no dependencies. The only external resource is Google Fonts; without internet access the page falls back to system fonts.

## Correctness

AES-128, SHA-256 and AES-CMAC are implemented from the standards and checked against the official test vectors (FIPS 197 Appendix B, FIPS 180-4, RFC 4493) every time the page loads. The results are printed in the browser console.

The simulators are teaching code: not constant-time, and several use deliberately small parameters. Do not use them to protect real data.

## Preview locally

Double-click `index.html`, or run `python -m http.server 8000` in this folder and open http://localhost:8000.

## Deploy on GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save. The site appears at `https://vaishakrajeev.github.io/Guide-to-Cryptography-and-Network-Security/` within a minute or two.
