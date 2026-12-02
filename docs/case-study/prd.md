# PRD: Standard of Taste, taste cards and the music friend (Now scope)

*Siqi (Bob) Wang · product owner · status: draft of record, Now scope only · [中文版](prd.zh.md) · plan: [agile-plan.md](agile-plan.md) · evidence: [research.md](research.md)*

## 1. Problem

Daily listeners' apps hold years of their plays but describe them, if at all, in short labels the listener cannot check. A listener whose taste has moved on has no way to see what he reaches for now and why, with the songs behind it, in words he can argue with. Recaps and stats tools report counts accurately, yet accuracy is not the problem: a true fact the listener has no feeling about is ignored. The product succeeds only when it shows a person something about his taste he sensed but could not have said.

## 2. Users

The core user is a daily streaming listener whose taste has changed and whose app's picture of him lags behind. He enjoys looking back, but wants the picture of now to follow what he plays now. A secondary group is people who make music with AI tools and struggle to describe the sound they want; they stay secondary until one of them says so in their own words.

## 3. Goal and how it is measured

The goal is a high-fidelity prototype that a person can try on his own listening within minutes, and that I would choose to use. It is judged by a verdict test I wrote before any idea was scored. The first gate is the reader's reaction in his own words within a minute. Check A asks whether the product shows him something about his taste he sensed but could not have said (or believed the opposite of), with the plays behind it, and whether it matters to him. A sentence returned with nothing added, a fact he has no feeling about, or anything he cannot check counts as a failure. The prompt for AI music has a check of its own, check B: I paste its words into my own generator, the result is closer than my own prompt, and I keep the track. This test is one reader at a time and unblinded, so it decides whether the prototype is good enough; it is no evidence that the insights hold for anyone else.

## 4. Scope

Now covers three epics: taste cards, the music friend (ending in a prompt for AI music), and the internal checks they rest on. The listening passport (keeping the guesses a person accepted, cut into stages of listening) is Next. The friend on the page itself, which would cost a model call per chat, is Later and waits on a business-model decision.

## 5. Requirements

### 5.1 Taste cards (Epic 1)

The page reads a Spotify Extended Streaming History export in the browser and sends it nowhere. It names the export it needs and says so at once if the user drops the basic one. A short story at the top says what the page will do before anything asks for a tap. Each card opens with a listening pattern named in plain words, with the plays behind it and the counts kept below. It then asks one scene question with one of the user's own songs, answered with a tap, a split between two answers (90/10, 70/30 or 50/50), "Not sure", or an optional line of his own words. After a tap, the reading that choice suggests is shown as a question, never as a grade. Each card leads with the most interesting true claim its pattern holds, chosen from candidates computed by code; claims about a single song lead. Every card fits the shape of the user's record, shows its mirror pattern when the record runs the other way, and stays silent when the record is too thin. Every line exists in English and natural Chinese.

### 5.2 The music friend (Epic 2)

Each card carries a "talk about this card" button that copies one block (a brief and the card's facts and answers) into the user's own Claude chat, so the product pays no model cost. The friend's first message hands back what the user did on the card, opens on the card's claim, and makes one guess one layer deeper: the part of the song that might be doing the card's pattern. It talks about music as a musician would (vocal technique, arrangement, production), with facts from sources a musician trusts, every term explained in plain words, and premises stated in order. It ends with a listening test (one or two songs sharing the element and the listening mood, each with the moment to listen for), never with a question or a counter-argument. Every later reply rests on what the user has accepted and tests one next step about what listening rule his record seems to follow, and where it breaks. It asks at most one question, never about his day, and holds its view once under pushback. When he stops, it closes with two lines: the guesses he kept and the guesses he dropped, each with its plays. If he brings up a hard time, one fixed reply reads nothing into his plays.

### 5.3 A prompt from what he kept (part of Epic 2)

The taste digging ends in something he can use. After the two closing lines, one line tells him that, if he makes music with AI tools, he can ask for a prompt. On request the friend turns the guesses he kept into one prompt for his own generator: words about sound (the vocal, the instruments, the arrangement, what happens where), no artist names, and never a genre tag standing for a sound, with each phrase traced to a guess he kept and its plays. The template comes from the generators' own published prompt guidance and is tried in my own generator on three songs before any reader sees it. He copies the prompt himself; the product generates no audio and never claims the track will be better.

### 5.4 Truth and testing (Epic 4)

Every number on a card and in the block is computed by code, worked by hand on fictional records, broken on purpose, and recounted by separate code on a real record. A brief checker refuses any version of the friend's brief that loses a rule, and a log checker refuses each bad move in a test conversation. Every new or changed feature is red-teamed by an outside model before a real reader sees it, and every finding is weighed against the actual text and code.

## 6. Principles that bind every line

A model may phrase a sentence but never decides a fact or a number. No line says who a person is or how he feels; a pattern is named with its plays and readings are offered as questions he can reject. Nothing is scored, ranked or turned into points, streaks or badges. The record stays on the user's device. Genre tags are never used to describe sound. Copyrighted audio is never played or stored, and no music database is bought or scraped.

## 7. Out of scope

The listening passport, continuing a conversation after a new export, the friend on the page, and sharing a page are planned for later releases. A paid tier, user acquisition work, and any social feed are not planned.

## 8. Risks

Will a reader feel judged by an argument about how he listens? The risk is real, because a listening rule sits close to a statement about a person. It holds only while every step names a pattern with its plays and the reader can reject it, and the log checker refuses a sentence about who he is. Will the friend invent music facts? Language models do, so the brief requires sources a musician would trust, a moment from a page rather than memory, and an admitted gap where no source exists; each sample's facts are checked against their pages. Will the prompt be a model's guess dressed up as a design? It would be if a model wrote it freely, so the template comes from the generators' published guidance and is judged by whether I keep a track made from it. Is one reader enough? It is enough to decide whether to build, and nothing more; the plan says so.

## 9. Open questions

Whether the musician's voice of the friend moves a reader as it has begun to move me; whether a briefed chat holds its view under pushback; whether web search works inside the chat the reader uses; whether a prompt built from kept guesses beats the prompt a person would write alone, since no maker of AI music has yet been heard in his own words; and whether the brief, now close to 2,000 words, can be cut without losing a rule.
