# learning-notes

Notes on things I'm learning, thinking about, and trying to understand better. Mostly centered on security engineering, distributed systems, program management craft, and how AI changes all of the above.

It is a working notebook, made public on the theory that thinking out loud is more useful than thinking in private - for me and occasionally for whoever stumbles across it.

Some of this will be wrong. Some of it will get updated as I learn better. That is the point.

---

## Start Here

Pick the line that matches why you came. Each one is a single document to read first.

| If you are… | Read first | Then |
|:---|:---|:---|
| New to program management, or coming from another field | [Introducing PM Concepts to Career Changers](https://github.com/ChefPlex/teaching-notes/blob/main/project-management/pm-for-career-changers.md) in teaching-notes | [TPM Craft](tpm-craft-notes.md) |
| A program manager who wants the craft, not the certification | [TPM Craft: Notes on Running Programs at Scale](tpm-craft-notes.md) | [Baseline Before You Promise](articles/baseline-before-you-promise.md) |
| A TPM about to work on a security or encryption program | [Cryptography Fundamentals for TPMs](cryptography-fundamentals-for-tpms.md) | [Lessons from Large-Scale Encryption Programs](lessons-from-large-scale-encryption-programs.md) |
| Leading AI adoption or governance | [Lessons from Putting AI Into a Company](lessons-from-putting-ai-into-a-company.md) | [Healthcare AI Governance: From Policy to Proof](articles/healthcare-ai-governance-from-policy-to-proof.md) |
| About to run a RAG or retrieval program | [RAG for TPMs: Think of It as a Lens](articles/rag-for-tpms.md) | [Enterprise RAG Program Playbook](https://github.com/ChefPlex/ai-automations/blob/main/ai-programs/enterprise-rag-program/enterprise-rag-program-playbook.md) in ai-automations |
| Preparing to lead an incident | [SANS LDR553: Cyber Incident Management](sans-ldr553-course-notes.md) | [Cyber Incident Management Playbook](https://github.com/ChefPlex/security-program-playbooks/blob/main/cyber-incident-playbook.md) in security-program-playbooks |

These are notes, not templates. When you need something to fill in, the [portfolio guide](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md) points to the working documents.

---

## What Is Here

### Technical Concepts

| Note | What It Covers |
|------|---------------|
| [Security Concepts for TPMs](security-concepts-for-tpms.md) | Working notes on the security, distributed systems and compliance concepts that come up most in large-scale platform security programs - encryption, PKI, TLS, zero trust, compliance frameworks, and emerging AI security considerations. Written from a TPM perspective: enough to be useful in the room, not a deep implementation guide. |
| [Cryptography Fundamentals for TPMs](cryptography-fundamentals-for-tpms.md) | Symmetric and asymmetric encryption, hashing, digital signatures, certificates and PKI, key management, deprecated algorithms, and the questions worth asking during technical reviews. Written for TPMs who need to understand what the engineering team is building without becoming cryptographers. |
| [Lessons from Leading Large-Scale Encryption Programs](lessons-from-large-scale-encryption-programs.md) | What nobody tells you at the start. Seven lessons from encryption modernization at scale: why analysis time is the thing to protect, executive visibility as a lever rather than reporting, automating the count so status is observed instead of self-reported, why priority is displacement and does not propagate down the chain on its own, what we were wrong about at the outset, and how these programs actually end - at diminishing returns, with the scope reduced deliberately, not at 100 percent. Companion piece: [Encryption Program Playbook](https://github.com/ChefPlex/security-program-playbooks/blob/main/encryption-program-playbook.md) in security-program-playbooks. |
| [Lessons from Putting AI Into a Company](lessons-from-putting-ai-into-a-company.md) | What nobody tells you at the start. Eight lessons on AI adoption and governance: why you are never introducing AI but getting control of something already running, how fear and enthusiasm both distort the map, why the headcount objection is rational and what actually answers it, showing people it helps rather than mandating use, how a human review gate rots into a rubber stamp and how to calibrate friction to consequence, why buying paid accounts is a data-loss control rather than an enablement budget, and why provenance is the same question library science answered for the early web - who made this, who is answerable, and how do you get back to them. Plus why agents agreeing with each other is not verification, and a guardrail coverage template. Companion piece: the [frameworks](https://github.com/ChefPlex/ai-automations/tree/main/frameworks) in ai-automations. |

### Craft and Practice

| Note | What It Covers |
|------|---------------|
| [TPM Craft: Notes on Running Programs at Scale](tpm-craft-notes.md) | Things learned running security, infrastructure, and compliance programs at enterprise scale that are not in any certification curriculum. On starting programs, planning, execution, stakeholders, teams, reporting, and finishing. Updated as the work teaches new things. |
| [Running a TPM Practice](running-a-tpm-practice.md) | Leading 15+ consultant TPMs placed at client sites, at Taos from 2011 to 2018: what I tested for when hiring, landing new TPMs at a site, keeping a practice together across sites with a monthly topic meeting and dinner, and what I did, in order, when a placement went wrong. |
| [Building Program Management Where There Was None](building-program-management-where-there-was-none.md) | Setting up program management inside a cryptography group that had none, at a large SaaS company. The order I put things in (stakeholders, then level-of-effort estimation, then delivery expectations, reporting last), and why reading the PMI process groups as a dependency chain pointed to it, what it cost in the first few sprints, and how the group reached on-time delivery within six months. Companion piece: [Rescuing Work That Is Off Track](https://github.com/ChefPlex/tpm-templates/blob/main/rescuing-work-that-is-off-track.md) in tpm-templates. |

### Course Notes

| Note | What It Covers |
|------|---------------|
| [SANS LDR553: Cyber Incident Management](sans-ldr553-course-notes.md) | Notes from completing SANS LDR553, taught by Steve Armstrong-Godwin. The course is not about technical IR - it is about leading the humans in the room when facts are incomplete and executives are impatient. Covers the 3 Whats executive briefing format, uncertainty discipline, credential blast-radius thinking, supplier incident management, and the GenAI component. Includes a summary of the capstone playbook produced during the course; a later, restructured version is the [Cyber Incident Management Playbook](https://github.com/ChefPlex/security-program-playbooks/blob/main/cyber-incident-playbook.md) in security-program-playbooks. |

### Articles

| Folder | What It Contains |
|--------|----------------|
| [articles/](articles/) | The long versions of what I post on LinkedIn, kept here so they can be found and read in full. Newest first. A good one to start with: [RAG for TPMs: Think of It as a Lens](articles/rag-for-tpms.md). |

### Teaching Material

The Year Up decks, the career-changer course and the Thanksgiving deck are things I taught, so they are in [teaching-notes](https://github.com/ChefPlex/teaching-notes/tree/main/project-management).

---

## Where the AI Security Material Actually Lives

This section used to promise an "AI/ML Security: A TPM's Field Guide" covering prompt injection,
model governance, and the compliance landscape for AI systems. **Most of it got written, and none of
it got written here** - it shipped into the repos where it was useful instead:

| Topic | Where it landed |
|-------|----------------|
| Prompt injection, trust boundaries, permission-aware retrieval | [enterprise-rag-security](https://github.com/ChefPlex/security-program-playbooks/tree/main/enterprise-rag-security) in security-program-playbooks |
| Model governance, execution tiers, where AI belongs in a company | [frameworks](https://github.com/ChefPlex/ai-automations/tree/main/frameworks) in ai-automations |
| AI tooling under HIPAA and SOC 2, BAA gating, data classification | [AI Tooling in Regulated Environments](https://github.com/ChefPlex/security-program-playbooks/blob/main/ai-tooling-regulated-data.md) |

Leaving a "coming soon" up while the work sits finished in the next repo over is worse than never
having listed it, so the list is replaced with pointers. **The lesson generalizes: a per-repo roadmap
goes stale the moment work ships somewhere else, and nobody re-reads a roadmap to notice.**

## Still Unwritten

Honest about these, and they are not scheduled. They get written when there is something to say
that is not already said better elsewhere.

| Note | What It Would Cover |
|------|-------------------|
| Identity and Access Management Concepts | Authentication vs. authorization, OAuth, SAML, MFA, privileged access management - the concepts behind IAM programs |
| Cloud Security Architecture | Shared responsibility model, cloud-native security controls, multi-cloud security considerations - what changes when the infrastructure is someone else's |
| Working with Compliance Teams | How to build a productive working relationship with GRC, what they need from you, and how to avoid the most common friction points |
| Book Notes: An Elegant Puzzle | Will Larson's systems-oriented approach to engineering management |
| Book Notes: The Staff Engineer's Path | Tanya Reilly's framework for operating at senior individual contributor level |

---

## How I Think About This Repo

The job of a Technical Program Manager in security is to connect three groups that don't naturally talk to each other: engineering teams who think in systems and code, compliance and legal teams who think in requirements and controls, and executive stakeholders who think in outcomes and risk.

Being effective at that intersection requires more than process skills. It requires enough technical fluency to understand what the engineering team is building and why it matters, enough compliance literacy to know when a regulatory requirement changes the plan, and enough domain knowledge to make the tradeoffs visible to the people who need to make decisions.

These notes are how I build and maintain that fluency. They're written for TPMs, not engineers - the goal is practical understanding, not implementation depth.

---

## A Note on Currency

Security and AI are fast-moving fields. Notes here reflect my understanding at the time they were written. Where I know something has changed, I will update it. Where I am uncertain, I will say so.

If something here is wrong or outdated, open an issue. Getting it right is more important than being right the first time.

---

*Maintained by [Eric White](https://www.linkedin.com/in/edwhite) | [ChefPlex](https://github.com/ChefPlex)*

## License

Copyright (c) 2026 Eric White. Licensed under [CC BY 4.0](LICENSE): use it, adapt it, put it to
work in your own program. Credit is the only condition.

---

**Part of the ChefPlex TPM portfolio** | Status: Active | [I need to… find the right document across all the repositories](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md) | [All repositories](https://github.com/ChefPlex)
