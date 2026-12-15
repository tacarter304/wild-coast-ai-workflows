# Wild Coast Trails: AI workflow demos

Two small AI workflow projects built with Claude for **Wild Coast Trails**, a **made-up** tour company in East London, Eastern Cape. All customers, emails and prices are **mock data**. Nothing here is a real business or a real person.

**Live demo:** https://graceful-biscochitos-ea2cf5.netlify.app

## Project 1: Inquiry assistant
A Claude Project that reads customer messages (booking questions, complaints, cancellations, an isiXhosa message, spam), sorts them and drafts replies from a fact sheet. Anything sensitive goes to the owner instead of being answered by the AI.

File: `inquiry-assistant.html` (an interactive demo with 8 mock inquiries; the drafts were written by Claude, and the page does not call Claude live).

## Project 2: Quote request to follow-up
Google Form → Google Sheet → Claude Project → owner approval.

1. A customer fills in a quote request form.
2. The row lands in a Google Sheet.
3. A Claude Project works out the price from the pricing rules, checks the booking rules, and drafts the email.
4. Missing information or rule breaks are flagged **Needs owner**. Nothing is sent without human approval.
5. A follow-up date is set for 3 days after sending.

Files:
- `index.html`: overview, test results, a rule-based **quote checker** (plain JavaScript, no AI) that recalculates prices so a person can verify Claude's maths, and the setup.
- `claude-project-instructions.txt`: the final 8 rules given to Claude.
- `fact-sheet.txt`: the pricing and booking rules the project works from.

## What testing found
I ran real-style requests through the Claude Project and fixed each problem in the instructions:
- The wrong project was used for a test, so the output format and rules didn't match.
- Two fact-sheet lines conflicted (group pricing vs 10% off for 6+ guests). I merged them into one rule.
- An email offered a full refund when the tour was only 5 days away. I added a rule to quote only the refund tier that applies.
- Claude asked for clarification when the adults and children columns were already clear. I added a rule to trust structured fields.
- Claude changed its answer partway through a reply. I added a rule to give one final output.
- The Sheet showed dates in US format. I changed the date format.

## Design principles
Human approval before anything is sent. Never guess, flag it for the owner. One clear output. Trust structured fields. Show the price working.

## Notes
- I'm new to AI workflow work. These are learning projects, and they use mock data only.
- Built with Claude (Claude Projects, Google Forms and Sheets) and hosted on Netlify.
- Author: Athule Kulela, KuGompo (East London), South Africa.
