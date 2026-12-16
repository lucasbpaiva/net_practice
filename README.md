*This project has been created as part of the 42 curriculum by lbalderr.*

# NetPractice

## Description

**NetPractice** is a practical networking project from the 42 curriculum designed to introduce the fundamentals of computer networking and TCP/IP configuration. Through a local web-based simulation interface, the project presents 10 progressively complex, misconfigured network topologies involving hosts, switches, routers, and external Internet connections.

The goal of the project is to analyze each broken network diagram, identify invalid or mismatched network parameters, and configure the unshaded interface fields (IPv4 addresses, subnet masks, and static routing tables) so that bidirectional packet communication succeeds across all required network goals.

### Key Networking Concepts Covered
* **IPv4 Addressing:** Structure of 32-bit addresses, octets, private vs. public IP ranges, and reserved network/broadcast addresses.
* **Subnetting & CIDR Notation:** Splitting IPv4 addresses into Network IDs and Host IDs using subnet masks (e.g., `/24`, `/25`, `/26`, `/30`), calculating block sizes, and identifying usable host ranges.
* **Layer 2 vs. Layer 3 Devices:** Understanding how switches forward frames within a single Local Area Network (LAN) versus how routers forward packets between distinct subnets.
* **Routing & Default Gateways:** Configuring default routes (0.0.0.0/0) that point to a gateway, static routes across multi-router topologies, and Longest Prefix Match (LPM) routing decisions.

---

## Instructions

### Running the Training Interface
Because modern web browsers restrict local file scripts for security reasons, the NetPractice interface must be served over a local HTTP server:

1. Download and extract the project archive provided on the 42 intranet into a local working directory.
2. Run the provided launch script:
   ```bash
   ./run.sh
   ```
   This script starts a local web server and opens the interface in your default browser.
3. **Manual fallback:** If `run.sh` does not execute properly, start a local Python HTTP server manually from the extracted folder:
   ```bash
   python3 -m http.server 49242
   ```
   Then open `http://localhost:49242` in your web browser.
4. Select the `Training` tab, enter your 42 login to load your personalized level configurations, and click `Start!`.

### Solving and Exporting Configurations
1. On each level (1 through 10), inspect the network diagram, read the objective(s) at the top, and modify the unshaded IP addresses, subnet masks, and route entries.
2. Click **Check again** to verify bidirectional packet flow in the simulation logs.
3. Once all goals display `OK`, click `Get my config` to download the exported `.json` configuration file for that level before advancing via `Next level`.

### Submission Requirements
* All **10 exported configuration files** (one per level) must be placed directly at the **root of the Git repository** alongside this `README.md`.
* During peer-evaluation, three random levels must be solved live within a limited time without external networking calculators (only basic CLI calculators such as `bc` are tolerated).

---

## Resources

### Networking Concepts & Documentation
* [What is IPv4](https://www.geeksforgeeks.org/computer-networks/what-is-ipv4/)
* [Role of Subnet Mask](https://www.geeksforgeeks.org/computer-networks/role-of-subnet-mask/)
* [Classless Inter Domain Routing (CIDR)](https://www.geeksforgeeks.org/computer-networks/classless-inter-domain-routing-cidr/)
* [Default Gateway in Networking](https://www.geeksforgeeks.org/computer-networks/default-gateway-in-networking/)
* [Difference Between Router and Switch](https://www.geeksforgeeks.org/computer-networks/difference-between-router-and-switch/)
* [Difference between layer-2 and layer-3 switches](https://www.geeksforgeeks.org/computer-networks/difference-between-layer-2-and-layer-3-switches/)
* [Routing Tables in Computer Network](https://www.geeksforgeeks.org/computer-networks/routing-tables-in-computer-network/)
* [What Is Next-Hop?](https://jumpcloud.com/it-index/what-is-next-hop)
* [Default route](https://en.wikipedia.org/wiki/Default_route)
* [Longest prefix match](https://en.wikipedia.org/wiki/Longest_prefix_match)
* [Public vs private IP address: the ranges, NAT and how to find yours](https://vmheaven.io/blog/comparisons/public-vs-private-ip)
* [Reserved IP Addresses](https://www.geeksforgeeks.org/computer-networks/reserved-ip-addresses/)

### Use of AI
AI assistance (Gemini and Claude) was used strictly as a learning aid and conceptual tutor during this project—never to generate level answers directly:
* **Conceptual Explanations:** Clarifying the roles of interfaces, subnet masks, switches, routers, default gateways, and netmask calculation shortcuts (such as the block-size method).
* **Log Debugging & Diagnosis:** Understanding NetPractice simulation log messages (such as `invalid default route on internet`, `destination does not match any route`, and `loop detected`) and troubleshooting `bc` base conversion behavior.
* **Self-Assessment Drills:** Generating custom practice quizzes on subnet boundary matching and Longest Prefix Match (LPM) routing table lookups to prepare for peer-evaluation.
* **Documentation:** Structuring and formatting this `README.md` to meet all 42 subject guidelines.
