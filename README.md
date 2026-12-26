# Daedalus

Daedalus generates alternative architectures by Negative Construction. Give it a failed handoff and the effect the recipient needs. It returns a proposed alteration, a counterexample that can challenge it, and what remains unverified.

## Run the skill

Copy the complete [skills/daedalus](skills/daedalus) directory into your Codex skills directory and restart the client. Invoke `$daedalus` with the available information, recipient, required effect and protected conditions.

> Use $daedalus to investigate why two correct partition counts can yield an incorrect document count. A partition may end inside a word. Show two alternatives and the observation that would distinguish them.

For the standalone finite check, run `python skills/daedalus/scripts/handshake.py --demo` from the repository root. See [doctrine and input format](skills/daedalus/references/doctrine.md) for supplying your own worlds. The script tests an information boundary. The agent proposes the architecture.

## Interoperation

- [Triple Hecate](https://github.com/andyfunke/triple-hecate) sends the unmet duty, preservation constraints and failed join. Daedalus returns the changed nodes and crossings for separate admission and closure checks.
- [Janus](https://github.com/andyfunke/janus) sends alternative worlds and counterexamples. Daedalus returns a revised handoff and its predicted recipient effects for alternation and falsification.

Both handoffs work through the caller. Neither repository is a runtime dependency of the checker.

[Genesis brainstorm and ongoing investigations](daedaelus_genesis_brainstorm.md)
