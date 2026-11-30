# AI Voice Agents for Accessibility

**Helping visually impaired people fill forms and complete everyday tasks independently, by voice.**

🏆 *Winner at the UCL AI Agents for Accessibility Hackathon.*

---

## The problem

Filling in an online form is hard when you can't see it. Register-to-vote,
benefits, council and NHS forms rely on reading small labels, finding the right
field, ticking the correct box, and trusting what you submit. Screen readers
narrate a page; they don't guide you through it or confirm your choices. So many
blind and low-vision people wait for a sighted family member or helper, losing
their privacy and independence over basic admin.

## The idea

A calm, patient **voice agent** that does the form *with* you, like a phone call
with a helpful friend. It reads the form, fills in what it already knows about
you, asks you the rest out loud, reads everything back, and only submits when you
say yes. You stay in control the whole way, especially over sensitive answers.

**Forms is our first use case** — the hardest and most underserved. The same
agent can grow to read letters, pay bills, and handle appointments.

## What it does

- **Explains the form simply** — a short, plain-English summary of what's being asked.
- **Talks and listens** — reads prompts aloud, takes your spoken answers and commands.
- **Knows you** — saves common details (name, contact, address, support needs) so it only asks what it doesn't already have.
- **Fills the easy stuff in one go** — with a single "shall I?" approval, never silently.
- **Understands odd wording** — rules plus an AI understanding layer match questions to your details.
- **Handles every input** — text, dropdowns, radio buttons, checkboxes; natural yes/no answers.
- **Keeps you safe** — sensitive details confirmed one at a time, consent boxes never auto-ticked, a full read-back before any submit.
- **Confirms success** — a distinct sound only when the page actually confirms submission.

## How it works

```
A real online form
      │
      ▼
Read the form  —  find every question, label and input type
      │
      ▼
Match to your saved details  ──► known fields filled (with your approval)
      │
      └──► unclear wording  ──►  AI understanding layer (explain / match / simplify)
                                        │
                                        ▼
                         Spoken overview + one-tap approval
                                        │
                                        ▼
                         Ask the remaining questions by voice
                                        │
                                        ▼
                     Read everything back  ►  confirm  ►  submit
```

**The AI understands; it never acts without you.** Code reads and updates the
form; the AI layer only describes and interprets the questions. You approve every
fill and every submission.

## Safety and privacy (built in, not bolted on)

- **You approve everything** — bulk fill needs one yes; submission needs a separate, final yes.
- **Sensitive data handled carefully** — identity numbers and consent choices are confirmed individually, never batch-filled.
- **Your data stays yours** — saved details are kept on your device, not sent to the AI; only the form's own questions are.
- **Honest confirmation** — a submission is only "done" when the page itself confirms it.

## Where it is

A working, end-to-end prototype that a visually impaired person can use to
complete a real form by voice. Built at the UCL AI Agents for Accessibility
hackathon (one of four winning projects) and in active development since, moving
towards a free, self-installable app that works offline on an ordinary phone.

## Roadmap

- A free, self-installable phone app (no developer setup).
- Fully offline, zero-cost voice and understanding.
- Encrypted on-device storage for your details, in clear privacy tiers.
- More use cases: reading letters, paying bills, booking appointments.
- Shaped by real testing with blind and low-vision users.

## How the AI is used

- **Speech:** the agent speaks prompts aloud and listens to your spoken answers.
- **Understanding the form:** a matcher reads each question and maps it to your
  saved details; an AI layer helps with oddly-worded questions by explaining,
  matching and simplifying them.
- **Boundary:** the AI only *understands* the form. It never fills or submits on
  its own — you approve every answer and every submission.

## Recognition

One of four winning projects at the **UCL AI Agents for Accessibility Hackathon**.
Built to explore how AI voice agents can remove the friction of everyday admin
for people with sight loss, while keeping consent and control with the user.

---

*Built to put independence and control back in the hands of visually impaired people.*
