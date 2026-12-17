# Supreme Computation

**Nothing Executes Until It Proves Itself.**  
Created by Knowledgee KZA · Supreme Computation LLC

Supreme Computation gives you a way to tell your software or AI **when it can act, when it needs to pause and when it must stop.** You set the rules. The software checks them just before it does something that matters and records why it made that decision.

Imagine giving an AI permission to write an email. Does that give it permission to send it? What if you approved the draft and someone changed the attachment afterward?

Here’s how you could set the rules.

| What’s happening | What the software should do |
|---|---|
| You approved this exact message, attachment and recipient. | 🟢 **PERMIT** — Send it once. |
| The attachment changed after you approved it. | 🟡 **HOLD** — Wait for you to review the change. |
| The AI only has permission to write drafts. | 🔴 **REJECT** — Block the send. |

**SCQOS** is the software in this project that puts Supreme Computation into practice. Connect it where your app is about to act. Your app checks the decision before it sends, saves or changes anything. A receipt gives you a record you can inspect afterward.

## Why we open-sourced it

You should be able to see how decisions are made on your computer, decide who has authority and keep your records somewhere you control. You should also be able to change providers without giving up the rules you built.

That’s what we mean by **digital sovereignty**.

We’re sharing the blueprint so a person, business or community can take it apart, adapt it and pass on what they learn. You can use, change, share and sell the code covered by the [MIT License](LICENSE). Keep the copyright and permission notice with copies or substantial portions of it.

## 🌱 What we built in South Phoenix

We used cloud computers to build **Tiger Mountain OS**. Then we turned off the network in the test machines. The system checked requests locally, blocked an unapproved command and kept its records through a restart.

[Read the story of Tiger Mountain OS, the Christmas gift and what we learned from the second boot →](docs/TIGER_MOUNTAIN_OS.md)

## Make it yours

1. **Pick one action.** Sending an email, assigning a tool or changing a customer record is enough to start.
2. **Write your rules in plain English.** Decide who can approve it, what they approved and what would make that approval expire.
3. **Test all three outcomes with made-up data.** Try an approved action, change one fact, then try something outside the rules. Check the receipts.
4. **Connect the decision to the action.** Only let the exact approved request through on PERMIT. Make sure another route can’t skip the check. Verify the result before recording success.

<details>
<summary>How the eight checks work together</summary>

For the email above, all eight answers have to agree about the same send.

| Check | Plain English |
|---|---|
| Time | Is the approval still good? |
| Continuity | What changed since you reviewed it? |
| Alignment | Does sending it match what you asked for? |
| Genesis | Where did the request and approval come from? |
| Boundary | Is the AI allowed to send from this account? |
| Reference | Is this the exact recipient, message and attachment you meant? |
| Causality | Will this action send it once, and how will we verify the result? |
| Consciousness and accountability | Who made the decision and who answers for it? |

</details>

## Explore the code

- [Try ProofGate with sample requests](docs/PROOFGATE_PLUG_AND_PLAY.md) — The public test shows a decision without carrying out the action. Use example data only.
- [Open the gateway code](integration/universal_gateway.py) — See how a request becomes a decision and a receipt.
- [Read the technical guide and test history](TECHNICAL_GUIDE.md) — Explore the integrations, evidence and research.
- [Understand licensing and optional support](LICENSING.md)
