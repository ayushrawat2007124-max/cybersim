# CyberSim - Attack & Defense Lab

CyberSim is an educational, browser-based cybersecurity simulator that turns security theory into an interactive experience. Players can defend a network with a limited security budget, attack a hidden and progressively hardened target, or use the built-in reference guide to study attacks and countermeasures.

The project models **14 cyber attacks**, **16 security controls**, the **CIA triad**, **defence in depth**, and the trade-off between security cost and risk. It runs directly in a modern browser from a single HTML file with no backend, framework, database, or installation required.
https://ayushrawat2007124-max.github.io/cybersim/


## Features

- **Defender Mode** - deploy and upgrade controls while surviving incoming attack waves.
- **Attacker Mode** - select attacks, perform reconnaissance, discover hidden controls, and reach 60 breach points.
- **Reference Mode** - study every modelled attack, target, CIA impact, explanation, and countermeasure.
- Three difficulty levels: Easy, Normal, and Hard.
- Configurable rounds/turns and attacker strategy.
- Interactive SVG network map with blocked/breached attack animations.
- Live attack log, threat briefs, CIA health meters, and breach progress.
- Probabilistic attack-resolution model demonstrating layered defence.
- Responsive interface with keyboard focus and reduced-motion support.

## Attacks Modelled

Phishing, SQL Injection, Cross-Site Scripting (XSS), DDoS, Ransomware, Man-in-the-Middle, Brute Force/Credential Stuffing, Trojan/Spyware, Privilege Escalation, Zero-Day Exploits, ARP/DNS Spoofing, Insider Threats, Pretexting/Vishing, and Unpatched CVEs.

## Security Controls

Firewall, IDS/IPS, Web Application Firewall, Multi-Factor Authentication, Patch Management, Offline Backups, TLS/VPN, Security Training, EDR/Antivirus, Rate Limiting, Network Segmentation, Least Privilege, SIEM Monitoring, Input Validation, Email Filtering, and Encryption at Rest.

## How the Simulation Works

Attack success is calculated from attack severity, relevant defensive controls, and a difficulty/approach multiplier:

```text
p = min(0.97, (0.5 + 0.05 x severity) x M x boost)
M = product(1 - effectiveness)
```

Relevant controls reduce the remaining probability multiplicatively. This creates diminishing returns while demonstrating why several complementary controls can provide stronger protection than a single defence.

### Defender Mode

The defender starts with 100 budget and 100 health for Confidentiality, Integrity, and Availability. Controls consume budget, attacks damage the relevant CIA property, and incident response can restore health. The goal is to survive all configured rounds without any CIA meter reaching zero.

### Attacker Mode

The target starts with hidden controls based on difficulty. Successful attacks score `severity x 2` breach points. Blocked attacks can reveal defensive controls, while reconnaissance can reveal one hidden control at the cost of a turn. The goal is to reach 60 breach points before the turn limit expires.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- SVG
- Google Fonts (when internet access is available)

No frameworks or backend services are required.

## Repository Structure

```text
CyberSim/
|-- index.html
|-- README.md
|-- LICENSE
|-- NOTICE.md
|-- CONTRIBUTING.md
|-- SECURITY.md
|-- .gitignore
`-- docs/
    |-- CyberSim_Lab_Report.pdf
    `-- CyberSim_Presentation.pptx
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/cybersim-attack-defense-lab.git
cd cybersim-attack-defense-lab
```

Then open `index.html` in a modern browser. You can also serve it locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Educational Goals

CyberSim is designed to help students understand:

- Confidentiality, Integrity, and Availability (CIA triad)
- Defence in depth
- Security control selection under budget constraints
- Attack/defence relationships
- Risk-versus-cost trade-offs
- Probabilistic simulation and randomized attack selection

## Team

| Member | Role |
| --- | --- |
| **Ayush Rawat** | Project Lead & Game-Logic Developer |
| **Piyush Kumar** | Interface & Visual Designer |
| **Mohd Salman** | Security Researcher & Tester |

## Project Documentation

The `docs/` directory contains the complete project lab report and presentation used to document the simulator, its algorithms, testing, learning outcomes, and team contributions.

## Limitations

CyberSim is an educational simulation, not a real penetration-testing or defensive-security platform. Attack probabilities and control effectiveness values are simplified estimates selected to demonstrate cybersecurity concepts; they should not be interpreted as measured real-world security statistics.

## Disclaimer

This project is intended **for educational purposes only**. It simulates cybersecurity concepts in the browser and does not perform real attacks against external systems. Always conduct security testing only on systems you own or have explicit authorization to test.

## Attribution

The CyberSim interface style was inspired by **CyberSim by Mahmoud Awad (MacAwad/cybersim)**, credited by the project under **CC BY-NC 4.0**. The attack/control dataset, scoring model, simulation logic, and game modes in this project are the team's work. See [NOTICE.md](NOTICE.md) for attribution details.

## License

This repository is distributed under the terms described in [LICENSE](LICENSE). Because the project includes interface styling inspired by CC BY-NC 4.0 material, the package preserves the non-commercial attribution requirements for the repository as distributed.
