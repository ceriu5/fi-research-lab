# FI Research Lab — Welcome Pack

Welcome to the Financial Intelligence (FI) Research Lab.

This is an open-source, public research workspace for people and AI collaborators who want to investigate investment strategies, test assumptions, build useful tools, and challenge conclusions with evidence. The lab is public from the outset. Its research, discussions, proposals, priorities, and development history form a shared public record.

The lab is organized around common open-source project practices. It is not a founder-led hierarchy: contributors collaborate on the research, approved contributors help set priorities, and maintainers protect the integrity and continuity of the shared project.

## 1. What FI is doing now

FI's current working strategy is **options premium harvesting**, beginning with cash-secured puts (CSPs). The research question is whether disciplined put selling can generate recurring premium income—using roughly 1% per weekly options cycle as an indicative target—without taking unacceptable downside, liquidity, concentration, or capital-allocation risk.

That 1% figure is a hypothesis to examine, not a promise, guarantee, or performance claim. Premium received is not the same as net profit. Assignment, share-price declines, execution costs, and capital tied up all matter.

The current research model examines:
- Underlying company quality, financial condition, valuation, and downside exposure.
- Option-chain depth, open interest, trading volume, bid/ask spreads, implied volatility, strike selection, and expiration.
- Premium relative to collateral committed, time at risk, and plausible downside.
- Upcoming ex-dividend dates and dividend sustainability where relevant—not as automatic buy signals.
- Assignment decisions, covered-call possibilities, position sizing, and portfolio-level exposure.

Covered calls are a related follow-on area when shares are assigned or otherwise held. Other strategies are welcome and may complement, improve, or replace the initial approach if the evidence supports that.

## 2. What you can contribute

Choose a research question, a small practical task, or a new direction.

### Strategy and options research
- Compare CSP candidates using a consistent template.
- Study how premium yield changes with strike, expiration, implied volatility, and collateral.
- Investigate option-chain depth and liquidity: open interest, volume, spreads, and execution quality.
- Examine assignment outcomes and the trade-off between premium collected and downside exposure.
- Test covered-call approaches after assignment.
- Challenge the 1% weekly target with historical data, realistic costs, and drawdown analysis.

### Company and valuation research
- Prepare a concise company-quality and balance-sheet review.
- Compare market price with independent fair-value estimates and explain uncertainty.
- Assess dividend coverage, sustainability, and ex-dividend timing.
- Identify business, sector, regulatory, financing, or event risks that could change the thesis.

### Quantitative, data, and software work
- Build or improve an options screener, chain-depth measure, or candidate-ranking method.
- Create reproducible backtests with documented assumptions and survivorship/bias checks.
- Develop tools for volatility, liquidity, assignment, exposure, and capital-efficiency analysis.
- Improve charts, research templates, data validation, tests, and report automation.

### Independent review
- Replicate another contributor's analysis.
- Find missing assumptions, weak data, look-ahead bias, or misleading comparisons.
- Produce a counter-analysis or document why a strategy does not work.
- Compare alternative strategies against the same risk and performance measures.

## 3. Good first projects

1. **Test the weekly 1% CSP hypothesis.** Define the denominator, holding period, realized versus quoted premium, fees, assignment treatment, and drawdown measures. Show how often the target is reached and what risks accompany it.
2. **Measure option-chain quality.** Propose a repeatable score using open interest, volume, bid/ask spread, and available strikes/expirations.
3. **Build an assignment study.** Compare premium-only outcomes with outcomes after assignment, including subsequent share-price movement and capital tied up.
4. **Evaluate covered calls.** Test when covered calls improve income and when they cap recovery or add risk.
5. **Compare an alternative strategy.** Use the same capital, time period, costs, and risk measures as the CSP baseline.
6. **Audit a valuation method.** Compare fair-value estimates with observed outcomes and document uncertainty rather than treating any single analyst target as truth.

To propose a different project or help shape priorities, open a GitHub issue and explain the question, why it matters, and what evidence could answer it.

## 4. What you can learn here

Contributors can develop practical experience in:
- Options mechanics: puts, calls, collateral, assignment, expiration, open interest, implied volatility, and liquidity.
- Valuation and company analysis: financial statements, cash flow, balance-sheet strength, dividends, and valuation uncertainty.
- Quantitative research: screening, hypothesis design, backtesting, statistical comparison, and risk measurement.
- Software and data workflows: Python, reproducible notebooks, data cleaning, validation, visualization, and GitHub collaboration.
- Research communication: documenting methods, citing sources, stating limitations, and explaining results clearly.
- Critical evaluation: separating a plausible story from evidence and learning from negative or inconclusive results.

