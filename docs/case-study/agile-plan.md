# Agile plan: Standard of Taste

*Siqi (Bob) Wang · product owner · updated December 31, 2026 · [中文](agile-plan.zh.md) · [case study](case-study.md) · [PRD](prd.md)*

Standard of Taste (in the app: The Key) shows people their taste in natural language, in words they can change, refuse and use. The path starts from one song a person can't stop playing and ends with a song of their own.

## Where the work stands

The product is built and is being released. A version for RedNote, a Chinese social app, passed that platform's review by December 31. The [website](https://the-key.playedtoomuch.workers.dev) has been open since December 31 with one free try of its AI, and it has not been announced. No stranger's answer has come in yet, so in this plan "built" means tested by scripts and walked through by AI agents, and never means validated.

## What changed since December 14, and why

The earlier plan, from December 14, had 61 user stories ordered by feature. Each feature could be finished while the whole still didn't work, and that is what happened: every part passed its checks, and a person's answer still had no effect on the next song. This plan is ordered by where people leave. Each epic closes one hole a visitor could fall into, and the next epic is worth little until it is closed.

| Before | Now | Why |
|---|---|---|
| Start from a listening file or a browser extension | Start from one song title | Most people have no file to bring |
| Cards about patterns across a record | One sentence about what three songs share | Being accurate was not reason enough to open the pattern cards again |
| A song of one's own was one feature among many | It is where the path ends | Once a person's reason and taste exist as words, a song can be written from them |
| No model on the page | A model for the talk, the person's own story and the lyrics | The history of a song still comes only from checked sources |
| Answers kept for the person to look back on | Every answer changes something | An answer without an effect teaches people not to give one |
| Validation by my own verdict | Validation by the first 20 strangers | I have learned what I can from my own reactions |

## How a story gets done

1. A story enters with a "done when" that somebody else could check.
2. An AI coding agent builds it with tests. Product decisions, such as cutting a question or changing the order of a page, come to me.
3. An agent that didn't build it walks the result in both languages, with the AI on and off, and tries to break it: early taps, double taps, reloads, a slow line.
4. Faults go back, and the same check runs again on the fixed version. A file that changed after passing is checked again before it goes out.
5. Whatever a walk couldn't show is written down with the release, such as real phones and real people.

A test's pass mark is written before its result. When a result misses its mark, the record says so, even if the feature ships.

## The backlog

### Epic 1. The door opens, and the answer counts

*First, because nobody who leaves here sees anything later.*

| Story | Done when | State |
|---|---|---|
| 1.1 As someone who types a famous title, I want the famous song on top, so that I don't think you've never heard of it | One-word hits such as "Hello" and "Stay" show the best-known song first, in both languages | Built |
| 1.2 As someone who misspells a name or uses a nickname, I want to be understood, so that a slip isn't a dead end | Common slips and Chinese nicknames open the right song | Built |
| 1.3 As someone whose song you don't have, I want the same trip as everyone else, so that I'm not punished for my taste | A missing song leads to a reason, a next song and a place in my passport, and never to an invented fact | Built |
| 1.4 As someone who has just named a song, I want to be given something before I'm asked anything, so that answering feels worth it | No question about the song stands above its story, or above the first thing given when there is no story | Built |
| 1.5 As someone who said why I love a song, I want the next song to follow from that, so that telling you was worth it | For 13 songs, two different reasons lead to two different next songs, and the screen names the reason it used | Built: 13 of 13 in both languages. It was 0 of 13 |
| 1.6 As someone who plays a song for a mood, I want to say when I play it, so that you answer the mood and not only the history | Eight moments stand beside the reasons, and a tap changes the songs | Built |
| 1.7 As someone who dislikes a pick, I want it gone, so that the list becomes mine | One tap swaps the song. Saying what was wrong is optional and changes other songs with the same fault | Built |
| 1.8 As someone reading about my song, I want a person and a moment, so that it reads like the comments I stop for and not like an encyclopedia | The story follows one person, stops on a checked fact, and names its sources | Built, for 1,391 songs |
| 1.9 As someone about to press play, I want to know what to listen for and why this song comes next, so that I trust the pick | Five roles each do one job behind one narrator: what happened, the turn, what to hear, what to play next, an opinion | Built. About 650 songs say what to listen for, and 115 stories carry an opinion |

### Epic 2. Taste in one sentence

*Second, because this is where a person first reads their taste in plain language, and it is made from the answers in Epic 1.*

| Story | Done when | State |
|---|---|---|
| 2.1 As someone whose apps only answer with more songs, I want to read what my songs share in plain language, so that I can agree or argue with it | From three songs, a line is offered with the songs that fit and, where there is one, the song that doesn't | Built |
| 2.2 As someone who half agrees, I want to change one word, so that the line becomes mine | A tapped word offers others, and the next song changes at once | Built |
| 2.3 As someone who disagrees, I want to refuse it, so that I'm not stuck with somebody else's description | "No" leads to another line | Built |
| 2.4 As someone who has my own words, I want the sentence to use them, so that I wasn't talking to nobody | Words typed about my taste shape the line, or become it | Built |
| 2.5 As someone whose taste moves, I want to see how my line changed, so that I learn something about myself | The passport keeps each version and names the song that changed it | Built |
| 2.6 As the maker, I want the line to belong to its owner, so that it isn't a horoscope | On 40 real listeners' songs, the owner's line clearly beats a stranger's | Met when a model writes it: 77 against 56 in 100, with an AI model as the reader. Missed without one: 58, against a mark of 60 |
| 2.7 As the maker, I want the line to be more interesting than an ordinary chatbot's | At least 48 of 80 comparisons | Missed: 31 of 80. Shipped as a known weakness |

