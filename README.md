# Tender Knock-out Check (free Claude skill)

A free Claude skill that checks a medical device or hospital supply tender against 21 common
knock-out criteria that get offers rejected, and pulls out the key deadlines. English and Arabic.

## What it gives you
- **Key facts:** buyer and tender number, submission and clarification deadlines, bid bond,
  offer validity and envelope structure, each with its clause, or "Not stated". Never a guess.
- **Knock-out check:** 21 criteria (administrative, regulatory, technical, commercial) marked
  Met / Not met / Unknown, with clause references.
- **3 urgent actions,** dated before the clarification deadline.

## Install
- **Claude.ai:** download the ready zip free from Gumroad: https://gharbia51.gumroad.com/l/jaabf
  (or zip the `skills/tender-knockout-check` folder yourself), then Settings > Capabilities >
  Skills > upload.
- **Claude Code:** copy `skills/tender-knockout-check` into `~/.claude/skills/`.
- **Skills CLI:** `npx skills add haithamgharbia-eng/tender-knockout-check`

## Want the full tender workflow?
MedTender Kit adds a bid / no-bid score, a line-by-line compliance matrix, clarification
letters (EN/AR), a technical offer writer and a submission checklist:
https://gharbia51.gumroad.com/l/etmimh

## Limits
These checks help your team and don't guarantee a compliant offer. Always review the output
against the original tender. Only upload documents you are allowed to share.
