# About

## What Is the AI Security Matrix?

The AI Security Matrix helps you find AI-enabled security testing tools for your engagements.

Searching for them leads down a rabbit hole. GitHub stars, blog reviews, Reddit threads, and it's still hard to tell what's what. The matrix categorizes each tool by purpose and testing scope. Its flags point you to files and advisories worth checking before you run a tool.

## What is an AI Security Tool?

An AI security tool evaluates the security posture of a system during an assessment, with a language model doing part of the work. Teams use them for vulnerability assessments, penetration testing, and red team engagements.

Their scope runs in two directions. Some point at traditional targets like web apps, enterprise systems, and cloud. Others are built to test AI systems themselves: model scanners, prompt injection testing, agent and RAG assessment.

## Who it is for

Anyone running security assessments. Pentesters, red teamers, bug bounty hunters, and the defenders who need to know what those tools do.

The scope labels tell you which tools point at your targets, whether that's web applications, internal networks, Active Directory, cloud, reverse engineering, or AI systems themselves. Last updated shows the most recent push or release. Recent activity alone cannot tell you whether a maintainer will fix a problem.

## What the AI Security Matrix is not

The matrix does not rank tools and does not test them. Nothing here has been verified to work as described, so treat every listing as a starting point you check yourself.

## Can you trust these tools?

The AI Security Matrix flags risk to give you a starting point, but treat everything here as unsafe until you vet and test it yourself.

## What you take on by using it

We read public repositories and published advisories. We never run the tools. File checks cover source code, installation instructions and configuration. They skip tests, examples and datasets.

## What reaches your machine

Installation flags a command that downloads and runs a script in one step. Earlier checks also flagged scripts that run automatically during installation.

Host access flags a request for the Docker socket, privileged mode or host networking. Earlier checks also flagged mentions of those settings. Check which ones your container uses.

## Where your data goes

Telemetry marks a telemetry library import or call. Earlier checks could flag a service name alone. Check whether your setup sends usage data. A model provider may still receive data even when this flag is absent.

## What you cannot establish

Licence marks a missing licence file or a discrepancy between the README and the licence file.

Opaque files include binaries, minified files and long strings that look encoded. Check what the tool uses them for.

## Known flaws

No fix listed means the project has published a security advisory about its own code and hasn't named a fixed version yet. Read the advisory before you run the tool. Advisories that already have a fix still appear in the tool's details, but they don't raise the flag.

## None of this is an accusation

Plenty of good tools need root, and most projects vendor something. Running as root inside a container the tool brought with it is normal, and is not flagged. A flag presents a risk for you to weigh, not a verdict.

None means all six checks ran and found no matches. Partial means some results are missing. Open the entry to see which checks ran.

## Creators

Joe Vest

The threat gets a vote. If you build a defense without understanding how an adversary actually operates, you're not making security decisions. The threat is making them for you.

Joe has spent over 20 years in cybersecurity, the last 15 focused on offensive security operations.

He is not interested in findings-based testing that grows a backlog of vulnerabilities. He focuses on the threat perspective: understanding adversary behavior to drive measurable disruption.

He is a hands-on technical lead who would rather solve systemic issues than document theoretical flaws, and relays complex technical concepts in a way engineers can use.

- Adversary disruption. Moving past simulation to whether a system can detect and stop a specific threat before it has impact.
- Bridging the gap. Working between offensive and defensive teams to turn technical insight into better visibility and response.
- Focusing on what matters. Pruning the noise to concentrate effort where it affects a threat's ability to succeed.

He is here to disrupt the threat's ability to succeed, not just document it.

Joe wrote Red Team Development and Operations, hosts the Red Team Guide, built a cybersecurity company that later merged with SpecterOps, and led Cobalt Strike strategy post-acquisition.

---

_Source: <https://aisecuritymatrix.com/about.html>_
