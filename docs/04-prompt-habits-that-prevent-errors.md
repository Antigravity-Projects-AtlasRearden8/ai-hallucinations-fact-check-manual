# 04. Prompt Habits That Cut Hallucinations

You cannot eliminate AI hallucinations 100%, because pattern-prediction is how language models work. However, you **can** cut hallucinations dramatically by changing *how* you ask.

Most people accidentally *encourage* AI to lie by asking open-ended questions like *"Give me 5 studies on X"* without giving the AI permission to say *"I don't know."*

Here are five copy-paste prompt habits that force the AI to slow down, show its uncertainty, and stop inventing sources.

---

## Habit 1: Give the AI Permission to Say "I Don't Know"

AI models are trained to be helpful, which makes them guess when they aren't sure. Explicitly tell the model that guessing is a failure.

**Copy-paste prompt:**
> Answer the question below using only facts you are highly confident about. If you are not sure about a date, statistic, or source, say "I am not sure" instead of guessing. Do not invent citations or URLs.

---

## Habit 2: Never Ask for Citations From Memory

If you need real sources, **do not** ask a standard chatbot to list papers from memory. Instead, either:
1. Find 2–3 real articles yourself on Google Scholar, paste their text into the chat, and ask the AI to summarize **only** what you pasted.
2. Or use an AI tool with live web search turned on, and **click every link** it gives you.

**Copy-paste prompt (when pasting your own sources):**
> Summarize the key findings from the text I pasted below. Use ONLY the information in this text. Do not add outside statistics, dates, or citations. If something is not mentioned in the text, say "Not stated in the provided text."

---

## Habit 3: Ask for "Verifiable Claims" Separately

When you ask AI to write a draft or explanation, ask it to list every specific fact, date, and number at the bottom so you can check them in 60 seconds.

**Copy-paste prompt:**
> Write a clear, plain-English explanation of [TOPIC]. At the end, add a section called "Claims to Verify" that lists every specific date, statistic, name, or source you mentioned so I can double-check them.

---

## Habit 4: Use the "Show Your Uncertainty" Prompt

If an AI gives you an answer that feels a little too neat, run a follow-up prompt that asks it to audit its own confidence.

**Copy-paste prompt:**
> Review your previous answer. Which parts are well-established facts, and which parts are estimates, generalizations, or details you might be misremembering? Be brutally honest.

*(Note: Even when an AI audits itself, it can still be wrong—so always verify Red claims in a real browser!)*

---

## Habit 5: Avoid Leading Questions

If you ask *"Why did X happen in 1995?"*, the AI may accept your premise even if X actually happened in 1998—or never happened at all.

**Instead of:**
> "Why did the FDA ban [Product] in 2019?"

**Ask:**
> "Did the FDA ban [Product]? If so, when and why? If not, clarify what actually happened."

---

## Quick Recap of the Whole Manual

1. **Understand the tool:** AI predicts words; it does not look up truth.
2. **Watch the 5 red flags:** Citations/DOIs, specific numbers, obscure facts, quotes, and leading questions.
3. **Use the 3-Minute Checklist:** Triage into Green/Yellow/Red, search 3–5 keywords or exact titles in quotes, and apply the Two-Source Rule to Red claims.
4. **Build better prompt habits:** Give AI permission to say "I don't know," paste your own sources, and ask for a "Claims to Verify" list.

---

**Previous:** [03. The 3-Minute Fact-Check Checklist](03-three-minute-fact-check-checklist.md) | [Back to README](../README.md)
