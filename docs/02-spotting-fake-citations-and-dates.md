# 02. Spotting Fake Citations, Dates, and Stats

The hardest part about AI hallucinations is that they are **plausible**. They don't look like obvious gibberish. They look like something you would expect to see in a textbook, a news article, or a bibliography.

Let's walk through three real-world examples of how AI fabricates information—and how you can catch each one in under 60 seconds.

---

## 1. The Fabricated Academic Citation

**What the AI gives you:**
> Smith, J., & Patel, R. (2023). *Cognitive load and medication errors among night-shift nurses*. Journal of Clinical Nursing Practice, 18(4), 210–224. https://doi.org/10.1016/j.jcnp.2023.04.012

**Why it looks real:**
- "Smith" and "Patel" are common author names.
- Night-shift nurses and medication errors are real, heavily researched topics.
- The formatting is textbook APA 7th edition.
- The DOI prefix `10.1016/` is a real Elsevier publisher prefix!

**How to catch it in 30 seconds:**
1. **Copy only the exact title** in quotation marks into Google Scholar (`scholar.google.com`) or PubMed (`pubmed.ncbi.nlm.nih.gov`):
   `"Cognitive load and medication errors among night-shift nurses"`
2. If you get **zero exact matches**, the paper is almost certainly fake.
3. **Never** trust a DOI just because it starts with `10.1016/` or `10.1038/`. Paste `https://doi.org/10.1016/j.jcnp.2023.04.012` into your browser. A fake DOI will land on a `DOI Not Found` error page.
4. **Check the journal name.** Does *Journal of Clinical Nursing Practice* actually exist, or did the AI blend *Journal of Clinical Nursing* with *Nursing Practice*?

**The Golden Rule for Citations:**
If you didn't open the actual PDF or webpage and read the abstract yourself, **you cannot cite it**.

---

## 2. The Fake Date or Historical Timeline

**What the AI gives you:**
> "The Federal Reserve was established on December 23, 1913, after President Woodrow Wilson signed the Federal Reserve Act. Earlier that year, on March 4, 1913, Congress passed the Glass-Owen Bill..."

Wait—let's look closely at that. December 23, 1913 *is* the real date the Federal Reserve Act was signed. March 4, 1913 *is* the date Woodrow Wilson was inaugurated. But Congress did **not** pass the Glass-Owen Bill on March 4, 1913 (the bill was introduced later in 1913 and passed in December).

This is called **fact-blending**: the AI mixes two real dates with one wrong event, making the whole paragraph feel trustworthy.

**How to catch it in 30 seconds:**
1. **Watch for "date clusters."** When AI lists three or four specific dates in a single paragraph, one of them is often shifted or attached to the wrong event.
2. **Search the event + year, not the whole sentence.** Search `Glass-Owen Bill passed date` instead of pasting the whole paragraph.
3. **Use primary or reference sources** (Wikipedia's references, Britannica, `.gov` archives) rather than asking the AI to double-check its own date.

---

## 3. The Plausible-Sounding Statistic

**What the AI gives you:**
> "According to a 2024 Pew Research Center study, 68% of college students use AI tools at least once a week for homework."

**Why it's dangerous:**
Students and bloggers love dropping stats like this into essays and presentations because they sound authoritative. But AI frequently:
- Invents a percentage (`68%`) that sounds reasonable.
- Attributes it to a real, respected organization (`Pew Research Center`, `Gallup`, `WHO`, `CDC`).
- Attaches a recent year (`2024`).

**How to catch it in 30 seconds:**
1. Search `site:pewresearch.org "68%" college students AI` (or `Pew Research 2024 college students AI`).
2. If Pew Research never published that number, **delete the statistic** or find the real study and use the real number.
3. **Never** use a statistic from AI unless you can click through to the original report or table where that number appears.

---

## 4. The Invented Quote

**What the AI gives you:**
> As Maya Angelou famously wrote, "Courage is not the absence of fear, but the quiet decision to keep walking when your knees are shaking."

**How to catch it:**
Search the exact phrase in quotation marks: `"the quiet decision to keep walking when your knees are shaking"`. If the only results are recent blog posts or nothing at all, the AI made it up. (In fact, "Courage is not the absence of fear..." is most famously associated with Nelson Mandela or Ambrose Redmoon, and AI loves remixing famous quotes into new ones.)

---

## Summary: Don't Read Like a Proofreader—Read Like a Skeptic

A proofreader checks if a sentence *sounds* smooth. A fact-checker checks if the **nouns, numbers, and links** are real.

In the next chapter, we will put this into a fast **3-Minute Fact-Check Checklist** so you don't waste time checking things that don't need checking.

---

**Previous:** [01. Why AI Makes Things Up](01-why-ai-hallucinates.md) | **Next:** [03. The 3-Minute Fact-Check Checklist](03-three-minute-fact-check-checklist.md) | [Back to README](../README.md)
