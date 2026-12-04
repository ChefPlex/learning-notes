# How Quickly Could Your Company Change Its Cryptography?

How quickly could your company change its cryptography in production? Not on paper. In production.

A few years ago, I helped lead an encryption rollout across about 300 services, 100 engineering teams and 10 cloud environments. Cryptography wasn't the hardest part, the legacy services without a clear owner were.

That program came to mind again when I read the Guardian's and CNN's coverage today. Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle (it's a big list) issued a joint statement urging organizations to move faster on NIST's post-quantum standards. U.S. agencies said AI companies had disclosed findings affecting cryptography in use now.

If I got handed this program, I would ask one question. If we needed to replace an algorithm across our highest-risk systems, how long would it take to make the change and prove it worked?

In my experience, most teams cannot answer that yet, so answering it becomes the first phase of the program. Start with data that has to stay confidential for years, since traffic captured today could be decrypted later. Pick a few critical workflows and trace the cryptography from the client, through the load balancer, to the backend. Identify who signs the software and who owns the certificates. For each dependency, ask the question we kept asking on the rollout: who can actually make the change? Your team, a platform team or a vendor? Get this discovery right and the rest of the program has something to stand on.

On our rollout, we did not coordinate with 100 teams one at a time, we broke them into groups by management chain and their services by new/current/legacy, and each group became its own parallel workstream. We worked with the cryptography architects on a sidecar proxy for encryption in transit, and that one solution moved many of our legacy applications across with little friction. For the next set, we mapped each service through all of its connective tissue.

That is where the surprises live ... if a gateway terminates TLS and opens a new connection to the backend, that second connection has its own cryptography to migrate.

The step I would not skip: before you roll new cryptography out everywhere, prove it on one path in production, with one team accountable for it. Confirm what the client and server actually negotiate, and check for silent fallback to the old algorithm. Test older clients. Rehearse the rollback. If a vendor owns a component, get a supported version and a date you can put in the plan.

Finally, bring the pilot results to your next leadership meeting to drive priority, funding, resourcing and timing. They show leadership what you can do now, what needs a solution design, what is waiting on a vendor, and where ownership is still unclear.

How long would it take your team to prove it?

Sources:

- Guardian coverage: https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption
- CNN coverage: https://www.cnn.com/2026/12/03/business/encryption-threat-post-quantum-computing-intl
- U.S. government statement (ONCD, NSA, CISA): https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- Industry joint statement: https://www.anthropic.com/news/joint-statement-post-quantum-cryptography

*Published on LinkedIn, December 3, 2026.*