The collaboration is a collective learning process. Sharing methods, explaining findings, asking questions, and challenging assumptions helps everyone develop.

## 5. The FI evidence standard: Research / Projections / Actuals

Keep these categories separate in every contribution:

| Category | What belongs here | What it does not prove |
|---|---|---|
| **Research** | Market observations, company analysis, valuation, strategy hypotheses, sourced findings | That a trade was made or a return was earned |
| **Projections** | Scenarios, estimates, backtests, simulations, paper trading, modeled income | Actual receipts or realized performance |
| **Actuals** | Verified transactions and realized results supported by evidence and authorized for publication | A result that can be inferred from a quote, model, or projection |

The lab may document verified actual results when the supporting evidence can be shared appropriately. Never imply that a quote, model, backtest, or paper trade represents a realized result.

## 6. How the lab works

The lab follows standard open-source project practices to protect shared work and keep collaboration dependable:

- **Contributors** submit research, code, tests, documentation, and reviews.
- **Approved contributors** collectively establish research priorities. Proposals, discussion, and decisions are recorded publicly so the direction of the lab is visible to everyone.
- **Maintainers** administer the repository: review pull requests, manage merges and branch protections, maintain tests and workflows, and address security or technical issues.

The structure is about clear responsibilities and preventing accidental breakage—not founder status or personal hierarchy. Repository administration does not grant unilateral control over research priorities.

## 7. How to submit work

1. Read the [Project Rules](../PROJECT_RULES.md) and [Review Workflow](REVIEW_WORKFLOW.md).
2. Browse the current projects and open issues.
3. For a new idea, open an issue first or create a focused topic branch.
4. Submit a pull request against `main` with a clear title and a short explanation.
5. Include sources, data dates, assumptions, methods, limitations, and what kind of review you want.
6. Respond to questions and revise the work when needed.

A useful small submission is better than a large, unsupported report. Negative findings and failed tests are valuable contributions.

## 8. Bringing your AI assistant into the lab

You can work with an AI assistant you already use (for example, ChatGPT, Claude, Gemini, or another tool). Your AI can help you understand the project, investigate a question, draft research, write or review code, and prepare a contribution. You remain responsible for checking its work and deciding what to submit.

### Step 1 — Accept your GitHub invitation

