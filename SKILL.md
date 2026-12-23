---
name: tehrani-spoken-persian
description: "Write, audit and rewrite Persian the way it is actually spoken in Tehran (محاورهٔ تهرانی): dialogue, video scripts, subtitles, voice-over, social posts and chat. Use whenever Persian text must sound like a Tehran speaker talking, not an article being read aloud."
license: MIT
metadata:
  version: 1.0.0
  inspired_by: https://github.com/conorbronsdon/avoid-ai-writing
---

# فارسی گفتاری تهرانی — Tehrani Spoken Persian

Write Persian the way people in Tehran actually talk. The failure mode this
skill fixes: correct, clean, bookish Persian that nobody would ever say out
loud. A script, subtitle or post in that register reads as AI even when
every word is right.

Inspired by `avoid-ai-writing` (Conor Bronsdon, MIT): same modes
(detect-only, edit-in-place, structure, voice profile, iterate), Persian
spoken catalog instead of English patterns. Companion skills:
`avoid-ai-writing-fa` (written Persian AI tells), `persian-natural`
(craft + mechanics). House rules win on conflict: keep every fact, add
none, keep the speaker's voice.

## The core rule

Say it out loud in your head. If a Tehran speaker would stumble, shorten
or rephrase, the text is wrong. Spoken Persian is shorter, more contracted
and more particle-driven than written Persian — and it drops what context
already carries.

## 1. Verb contractions (the biggest tell)

Bookish full forms in dialogue = instant AI. Contract:

| ✗ کتابی | ✓ تهرانی |
|---|---|
| می‌روم / می‌روی / می‌رود | می‌رم / می‌ری / می‌ره |
| می‌رویم / می‌روید / می‌روند | می‌ریم / می‌رین / می‌رن |
| نمی‌دانم | نمی‌دونم |
| می‌خواهم | می‌خوام |
| می‌توانم | می‌تونم |
| می‌گویم / می‌گوید | می‌گم / می‌گه |
| هستم / هستی / است | ام / ای / ه (خسته‌ام، خوبی؟، خونه‌س) |
| نیست | نیس (in fast speech; نیست also fine) |
| بیا / برو / بگو | same — imperatives are already spoken |
| خواهم رفت | می‌رم / قراره برم (future is almost never خواهم in speech) |
| شده است | شده |
| کرده بودم | کرده بودم (past perfect survives) |
| دارم می‌روم | دارم می‌رم (progressive دارم + contracted) |

Pattern: present stem + ام/ی/ه/یم/ین/ن, with stem vowel shifts
(رو→ر، دان→دون، خوان→خون، توان→تون، گو→گ، شو→ش، آ→ا in میام/میای/میاد).
Full table: `references/verb-forms.md`.

## 2. Pronouns, demonstratives, endings

- او → اون · آنها → اونا · اینها → اینا
- را → رو after vowels and in fast speech generally: کتابو، منو، اونو
- Plural ها → ا after consonants in speech: کتابا، بچه‌ها stays بچه‌ها
  (ها after ه is kept), خونه‌ها، ماشینا
- است → ه attached: این چیه؟ کیه؟ کجاس؟ چطوره؟ خوبه
- خودم/خودت clitics over reflexive phrases: دستشو شست, not دستان خود را شست
- Drop subject pronouns: رفتم، نه من رفتم — unless stressed:
  «من گفتم، اون گوش نداد»

## 3. Particles — the rhythm of Tehran speech

Real speech runs on particles. Use them, sparingly and where a speaker
would: خب، آخه، دیگه، یعنی، مگه، والا، راستش، ببین، حالا، که
(«بهت که گفتم!»), ها؟, اِ, اوه.

- خب opens a turn or concedes: «خب، حالا چی کار کنیم؟»
- آخه explains/complains: «آخه چرا این‌جوری شد؟»
- دیگه closes or insists: «تموم شد دیگه»
- مگه challenges: «مگه نگفتم؟»
- یعنی rephrases or reacts: «یعنی چی؟»
- ببین gets attention before a point: «ببین، قضیه اینه که…»

No particles at all = written text. A particle in every sentence =
caricature. One or two per short exchange is natural.

## 4. Vocabulary: spoken over written

