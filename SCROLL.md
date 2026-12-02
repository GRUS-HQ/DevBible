# Scroll

## Project Documentation

Each folder (or the root) should contain a `.md` file describing each file and block of code it contains. It serves as a guide so other developers can quickly understand the structure and purpose of the project.

## File Headers

Each file should start with a header summarizing what it contains, what it is for, and what it connects to. This makes it easier to understand each file's role without reading all the code.

## Layered Decoupling

When building a system, divide it into as many independent layers as possible. Each layer should not have a direct dependency on the others. That way, any layer can be removed or switched off without breaking the rest — useful for debugging, scaling, or replacing parts independently.


---

## Curiosities (C)

# C

Snippets and curiosities about C.

## Index

- [Curiosities](#curiosities)

## Curiosities

### printf() Return Value

printf() returns an int with the number of characters written to the screen (excluding the \0 terminator). Almost nobody uses that value, but it comes in handy for:

- Detecting write errors (negative return).
- Counting bytes already written without strlen.
- Aligning output without manual calculations.

```c
int n = printf("Hello\n");  // n == 6
```

If the output goes to a file/pipe and fails, printf returns a negative value — it is worth checking in code that runs outside the terminal.

---

## Lessons from Historical Failures (Post-Mortems)

The most expensive failures in computing history were not caused by exotic bugs, but by basic mistakes any beginner can make.

### Mariner 1 (1962) - The Transcription Error
**What happened:** NASA lost a space probe because an overbar was accidentally omitted when transcribing a mathematical equation into code.
**The lesson:** Transcription is encoding. A single character can sink a mission.

### Ariane 5 (1996) - The Integer Overflow
**What happened:** The rocket exploded 37 seconds after launch because a 64-bit number (float) was converted to 16 bits (integer) and overflowed. The code had been reused from Ariane 4, where values never got that large.
**The lesson:** Reused code must be retested in new contexts. Know the limits of your data types.

### Knight Capital (2012) - The Partial Deploy
**What happened:** A technician deployed new code to only 7 of 8 servers. On the 8th server, an old flag activated obsolete code, generating 4 million orders in 45 minutes.
**The lesson:** Dead code is a loaded weapon. The deploy process is part of the code.

### AT&T (1990) - The Forgotten Break
**What happened:** A misplaced break in a C switch caused a domino effect that took down the American telephone network for 9 hours.
**The lesson:** One line of code, deployed everywhere at once, fails everywhere at once.

### YouTube (2014) - The 32-bit Limit
**What happened:** PSY's video (Gangnam Style) was about to hit 2,147,483,647 views (the maximum value of a 32-bit integer). Engineers saw the problem coming and upgraded the system to 64 bits before the collapse.
**The lesson:** Mathematical limits of data types are real. The best bug is the one you prevent.

### Microsoft 365 (2026) - The Underpowered Test Lab
**What happened:** A fix applied to network gateway servers ran for more than three months without incidents. The load tests did not catch the problem because the lab used weaker machines with fewer cores, while the contention bug got worse on the newer, high-core hardware used in production. The trigger came when Teams failed over to the gateway shared with Exchange Online, raising the traffic while almost 14% of the server capacity was already down from another incident. The servers stopped responding, automatic routing moved traffic to the remaining healthy nodes, and in less than two hours more than 80% were unreachable. Recovery was slow because the backlog of traffic took the servers down again as they came back, and the usual rollback or feature flags could not quickly revert code deployed months before.
**The lesson:** Test on hardware that matches production. An older fix is hard to revert, so rollback only helps when it is fast and recent. Automation can hide isolated failures for hours before the real alert fires.

**The Pattern:**
None of these failures required a PhD to cause, nor a PhD to catch. What was missing were **habits**: reading code carefully, knowing data types, testing the unhappy path, deleting dead code, and verifying deploys.