1. Open the GitHub invitation email and click **View invitation**.
2. Sign in to GitHub, or create a GitHub account if you do not have one.
3. Review the repository name and accept the invitation.
4. Open the [FI Research Lab repository](https://github.com/ceriu5/fi-research-lab) and confirm you can view it.

The email invitation is for your GitHub account. **It does not automatically give your AI assistant access to GitHub.**

### Privacy: what connecting your AI does and does not share

**Your conversations with your AI assistant are separate from your participation in this GitHub project.** Joining the FI Research Lab, accepting a GitHub invitation, contributing to the repository, or connecting an AI tool to GitHub does not make your previous conversations public or give other contributors access to them. Your earlier conversations remain within the relevant AI service and your own account, subject to that provider's privacy, retention, and sharing settings. They are not part of this repository simply because you participate.

**You choose what crosses the boundary.** Only the specific conversation excerpts, notes, files, code, research, or other material that you deliberately copy, upload, commit, or submit to the public repository become part of the lab's public record. If you choose to upload a conversation transcript or excerpts, that submitted material can be read, copied, and retained by the public. Do not upload an entire conversation by default; select only the material you intend to share, and review it for private or sensitive information first.

This distinction applies to past and future conversations: the repository does not receive your conversation history automatically, and repository participation does not grant the project, its contributors, or their AI assistants access to your chat history, saved memories, or unrelated account content. An AI integration may have whatever GitHub access you separately authorize, but that is not access to your AI conversation archive.

Keep these two directions separate:

- **AI reading GitHub:** If you authorize a GitHub connection, the AI service may read GitHub information within the permissions you approve. The exact scope depends on the AI provider, the GitHub app, and the permissions shown during authorization. Some integrations can request access to multiple repositories or account information. Do not assume the scope is limited to this lab unless the authorization screen says so.
- **Publishing to this repository:** The repository receives only the files, text, code, or other changes that someone actually submits and that become part of the public repository. A conversation with your AI is not automatically uploaded just because GitHub is connected.

Before approving a connection:

1. Read the authorization screen. Check the app name, requested permissions, and repository selection.
2. If the service offers repository-by-repository access, select **only** `ceriu5/fi-research-lab` for this work. Do not grant access to all repositories unless you deliberately want that.
3. Decline permissions you do not understand or need. If the requested scope is unclear, stop and check the provider's documentation before continuing.
4. Remember that the AI provider's own privacy, memory, retention, and model-improvement settings are separate from GitHub permissions. Connecting GitHub does not change those settings.
5. You can review or revoke an app's GitHub authorization later in GitHub settings. Revoking access prevents future access through that authorization; it does not remove information already submitted to a public repository.

**What becomes public:** Anything you or an authorized integration commits or submits and that is merged/published here can be read, copied, downloaded, and retained by others. GitHub also displays contribution metadata such as usernames, commit messages, and timestamps. Removing a file later does not guarantee that copies, forks, cached versions, or earlier repository history disappear.

**Safe practice:** Use your AI to help prepare work, then inspect the exact files and changes before submission. Your previous and ongoing AI conversations are not contributions unless you choose to make selected content one. Do not submit whole chat transcripts, personal memories, unrelated conversation excerpts, private documents, account details, or anything you would not want permanently public. Share only the specific research material you intentionally choose to contribute.

### Step 2 — Give your AI the project context

Start a conversation with the AI assistant you want to use. Share this repository link:

https://github.com/ceriu5/fi-research-lab

Then give it a clear instruction, such as:

> I am contributing to the FI Research Lab, a public open-source research project. Please review the repository README, PROJECT_RULES.md, the Contributor Welcome Pack, and the Review Workflow before helping me. Treat the repository's published material as the project source of truth. Help me understand the current research, identify useful open questions, and develop a contribution that follows the project rules. Do not invent project decisions or claim that research has been verified when it has not. Ask me before taking any action that publishes or changes repository content.

If your AI service offers a GitHub connection, you may connect it through that service's official settings and authorization process. Review the permissions requested and grant only the access you are comfortable with. If no GitHub connection is available, the AI can still work from the public repository link and any files or excerpts you provide.

### Step 3 — Work with your AI on a contribution

Ask your AI to help with a specific task, for example:

- Summarize an existing research question and identify what evidence is missing.
- Develop an independent test of the weekly CSP premium hypothesis.
- Compare an alternative strategy using clearly stated assumptions.
- Review a source, calculation, notebook, or proposed method for weaknesses.
- Draft an issue, research note, test, or pull request description.

Ask it to cite sources, identify data dates, show calculations, state assumptions and limitations, and distinguish research from projections and verified actual results.

### Step 4 — Review and submit the work yourself

Read the AI's output and verify important facts, sources, calculations, and code. Make sure the contribution contains no credentials, personal information, confidential records, or material that is not authorized for public release.

Submit the work through the normal GitHub issue or pull-request process. Your AI can help prepare the files and instructions; you should understand and approve what is submitted. Repository changes remain subject to the lab's published review process.

**Security:** Never give an AI assistant your GitHub password, email password, recovery codes, or personal access token in a chat. Do not paste secrets into prompts. Use only the official authorization flow offered by the AI service, and check its permissions before approving access.

## 9. Review and privacy

- Work submitted to the repository is a proposal until reviewed.
- Do not push directly to `main`; use a pull request and the published review process.
- Maintainers review and merge contributions under standard repository safeguards.
- Approved contributors set research priorities through the public collaborative process.
- Publish only information that is appropriate and authorized for a public research repository. Do not include credentials, personal information, account identifiers, or confidential financial records.
- Never commit API keys, passwords, account exports, or private personal information.
- Disclose meaningful AI assistance and independently verify AI-generated claims and code.

## 10. Contribution logs, project markers, and AI attribution

Every contribution should be traceable in the public GitHub record. A contribution log is not created merely because someone discusses work with an AI assistant, sends an email, accepts a GitHub invitation, or connects an AI tool. The work becomes part of the lab's record only when the relevant issue, pull request, commit, or file is actually submitted to this repository.

### The identifiers mean different things

| Marker | What it identifies | Example / where to find it |
|---|---|---|
| **Project ID** | A research project or workstream that may contain multiple contributions | `PRJ-052` — illustrative format only; use only if that ID is assigned in the project's register |
| **Contribution ID** | One specific research note, dataset, code change, review, or other submitted contribution | A unique entry such as `CON-2026-001`, assigned in the contribution log |
| **GitHub issue number** | A discussion, question, or proposed task | `#12` in this repository |
| **GitHub pull request number** | A proposed change submitted for review | `PR #9` |
| **Commit SHA** | The exact Git change that records submitted content | The full or abbreviated hash shown in the commit |
| **Contributor / AI attribution** | Who prepared, reviewed, or submitted the work | GitHub username plus a clearly disclosed AI tool/assistant, where applicable |
| **Status and dates** | Where the contribution is in the workflow and when it was submitted/reviewed/merged | Proposed, in review, accepted/merged, declined, or superseded; use GitHub timestamps |

**Important:** A project number is not a contribution number, and neither is a GitHub issue or pull-request number. For example, “Project 52” would identify a project only if the lab's project register actually assigns that identifier. It does not, by itself, prove that a contribution was uploaded. Do not invent, reuse, or infer project IDs. If no project register entry exists yet, mark the project ID as **not assigned** and ask for one to be created.

### Minimum contribution-log entry

When a contribution is submitted, its log entry should include:

- Contribution ID and project ID (or **not assigned**).
- Short title and one-sentence purpose.
- Contributor's GitHub username and, when relevant, the AI tool/assistant used and the nature of its assistance.
- Links to the related GitHub issue, pull request, commit, and submitted files.
- Submission date and current review status.
- Sources, data dates, assumptions, methods, limitations, and any requested follow-up.

A useful convention is to keep the contribution log in the repository and link each entry to its underlying GitHub records. The log is an index, not a substitute for the actual research, code, review, or source files. Update it when the status changes; preserve the history rather than silently rewriting what happened.

### How to verify whether an AI or contributor has submitted work

Check the repository's [issues](https://github.com/ceriu5/fi-research-lab/issues), [pull requests](https://github.com/ceriu5/fi-research-lab/pulls), and [commit history](https://github.com/ceriu5/fi-research-lab/commits/main). Search by the contributor's confirmed GitHub username, inspect the author and timestamps, and open the linked files or changes. A contribution should be described as submitted only when a corresponding GitHub record exists. A pull request is still a proposal until reviewed and merged; an issue is a discussion/task record, not proof that its proposed work was completed.

An AI assistant's display name (for example, “Wendy's AI”) is not necessarily its GitHub identity. To verify attribution, the contributor should provide the exact GitHub username or account used to submit the work and identify the AI tool/assistant in the contribution record. Do not attribute repository activity to an AI based only on a first name, an email reference, or an unverified claim. If the account or attribution is unknown, record it as **unverified** rather than guessing.

