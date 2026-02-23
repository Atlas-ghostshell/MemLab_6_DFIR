## Memory Forensics — MemLabs Series (Labs 1–6)

> Digital Forensics & Incident Response (DFIR)
Focus: Windows Memory Analysis, Artifact Correlation, Malware & Insider Activity
Tools: Volatility 3, Volatility 2, strings, carve tools, browser artifact analysis, file system internals
Augmentation: AI-assisted triage & pattern detection (human-in-the-loop)




## Overview

This repository documents my end-to-end investigation of the MemLabs memory forensics series (Labs 1–6).
Each lab simulates a realistic DFIR scenario involving:

Memory-only artifacts

Deleted or hidden data

Malicious scripts and impostor binaries

Encrypted archives and steganography

Browser, email, and filesystem metadata abuse


The goal was not just to extract flags, but to demonstrate:

Sound forensic reasoning

Evidence-driven pivots

Deep understanding of why artifacts exist

Defensive use of AI to improve accuracy and efficiency — not replace analysis



## Investigation Philosophy (Read This First)

This portfolio follows real DFIR principles, not CTF shortcuts:

Gold-only analysis — no chasing irrelevant artifacts

Explainability over automation — every finding is defensible

Behavior before tools — tools serve hypotheses, not the other way around

Human-in-the-loop AI — AI assists pattern recognition and triage, never conclusions



## Role of AI in This Work

AI was used intentionally and conservatively:

### What AI did

Parsed noisy outputs (LevelDB, logs, browser history)

Reconstructed fragmented text chronologically

Flagged weak signals humans could miss under fatigue

Accelerated pattern recognition across large artifacts


### What AI did NOT do

Decide investigative direction

Execute destructive actions

Replace forensic validation

Draw conclusions without corroboration


Every command, pivot, and conclusion was human-approved.

> AI = analytical amplifier, not investigator.




## Case Studies

## Lab 1 — Beginner’s Luck

Focus: User activity, batch execution, registry artifacts, archived secrets

Key Techniques

UserAssist registry analysis

Command-line artifact recovery

Batch script decoding

NTLM hash usage

RAR archive extraction


### Learning Outcome

> Initial execution artifacts are often the loudest signal — if you know where to look.




## Lab 2 — A New World

Focus: Password managers, browser artifacts, encrypted databases

Key Techniques

KeePass memory artifacts

Notepad process analysis

Image-based password recovery

Browser history correlation

Cross-lab dependency awareness


### Learning Outcome

> “Normal user behavior” often hides the most sensitive secrets.




## Lab 3 — The Evil’s Den

Focus: Scripted encryption, XOR operations, steganography

Key Techniques

Malicious script reversal

XOR deobfuscation

Base64 decoding

Steghide extraction

Argument reconstruction


### Learning Outcome

> Simple crypto + poor OPSEC is still crypto — and still reversible.




## Lab 4 — Obsession

Focus: Deleted file recovery via filesystem metadata

Key Techniques

MFT analysis

Resident data extraction

NTFS internals

Deleted file reconstruction


### Learning Outcome

> Deleting a file ≠ deleting the data.




## Lab 5 — Black Tuesday

Focus: Malware masquerading, encoded filenames, RE pivoting

Key Techniques

Memory-wide string scanning

Base64 detection

Impostor executable analysis

Static reverse engineering

Archive chaining


### Learning Outcome

> Sometimes the answer isn’t hidden — it’s ignored.





## Lab 6 — The Reckoning

Focus: Multi-layer misdirection, browser artifacts, encrypted cloud storage

Key Techniques

Cross-browser artifact correlation

Google Docs abuse

Pastebin pivoting

Mega link decryption

PNG header repair

Environment variable extraction


### Learning Outcome

> Advanced investigations fail when analysts stop correlating context.





## Tools Used

Volatility 3 & Volatility 2

strings, grep, carve tools

steghide, binwalk

browser artifact parsing

archive tools (rar, zip)

AI-assisted parsing (human-controlled)



## Skills Demonstrated

Windows memory forensics

Process & command-line analysis

Registry artifact interpretation

NTFS internals & MFT analysis

Browser and email artifact correlation

Malware and script analysis

Steganography detection

Evidence-based reporting

AI-assisted DFIR workflows



## Final Thoughts

This series reinforced a core DFIR truth:

> Tools don’t solve cases. Analysts do.



AI, automation, and scripts are force multipliers —
but reasoning, skepticism, and validation remain irreplaceable.




## What’s Next

Deeper malware-focused memory cases

Kernel & rootkit artifacts

Detection engineering based on memory behaviors

Hybrid DFIR + SOC workflows