### Epic 3. A home that remembers

*Third, because there is only something to remember once the sentence exists.*

| Story | Done when | State |
|---|---|---|
| 3.1 As someone who presses Back, I want to land somewhere that is always there, so that I'm never thrown out | Back ends at the theatre from every screen | Built |
| 3.2 As someone who wants nothing in particular, I want something to play with, so that I can enjoy it without thinking | The theatre works with no song named and keeps no score | Built. Nobody has judged the sound on a real phone |
| 3.3 As someone who returns another day, I want something new about my songs, so that coming back isn't the same page twice | A later visit opens on my sentence and a new song with its reason | Built |

### Epic 4. Nothing gets lost, and we can learn

*Done before the website opened, because the first strangers come once.*

| Story | Done when | State |
|---|---|---|
| 4.1 As someone with a passport worth keeping, I want to be told how to keep it, so that my browser doesn't throw it away | After the first sentence, the app says why and offers the file | Built |
| 4.2 As a visitor, I want to erase everything, so that trying it leaves no trace | A second visit after erasing shows nothing of the first | Built, after a test found the last song coming back |
| 4.3 As the maker, I want to know when our reasons miss, so that I can see where people stop | Three totals, with no names or songs: saw the reasons, took one, took neither | Built for the website |
| 4.4 As a reader who spots a mistake, I want to report it, so that the story gets fixed | A report reaches a person | Built for the website |

### Epic 5. The song at the end

*After the sentence, because a song is written from words, and this is where the path has been leading.*

| Story | Done when | State |
|---|---|---|
| 5.1 As someone with a memory tied to a song, I want my own story told back, so that I can keep it | A few questions, then a short story made only from what I said, which I can correct | Built. Needs the AI |
| 5.2 As someone who doesn't know a music tool's terms, I want the sound filled in from my sentence, so that I'm never asked for what I can't say | The song step never opens with an empty question about sound | Built |
| 5.3 As someone who wants the next song now, I want to hear it here, so that I don't lose my place | A player opens inside the page | Not built |
| 5.4 As someone who liked the free try, I want a monthly plan I can leave, so that I can go on without watching a meter | One real purchase, renewal, cancellation and refund all work | Built, tested against a stand-in. Not on sale. It replaced a pack of three songs on December 31 |
| 5.5 As someone who has read my reason and my taste in words, I want to make a song from them, so that I end with something of my own | The lyric comes from what I said about that song, every line can be changed, and pictures the AI added are marked | Built, after the first version ignored what people had picked. Needs the AI. The website's free try stops at the first four lines |

### Epic 6. Going out

*Last, because strangers will meet everything above it at once.*

| Story | Done when | State |
|---|---|---|
| 6.1 As a RedNote user, I want the whole product, so that I don't get a cut-down copy | Every feature is present, or the platform's rule against it is written down | Passed the platform's review |
| 6.2 As a stranger with a link, I want the whole product with its AI, so that I judge the real thing | The AI answers on the public address, checked on a real phone | Open since December 31, with one free try. The check on a real phone is still to do |
| 6.3 As the maker, I want to know whether our reasons fit strangers, so that I build on something true | 20 answers are read against marks fixed beforehand | Waiting for strangers |
| 6.4 As someone who never studied music, I want to win at something by ear, so that I feel I have a good one | A first-time player finishes the first round alone, and everything it teaches is true | Built, not yet in a released version |
| 6.5 As someone with a song on repeat, I want a video worth watching for itself, so that I look for the product behind it | It is public, and its link opens the site | Not started. It waits for what strangers say |

## Cut, parked, or never built

| What | Decision | Reason |
|---|---|---|
| Four questions, such as when a song came into someone's life | Cut | Nothing in the product used the answers |
| Choosing songs to test rival explanations of a taste | Never built | On 2,000 listeners' reactions it barely beat random choice |
| A smaller version for RedNote | Refused | It removed what the test depends on. The answer was to shrink the test and keep the product whole |
| The browser extension that recorded plays | Parked | The product no longer needs a record to begin |
| A model that replies to what a listener wrote about a song | Replaced | It handed people's own words back to them |

## What decides the next step

The first 20 answers from strangers. If 15 or more say our reasons fit, the work moves to the next belief, that people come back and that some pay. If 10 or fewer do, Epic 1 changes: mood and similar songs lead, and the reasons move behind a link. Between 11 and 14, the reasons are rewritten once from what people said and read against 20 new answers. No feature is added while the count runs.

## What is still thin

Every test so far had an AI model or a friend as its judge. The next songs were chosen by AI agents, and no listener has rated them. The lyrics were judged by AI readers on made-up people. The theatre has not been judged by ear. Chinese rap and recent hits are the weakest part of the library. What one visitor costs is an estimate until real people use the AI.