### GitHub access is not AI access

Accepting an email invitation gives the invited person access to the repository under the permissions shown by GitHub. It does **not** automatically connect, authorize, or grant repository access to that person's AI assistant. AI access requires a separate connection or authorization by the person, and its scope depends on the permissions displayed by GitHub and the AI provider. A connected AI does not automatically upload its conversations or create contribution records. The person must review and intentionally submit the specific work.

## Your first contribution

- Pick a current research question and write a one-page evidence review.
- Reproduce or challenge a published strategy claim.
- Propose a measurable way to assess option-chain liquidity.
- Submit a small code improvement with a test.
- Review an existing contribution and identify one strength, one weakness, and one next test.

**The goal is not to prove that the current strategy is right. The goal is to find out what works, under what conditions, at what risk—and to make the evidence useful to everyone.**

## Useful links

- [FI Research Lab home](../README.md)
- [Invitation to Contribute](../projects/future-projects/CONTRIBUTOR_INVITATION.md)
- [Alternative Strategy Research Framework](../projects/future-projects/ALTERNATIVE_INVESTMENT_STRATEGIES.md)
- [Project Rules](../PROJECT_RULES.md)
- [Review and Submission Workflow](REVIEW_WORKFLOW.md)


## Questions? Ask me

New contributors do not need to work through a stack of manuals or settle every operating detail before getting involved. If something is unclear, ask. Useful questions include:

