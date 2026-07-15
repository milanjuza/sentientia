# Sententia

**Track your beliefs like a scientist tracks hypotheses.**

A local-first belief ledger that helps you express uncertainty explicitly, reduce cognitive bias, and observe how your beliefs evolve over time.

<img width="1375" height="870" alt="Sentientia-01" src="https://github.com/user-attachments/assets/47855437-1e20-4cf5-86f2-a0a3d7c1b362" />

## Why?

Most people can tell you **what** they believe.

Very few can tell you:

- how confident they are,
- why they believe it,
- what evidence would change their mind,
- or how that belief has evolved over the past five years.

Opinions quietly become identities.

Old assumptions are forgotten.

Confidence drifts without anyone noticing.

Sententia was built to solve this problem.

Rather than treating beliefs as fixed convictions, it treats them as **living hypotheses** that should be examined, updated and occasionally abandoned as new evidence arrives.

The result is a personal history of your thinking.

# The core idea

Every belief has five essential components:

- a precise statement
- a numerical probability (credence)
- supporting justification
- explicit falsification criteria
- a complete revision history

Instead of writing:

> Artificial General Intelligence will arrive soon.

you write:

| Field | Example |
|--------|---------|
| Statement | AGI capable of outperforming humans across most economically valuable tasks will exist before 2040. |
| Credence | 0.42 |
| Why? | Scaling trends, investment levels, algorithmic progress. |
| What would change my mind? | A sustained capability plateau over the next decade. |
| Next review | 2027 Q1 |

Six months later, you review the belief.

Not from memory or by editing the previous entry.

Instead, you estimate it again.

Only afterwards do you compare the two.

<img width="1748" height="898" alt="Sentientia-02" src="https://github.com/user-attachments/assets/85320764-6db5-4c97-8bac-75eb3d5a51e2" />

# Blind Review

**Blind Review is Sententia's defining feature.**

When reviewing a belief, the software deliberately hides your previous probability.

You first commit to a new estimate.

Only then does Sententia reveal:

- your previous credence
- the numerical change
- the direction of movement

This simple sequencing reduces the influence of **anchoring**, one of the most robust and widely replicated cognitive biases in judgement research.

Rather than adjusting around an old number, you generate a genuinely independent estimate.

Over time, this produces a much clearer picture of how your beliefs actually evolve.

# Features

## Belief management

- Track many beliefs
- Rich text justification
- Explicit falsification criteria
- Open research questions
- External references
- Status tracking
- Statement history
- Domain categorisation
- Priority levels
- Fragility assessment
- Bidirectional belief links
- Full-text search
- Advanced filtering
- Keyboard shortcuts

## Credence tracking

Every belief records:

- current probability
- asymmetric uncertainty bounds
- review notes
- complete historical record
- visual trend charts
- change indicators

Nothing is overwritten.

Every revision becomes part of your intellectual history.

## Adaptive review scheduling

Beliefs that change frequently are reviewed more often.

Stable beliefs gradually move to longer review intervals.

Your attention naturally follows uncertainty rather than routine.

## Belief propagation

Beliefs rarely exist in isolation.

If one important belief changes substantially, related beliefs may also deserve reconsideration.

When a large update occurs, Sententia suggests reviewing linked beliefs.

The decision remains yours.

## Anchoring detection

At the end of every review session, Sententia analyses how your beliefs changed.

If the pattern suggests systematic anchoring—for example, widespread tiny adjustments despite substantial evidence — it warns that the review may have been influenced by previous estimates.

## Dashboard

The dashboard provides an overview of your reasoning system.

Including:

- overdue reviews
- average credence
- domain summaries
- review queue
- drift visualisation
- fragility distribution

<img width="1297" height="483" alt="Sentientia-03" src="https://github.com/user-attachments/assets/e3a710a5-d52a-445f-a143-e69684e06211" />

## Timeline

View every belief across time.

Sort by:

- latest credence
- largest change
- priority
- domain

Identify which parts of your worldview have remained stable and which have evolved.

## Network graph

Beliefs form an interconnected network.

The interactive graph visualises dependencies between them, helping reveal assumptions that support large parts of your worldview.

## Local-first

Sententia requires:

- no account
- no subscription
- no cloud service
- no server
- no telemetry

Your data remains entirely under your control.

## Export & Backup

Export to JSON, CSV, and generate reports. Download all data. Import again as needed.

# Privacy

Everything is stored locally and nothing is transmitted to any server.

There are no analytics, usage metrics or tracking.

Data can be stored in two ways:

- browser local storage
- directly inside the HTML application itself using the File System Access API (Chrome and Edge)

The application is simultaneously:

- the software,
- your data,
- and your backup.

# Installation

There is no installation.

1. Download Sentientia directly from [the release page](https://github.com/milanjuza/sentientia/releases/)
2. Open it in Chrome or Edge.
3. Link the file using the built-in save button.
4. Start recording beliefs.

# Example workflow

Create a belief.

↓

Assign a probability.

↓

Record your reasoning.

↓

Define what would falsify it.

↓

Review it next quarter without seeing the previous estimate.

↓

Observe how your confidence changes.

↓

Repeat.

# Who is it for?

Sententia is designed for anyone who routinely reasons under uncertainty, including:

- leaders
- researchers
- scientists
- philosophers
- forecasters
- investors
- founders
- students
- journalists
- policy analysts
- intellectually curious individuals

You do not need to identify as a Bayesian or a rationalist to benefit from structured reflection.

# Why I built it

I originally built Sententia for myself.

I wanted a way to treat beliefs with the same discipline that version control systems bring to software development:

- explicit changes
- historical record
- reversible decisions
- transparent evolution

After using it, I realised others might also find it useful.

If you do, you're welcome to use it, adapt it and improve it.

# Licence

Free for personal use.


# Author

[Milan Juza](https://milanjuza.com)

<img width="1281" height="903" alt="Sentientia-04" src="https://github.com/user-attachments/assets/fdd3e698-af54-4eb3-8800-f592351c337f" />
<img width="1286" height="904" alt="Sentientia-05" src="https://github.com/user-attachments/assets/c98ca8a3-89ef-4ab0-af2b-7958af6d10cf" />
<img width="1062" height="804" alt="Sentientia-06" src="https://github.com/user-attachments/assets/c55c77ef-55b9-4a04-bf97-be99c915191e" />



