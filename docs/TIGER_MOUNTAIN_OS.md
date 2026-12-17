# Tiger Mountain OS
## What we built in South Phoenix and why we’re giving it away

**December 16, 2026 · Knowledgee KZA · Supreme Computation LLC**

Around the gardens at Tiger Mountain, one person knows how to transplant a seedling. Somebody else knows where the tools are, who can teach a class, or which space is available Friday. I’ve laid wood chips, filled beds and taught students how to transplant. That’s where my question about technology starts.

**How much of what a community needs does it already have, and what would it take for people to put it to work together?**

We put that question to work ourselves. We already had the principles of Supreme Computation, access to computing power, AI tools and years of work shared by the open-source community. We brought them together to build Tiger Mountain OS, a computer operating system that can start up, check decisions and keep records with the network turned off.

[What happened when we turned the network off](#the-second-boot) · [What the gift means](#the-christmas-gift) · [Use the blueprint](../README.md)

## One tiller, two crews

Imagine two crews looking at the same schedule. Both see that the tiller is free. Both have permission to use it. Both make a plan. The first crew confirms. A second later, the other crew hits save.

Who gets the tiller?

We ran that situation through the earlier TigerOS engine using made-up records. The software let the first assignment through. When the second request arrived, it recognized that the schedule had changed since that crew looked at it. **HOLD.** The first assignment stayed in place. A person could now resolve the conflict while both crews still had time to adjust.

We tried to delete the assignment through a set of rules that only allowed writing. **REJECT.** Then we sent the original approved request again, the way somebody might tap twice when a screen freezes. **PERMIT.** The engine returned the same answer without making a second change. We closed it, reopened it and verified the record of those decisions.

That experiment gives our motto a practical meaning. *Nothing Executes Until It Proves Itself.* At the moment a change would take effect, the facts that justified it have to hold together. In this case, an old request couldn’t silently replace a newer decision. The people running the garden still get to decide how to share the tiller.

## The second boot

The bigger engineering question was whether we could carry that approach into an operating system and keep it working when the network disappeared.

We used Amazon Web Services to build the system. Debian Linux supplied the base. We put the Tiger Mountain identity on the startup screens and desktop, integrated the software that checks requests, and built an image a computer can boot from. We then disconnected the virtual computers from the network.

An earlier build gave us a lesson in our own principle. The job that collected screenshots reported success. One screenshot showed that Linux had crashed. The job had done exactly what we asked of it. **We had asked it to prove the wrong thing.**

For version 0.6, we looked past the startup screen. We checked that a terminal could open under both common startup systems, BIOS and UEFI. On a separate virtual disk built from the same system files, we checked what would happen after shutdown.

On the first boot the computer registered a set of rules, saved the number **42** and recorded two receipts. We shut it down. On the second boot, still offline, it found **42**, the same two receipts and the same history of changes. It didn’t need to start over or call Amazon to find out what had happened.

The computer also allowed a selected command with approval and blocked an attempt to run it without approval. That check happened inside Linux itself. In a separate recovery exercise, we restored the sample data and receipts and confirmed the system rejected a damaged verification key.

A number as ordinary as 42 answered a question that matters to every organization. **When the power comes back and the next person takes over, can they pick up where the last person left off and check what happened?**

## The Christmas gift

I offered Tiger Mountain OS to the Tiger Mountain Family for Christmas. The development fee is **$0**.

I directed the work myself with AI assistance. The concentrated build took roughly a day by my account, drawing on the Supreme Computation work that came before it. My reported extra spending was **under $2**. The earlier **$25,000–$60,000** figure was ChatGPT’s rough estimate of what it might cost to hire out comparable work. It puts a price on a different question from what came out of my pocket that day.

Think about what would go into that job. Someone has to put the operating system together, decide which actions need approval, connect those decisions to the computer, investigate a crash, protect the records, and check that the next person can recover them. One person was able to direct that work across disciplines because so much knowledge and computing power was already within reach.

We used technology to reduce our dependence on a provider. We used knowledge to reduce how much cash we needed up front. We used coordination and automation to bring work that usually passes through many hands into one concentrated effort. And we used Supreme Computation to decide what the machine should allow and what evidence we would accept from the build itself.

**All of that came together in one creation.**

## What we keep when we give it away

After giving someone a copy, we still have the knowledge to improve it, adapt it and build again. Open source lets the next person do that too.

That’s why I talk about giving away the fruit, keeping the tree and teaching people how to grow their own forests. We learned from people who shared Linux and other tools. By sharing the Supreme Computation blueprint, we can give the next community a head start of its own.

That community might begin by asking people what they know, what they can offer and what they need. Trust starts with what happens to the answers. If I tell you I know how to teach a class, have I agreed to teach this Friday? Who can see my answer? Can I change it? Will the system check again before it puts my name on the schedule?

Those are decisions a community should be able to make for itself. The same principle matters when AI enters the picture. People can change the AI they use and keep their own rules about who decides, what gets recorded and when a machine has to stop.

**That’s digital sovereignty in everyday life.** The people affected by a decision can understand the rules, change them, check what happened and keep working on equipment they control.

From growing food to growing intelligence. From building infrastructure to building independence. From distributing wealth to distributing the ability to generate wealth.

**We used Supreme Computation to build an operating system that applies Supreme Computation. The way we built it demonstrated the same principle we put inside it.**

---

<details>
<summary>Engineering record · what ran and where to check it</summary>

TigerOS 0.6 uses Debian 13.8, x86-64 and Xfce. The public [SCQOS gateway](../integration/universal_gateway.py) is an entry point for builders. The TigerOS disk image and internal handoff archives are separate from this repository.

| Record | Result |
|---|---|
| RC1 source · engine tests and garden exercise | 13 tests passed on rerun. The two assignments started at revision 1. The first advanced to 2. The stale write, deletion attempt and retry left it at 2. The receipt chain verified after reopening. |
| 0.5 to 0.6 · build history | A timer crash prompted a live boot workaround using one CPU and `nohz=off`. The underlying cause remains open. The corrected disk test selected the root partition explicitly. |
| 0.6 · `screens/` | BIOS and UEFI menus, desktops and terminals from live media. |
| 0.6 · `checks/control-tests.txt` and `checks/native-control-tests.txt` | The same 23 tests passed in both runs, covering 9 controller cases, 13 engine cases and 1 original gateway case. |
| 0.6 · `engineering/native06`, `checks/boot1.txt`, `checks/boot2.txt` | Two offline QEMU boots of a disposable UEFI disk. A selected process on ext4 was subject to a Linux kernel permission check. Both boots passed the data checks and cleanly unmounted the lock directory. |
| 0.6 · `checks/after.txt` and `checks/recovery06.log` | Filesystem check completed. Separate recovery of the engine directory verified revision 2, two receipts and one sample record. A corrupt key was rejected. |

The disk test used its own bootloader and test service. Physical installation, whole-machine recovery, updates and individual staff permissions still need verification before staff deployment. No participant records were used.

The 0.6 handoff lists this SHA-256 fingerprint for the 4,448,845,824-byte image, so anyone holding the image can compare their copy.

```text
19d301aead7de43c24e1b0b449008039b2a15bf5fe0e81892e446f307c2424f6
```

</details>
