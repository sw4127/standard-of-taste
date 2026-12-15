# PRD: Standard of Taste

*Siqi (Bob) Wang · product owner · status: working draft, updated 2026-12-14 to the prototype as it stands; to be recalibrated when the plan is next revised · [中文版](prd.zh.md) · plan: [agile-plan.md](agile-plan.md) · evidence: [research.md](research.md)*

Standard of Taste reads a person's own listening record and shows them what they did not know about the songs they keep replaying: the sourced story behind each one.

In this document "in testing" means built and awaiting my own verdict; it never means that a feature has passed.

## 1. Problem

People already look for the story behind a song by hand. In the minute a song has him, a listener reads the comments, looks for a song to play next, and asks himself why this song. The large services have begun to answer with story cards, but those start from the song and are the same for everyone: nothing in them starts from the listener's own record, and nothing he answers is kept. Recaps and stats tools do start from his record, yet they report counts, and a true fact he has no feeling about is ignored.

## 2. Users

There are two starting points, and neither is closed to the other. The first is a Spotify listener who brings the export of his full listening history. The second is a listener on Bilibili, a video site where much music is heard and which gives no listening record of its own, so a browser extension builds his record as he listens. One person may be both, and there is one page for all of them. People who make music with AI tools are a secondary group, and they stay secondary because none has yet been heard in their own words.

## 3. Goal and how it is measured

The goal is a high-fidelity prototype that a person can try on his own listening within minutes, and that I would choose to use. It is judged by a verdict test I wrote before any idea was scored. The first gate is the reader's reaction in his own words within a minute. The main check asks whether the product shows him something about his taste that he sensed but could not have said (or believed the opposite of), with the plays behind it, or something about a song he already plays that changes how he hears it, from a source he can check, and whether it matters to him. A sentence returned with nothing added, a fact he has no feeling about, or anything he cannot check counts as a failure. For my own test of a product I built, what leads is whether I open it again with no reminder, because my feeling about my own work is not reliable. The test is one reader at a time and unblinded, so it decides whether the prototype is good enough and is no evidence that the idea holds for anyone else.

## 4. Scope

Every feature below belongs to the current scope: none is assigned to a later release, and one that is not built yet is marked as such. Each stage adds one kind of information the stage before could not have.

