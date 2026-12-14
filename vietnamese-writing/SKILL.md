---
name: vietnamese-writing
description: Write or rewrite Vietnamese text that reads as if a native speaker wrote it, not translated from English. Use for any Vietnamese output longer than a sentence (articles, UI copy, emails, social posts, product descriptions, chat replies, subtitles) and when translating English into Vietnamese or reviewing Vietnamese drafts for "văn dịch" or AI-sounding phrasing.
---

# Vietnamese writing

The most common failure when AI writes Vietnamese is not grammar. It is **translationese** (văn dịch): sentences that are correct word by word but that no Vietnamese person would write, because the structure, the pronouns or the politeness were carried over from English.

Follow the four steps below in order. Steps 1 and 2 are decisions; make them before writing a word.

## 1. Pick the register

Decide who is talking to whom, and where. Each register has its own vocabulary, sentence length and particles.

| Register | Typical use | Feel |
|---|---|---|
| Văn viết chuẩn | articles, explainers, docs, tool pages | complete sentences, common words, calm, no slang |
| Công việc | emails, proposals, reports, B2B | polite, direct, concise, no flattery |
| Thân mật | chat, social posts, community replies | short, particles (nhé, nha, nhỉ, à), everyday words |
| Đời thường nói | dialogue, subtitles, character lines | spoken rhythm, ellipsis, particles, can drop the subject |
| Quảng cáo nhẹ | landing pages, product copy | concrete benefit, short lines, no hype words |

If the request does not say, default to **văn viết chuẩn** for documents and **thân mật** for chat. Read `references/registers.md` for word choices per register.

## 2. Pick the pronouns and keep them

English "I/you" has no neutral Vietnamese equivalent. Choose once, then stay consistent for the whole text.

- Writing to an unknown reader: **bạn** for the reader. Avoid "tôi" as the narrator in friendly content (it sounds cold); either use "mình" or write without a first person.
- Business email to a client: **anh/chị** (or **Quý khách** in formal notices), self as **em** (younger, service) or **tôi** (peer, formal).
- Talking up to an elder or customer in speech: **ạ, dạ** and kinship terms (anh, chị, cô, chú).
- Never write "anh/chị", "em/anh" with a slash in final text. Pick one. If the gender or age is unknown, rewrite to avoid the pronoun or use "bạn".
- "Chúng ta" includes the reader, "chúng tôi" excludes them. Do not mix them up in company copy.

## 3. Write like a Vietnamese speaker, not a translator

Core rules. `references/translationese.md` has 40+ before/after pairs; read it when translating or reviewing.

1. **Say what people say, not what the English says.** "Could you throw in a discount?" is "Bớt cho mình chút nha!", not "Bạn có thể giảm giá cho mình chút không?". Translate the intent and the attitude, then check the meaning still holds.
2. **Drop the English scaffolding.** Cut "một cách" + adjective (write "nhanh", not "một cách nhanh chóng"), "việc" at the start of a clause, "điều đó/điều này" as a pronoun for ideas, "thực hiện" for any verb, "tiến hành", "mang lại" for "provide".
3. **Use the passive rarely.** English passive becomes active or topic-comment in Vietnamese. "Được" is for good things that happen to someone, "bị" for bad ones; never "được" for neutral English passives ("Tài liệu được viết bởi..." becomes "Tài liệu do ... viết").
4. **Topic first, then comment.** "Cái này thì mình chưa thử" is more natural than "Mình chưa thử cái này" when the thing is already in context.
5. **Particles carry attitude.** Spoken and chat registers need nhé, nha, nhỉ, à, ạ, đấy, mà, chứ. Without them the line sounds like a form. Do not add them to văn viết chuẩn.
6. **Short sentences.** Vietnamese prose tolerates fewer nested clauses than English. Split at "which", "while", "so that". Avoid chains joined by semicolons.
7. **Concrete verbs over abstract nouns.** "Giúp bạn tiết kiệm" rather than "mang lại sự tiết kiệm cho bạn".
8. **Keep common English loanwords people actually use** in casual/tech registers (app, deadline, pass, vibe, check), but do not force them into văn viết chuẩn.
9. **No hype.** Avoid "tuyệt vời", "hoàn hảo", "đỉnh cao", "vô cùng", "hàng đầu", "toàn diện", "tối ưu" unless they are literally true and needed.
10. **Idioms: use a Vietnamese one or none.** Do not translate English idioms word by word ("out of the woods" is not "ra khỏi rừng"). Use a Vietnamese idiom with the same feeling, or say it plainly.

## 4. Apply conventions, then self-check

Formatting follows Vietnamese norms. Full list in `references/conventions.md`; the ones AI gets wrong most:

- Numbers: thousands with a dot, decimals with a comma: **1.250.000 đồng**, **3,5%**.
- Dates: **14/12/2026** or "ngày 14 tháng 12 năm 2026". Never 12/14/2026.
- Headings and titles: **sentence case** (capitalise only the first word and proper nouns). "Cách chọn quỹ mở cho người mới", not "Cách Chọn Quỹ Mở Cho Người Mới".
- Quotation marks “ ” or " "; no space before ? ! : ;.
- Avoid the em dash (—). It is an English habit; use a comma, a colon or parentheses.

Before returning the text, run this check and fix anything that fails:

- [ ] Would a Vietnamese person say or write this sentence? Read it aloud in your head.
- [ ] Pronouns chosen once and consistent; no slashes like "anh/chị".
- [ ] No "một cách", "điều đó", "thực hiện", "tiến hành", "mang lại" used as English fillers.
- [ ] No "được/bởi" passive copied from English.
- [ ] Register consistent: no slang in văn viết chuẩn, no stiff words in chat.
- [ ] Numbers, dates and capitalisation follow Vietnamese conventions.
- [ ] No em dash, no hype adjectives, no English idiom translated literally.

When **reviewing** someone else's Vietnamese, return the fixed text first, then a short list of what changed and why, grouped by the rules above.