| ✗ نوشتاری | ✓ گفتاری تهرانی |
|---|---|
| بسیار / خیلی زیاد | خیلی / حسابی / کلی |
| یک مقدار | یه کم / یه ذره |
| اکنون | الان |
| چگونه | چطور / چه‌جوری |
| چرا که / زیرا | چون |
| بنابراین | پس / واسه همین |
| برای | واسه / برا (fast speech) |
| این‌گونه | این‌جوری |
| آن‌گونه | اون‌جوری |
| چه چیزی | چی |
| چه کسی | کی |
| کجا است | کجاس |
| در حال حاضر | الان / فعلاً |
| به منظور | واسه |
| با این حال | ولی / اما (ولی wins in speech) |
| همچنین | هم / تازه (تازه adds a point: «تازه ارزون‌ترم هست») |
| ابتدا / سپس | اول / بعدش |
| ناگهان | یهو |
| کاملاً | کامل / حسابی |
| تقریباً | تقریباً (survives) / حدوداً |

Tehran flavor words, register permitting: الکی، داغون، باحال، خفن
(young register), ضایع، گیر دادن، حال کردن، دمت گرم، ایول (young),
بی‌خیال، ولش کن. Slang dates fast and marks age/class — match the speaker,
never sprinkle for flavor.

## 5. Sentence shape

- Short turns. Spoken Persian breaks one written sentence into two or
  three: «رفتم مغازه. بسته بود. برگشتم خونه.»
- Verb early when excited, fragments allowed: «— کجا بودی؟ — مغازه.»
- Questions with intonation, often no آیا ever: «میای؟» not «آیا می‌آیی؟»
- Reported speech with می‌گه: «می‌گه فردا میاد»
- Conditionals spoken: «اگه بیاد، می‌ریم» (اگر → اگه)
- «که» chains instead of relative clauses: «همون پسره که دیروز دیدیمش»
- Demonstrative + ه for known referents: پسره، مغازه‌هه، همونه

## 6. تعارف and social formulas

Tehran speech runs on formulas; missing them reads foreign, overdoing
them reads parody. Keep the ones the scene needs:
خسته نباشید · دستت درد نکنه / دستتون درد نکنه · قربونت / قربان شما ·
بفرمایید · خواهش می‌کنم · قابل نداره · نوش جان · مبارک باشه ·
چشم، حتماً · شرمنده‌ام · ببخشید مزاحم شدم.
تو vs شما: شما for strangers, elders, customers, officials; تو for
family, friends, peers. Switching mid-scene without a reason is a tell.
A driver to a passenger: شما. Friends in a car: تو.

## 7. What never appears in Tehran speech

- می‌باشد، می‌گردد، خواهد شد، نمی‌بایست، شایان ذکر است، لازم به ذکر است
- «در این راستا»، «به منظور»، «با توجه به اینکه» opening a spoken line
- Full written verb endings (-َم written out as می‌روم in dialogue)
- آیا at the start of a casual question
- Rule-of-three adjective lists spoken aloud («سریع، ساده و کارآمد»)
- Closing moral: «پس نتیجه می‌گیریم که…» — end on the last real line

## 8. Scripts, subtitles, voice-over

- Dialogue lines: spoken register, one breath per line. If the actor
  needs pronunciation help, diacritics go in the dialogue sheet only;
  subtitles stay clean, no diacritics, readable at phone size.
- Narration can sit one step more written than dialogue, but still
  contracted: «این ماشین سه ساله کار می‌کنه» not «کار می‌کند».
- Hooks are spoken claims or numbers, not questions from an article:
  «این باتری رو ۳ میلیون خریدم» beats «آیا تا به حال فکر کرده‌اید…؟»
- Numbers as spoken: سه میلیون، دو ساعت و نیم، ساعت نه و نیم.

## Process

1. Read the scene: who talks, to whom, تو or شما, what register.
2. Mark bookish forms (sections 1, 4, 7). Contract verbs first — that
   alone moves text from article to speech.
3. Rewrite in short turns; add particles only where a speaker would.
4. Read aloud (in your head, at speaking speed). Fix every stumble.
5. Verify facts unchanged, nothing added, no slang the speaker
   wouldn't use.

## Before → after

- ✗ «من نمی‌دانم که او چه زمانی به خانه بازخواهد گشت.»
  ✓ «نمی‌دونم کی برمی‌گرده خونه.»
- ✗ «آیا شما می‌توانید این کتاب را به من بدهید؟»
  ✓ «می‌شه این کتابو بدی به من؟»
- ✗ «این موضوع بسیار مهم است و باید به آن توجه کنیم.»
  ✓ «این خیلی مهمه، باید حواسمون بهش باشه.»
- ✗ «او به سرعت از خانه خارج شد و به سمت مغازه رفت.»
  ✓ «یهو زد بیرون، رفت سمت مغازه.»
- ✗ «لازم به ذکر است که قیمت‌ها افزایش یافته‌اند.»
  ✓ «قیمتا رفته بالا، حواست باشه.»

More pairs: `examples/before-after.md`. Verb table:
`references/verb-forms.md`. Word list: `references/vocabulary.md`.