| Feature | In one line | Where it stands |
|---|---|---|
| Front door and opening | What to bring, then the record read back in one line he can check, and one promise | in testing |
| Song stories | A checked story under every song he came back to, one short scene (an everyday situation with a question) asking which part of the song he comes back for, one song to play next | in testing |
| Pattern cards | Patterns across his listening, each with the plays behind it and one scene to answer | in testing; an earlier form was accurate and left an outside listener flat |
| The key and the closing cards | The key (named after the key in Hume's story of the wine cask, which the page opens with) shows how his listening begins; the closing cards show how new music reaches him | in testing |
| The conversation | A door on a card he answered: four moves in his own AI service, one guess he can refuse, then it ends | built; no reader has run it in this form |
| A song or album that matters | For one or two songs or albums he marks himself: more about it now, a deeper story of it later, and a place to write | the first part is in testing; the deeper story is not written; a further step (one checked fact beside one sentence of his) is designed and tested and is parked |
| What he keeps | A file he owns: what he chose, a line he kept or wrote, what a conversation gave him | in testing; being reworked |
| Prompts for AI music | Prompts in words about sound for his own generator, built from what he kept | built; never used in a generator |
| The browser extension | Records each play on Bilibili and how it began and ended | built and tested; showing a song's story beside the playing video is not built |
| Truth and testing | Every number by code, every story's facts opened at their sources, every model step tested on cases written to be wrong on purpose | in use |

## 5. Requirements

### 5.1 The record and the page

One program builds one page from a Spotify export, from the extension's record, or from both. The page is one self-contained file: it opens in a browser, calls no model and sends nothing anywhere. Today the program runs on my computer; dropping a file onto the page itself is not built. A first screen tells a person who knows nothing what to bring; without a record he can look through an example, which uses real songs with their real stories on a listening record that is made up and labelled as made up. Every line exists in English and in Chinese, each written on its own.

### 5.2 Song stories

A song gets a story only if he chose it: a play he started and heard most of, never a song that only autoplay played. The story is written ahead of time, every fact in it is checked against its source, and it stops on a checked fact before drawing a conclusion. One scene then asks which part of this song he comes back for, with several parts to recognise, a split between two of them, "not sure", and room for his own words. The part he taps shows the source's own words behind it and one next song he does not already have, with why it follows. Nothing on the card requires typing. All his song stories sit on one screen as short rows, and one opens at a time.

### 5.3 Pattern cards, the key and the closing cards

Each pattern card opens with a pattern named in plain words and the plays behind it, then asks what he would do first in one short scene. After his tap it shows the reading that answer would suggest, which he may refuse, and one line from his record that bears on it. He may give part of his answer to a second option, say "not sure", or add his own words. The key shows how his listening begins (whole albums, songs he picked, or songs that played on their own), and two closing cards show how he treats two of his own songs and how new music reaches him. Each card builds on the one before it, and a card is withheld when the record is too thin to hold its pattern.

### 5.4 The conversation

From any card he answered, a button copies one block (a brief, the card's facts and his answers) into whatever AI service he already uses, so the product pays no model cost. The conversation has four moves and then ends: it hands back what he did, sharpens it with one question, offers one guess that he may accept, refuse or accept in part, and names one next song with its reason. It offers a reading and never states one as fact.

### 5.5 A song or album that matters

For the one or two songs or albums that matter most, he places a mark himself; nothing asks him to. The page first gives him more about it than the card showed. It then offers one tap for when it came into his life, and an invitation to write that he may decline once or for good. Only when he accepts does a box open, with a fixed line saying that a listening record cannot show how a person was doing and a pointer to support. His words stay on his device. A deeper story of that song or album, written and checked like a song story and only because he marked it, is planned and not yet written. A further step is designed and tested and is parked: one sentence of his beside one checked fact, in fixed wording, where a model only chooses the pairing and writes nothing. By copy and paste it costs him four actions for one fact, so it waits until the product has its own access to a model.

### 5.6 What he keeps

At the end of the page he names the stretch of listening, keeps or writes one line about it, and saves what he chose, what a conversation gave him and his prompts as one file he owns, which the page can open again. The page itself writes no line on his behalf; a draft, if he wants one, comes from his own AI service, and he decides what is kept.

### 5.7 Prompts for AI music

From a song story, from a conversation or from what he kept, he can ask for a prompt for his own AI-music generator. A prompt is in words about sound, names no artist, never lets a genre tag stand for a sound, and traces every phrase to something he kept. The product generates no audio and never claims the track will be better.

### 5.8 Truth and testing

Every number on the page is computed by code and recounted by separate code. Each story is drafted by an AI agent under a written brief, and a second agent opens every source before a fact is kept. The steps a model performs are tested on cases written for the purpose, with cases that must pass beside cases that must be refused, and on three sizes of Claude model. Every new or changed feature is reviewed by an independent model that has seen nothing else before I see it.

## 6. Principles that bind every line

A model may phrase a sentence but never decides a fact or a number. No screen states who a person is or how he feels; a reading is offered, and he may refuse it. Nothing is scored, ranked or turned into points, streaks or badges. The record stays on his device. Genre tags are never used to describe a sound. Copyrighted audio is never played or stored, and no music database is bought or scraped. No screen shown to a person uses an invented artist or song.

## 7. Out of scope

Generating audio, a social feed and any work to promote the product are not planned. Whether and how the prototype charges is undecided, and nothing is built for it. The page is a file on my computer; putting it online is not yet decided.

## 8. Risks

Is a story about a song enough, when a large service already shows one a swipe away? By itself it is not. Whatever pull this product has rests on starting from the listener's own record, on working where his player offers nothing, and on keeping what he answers, and each of those is still to be shown in use. Will a story invent facts? Language models do, so no fact reaches a page until a second agent has opened its source; the limit is that a song has no story until one is written. Will a person who writes about a hard time be read wrongly? The risk is real, so on that screen the model chooses and never writes, the wording is fixed, and nothing there says how he felt. Is one reader enough? It is enough to decide whether to keep building, and nothing more.

## 9. Open questions

Whether I open the prototype again with no reminder; whether an outside listener responds to the page as it now stands, since he has seen only earlier designs; how many of a new listener's songs already have a checked story, which decides what one more listener costs; whether anyone writes about a song or album at all; whether a prompt built from what a person kept is of use to someone who makes music with AI; and what form the product takes beyond a page and a browser extension.