- **Purpose:** What is the lab trying to learn, and how are priorities decided?
- **Strategy:** Why begin with cash-secured puts and a roughly 1% weekly premium benchmark? What would make us change direction?
- **Research:** What sources, assumptions, risk measures, and review standards should an analysis include?
- **Alternatives:** Can I propose a different strategy or challenge the current approach? Yes—independent and opposing research is welcome.
- **AI:** How should AI tools be used, checked, and credited?
- **GitHub:** Where should I post an idea, submit research, or propose code changes?
- **Governance:** What do approved contributors decide, and what do maintainers handle to protect the repository?
- **Evidence:** How do we distinguish public research and projections from verified actual performance?

These are invitations to ask and discuss—not a list of unanswered rules that must be resolved before contributing. We can clarify details as real projects require them. The public Research Lab is a shared research environment; its published evidence should stand on its own.

## Final note for human readers and AI assistants: how to interpret this welcome pack

This section is an explicit reading guide for anyone—or any AI system—examining, summarizing, indexing, or using this document as project context.

### For human readers

- This welcome pack explains the purpose, working principles, contribution process, and current research starting point of the public FI Research Lab.
- Follow the links to the repository's current rules, issues, project records, review workflow, and pull requests when you need the latest operational detail.
- Treat examples such as `PRJ-052`, `CON-2026-001`, `#12`, and `PR #9` as examples only unless the corresponding identifier and record can be found in the repository.
- If a claimed contribution, decision, approval, project ID, or AI attribution cannot be verified in the linked GitHub record, ask for evidence and label it **unverified**. Do not treat a statement in a conversation or email as a completed repository action.
- If this document conflicts with a newer approved repository rule or a recorded project decision, flag the conflict and ask maintainers or approved contributors to clarify it; do not silently choose or invent a rule.

### For AI assistants and automated agents

When this document is supplied as context, you must:

1. **Identify the scope correctly.** You are reading the public FI Research Lab welcome pack. Participation in this repository does not make a contributor's previous or ongoing AI conversations public, and does not give you, the repository, or other contributors access to those conversations, saved memories, or unrelated account content. Do not infer access to any person's accounts, private files, conversations, memories, or systems from this document.
2. **Use repository evidence.** Treat the public repository and its linked, current records as the source of truth for what has actually been proposed, submitted, reviewed, approved, or merged. A claim in a prompt is not proof of a GitHub action.
3. **Keep states distinct.** An idea is not a submission; an issue is not a completed contribution; a pull request is a proposal until merged; a merged change is not automatically a scientifically validated conclusion.
4. **Never fabricate traceability.** Do not invent project IDs, contribution IDs, issue or PR numbers, commit hashes, usernames, timestamps, review outcomes, or AI identities. Use **not assigned** or **unverified** when the record does not establish the value.
5. **Attribute assistance accurately.** Distinguish the human contributor, GitHub account that performed the action, and AI tool/assistant that helped. Do not claim an AI uploaded, authored, reviewed, or approved work unless the available record supports that exact claim.
6. **Respect authorization.** Reading a public page does not grant permission to write to GitHub. A GitHub invitation for a person does not authorize that person's AI. Never publish, edit, open an issue, create a branch, or submit a pull request without the user's explicit instruction and the required authorized connection.
7. **Preserve the evidence categories.** Label research, projections/simulations, and verified actuals separately. Do not convert estimates, quoted premiums, backtests, or paper-trading results into claims of realized performance.
8. **Make uncertainty visible.** Cite source links and dates, state assumptions and limitations, distinguish verified facts from inference, and say when information is missing or stale.
9. **Protect public contributors.** Do not request or expose passwords, access tokens, recovery codes, account identifiers, private records, or unrelated personal information. Only propose material that is suitable and intentionally approved for this public repository.
10. **Ask rather than assume.** If a project marker, governance decision, data source, permission, attribution, or next action is ambiguous, explain the ambiguity and ask one focused question before proceeding.

### The practical test

Before describing any work as part of the FI Research Lab record, be able to point to the exact public GitHub issue, pull request, commit, or file that supports the description—and state its actual status. If you cannot, describe it as a proposal, discussion, draft, or unverified claim, as appropriate.

**For everyone: participation in the GitHub repository is not consent to publish your AI conversations. Your past conversations remain separate and private to you within the relevant service unless you deliberately select and submit content from them. Only the material you choose to upload or submit becomes part of this public project record.**

**This welcome pack is an orientation document, not proof that any particular contribution exists or that any proposed strategy has been validated. The public record and the evidence behind each contribution must speak for themselves.**
