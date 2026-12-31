# Standard of Taste: a case study in what a product does with an answer

*Siqi (Bob) Wang · product owner and builder · December 31, 2026 · [中文](case-study.zh.md) · [PRD](prd.md) · [agile plan](agile-plan.md) · [earlier research](research.md)*

*Status: a working product in English and Chinese. A version for RedNote, a Chinese social app, has passed that platform's review, and the [website](https://the-key.playedtoomuch.workers.dev) is open, with one free try of its AI. It has not been announced, and no stranger's answer has come in yet.*

## I. Thirteen songs, told twice

I had the product tested on thirteen songs, each entered twice with a different reason for loving it. All thirteen times, the app recommended the same next song for both reasons. It had asked people why they love a song, saved what they said, shown it back to them, and then ignored it.

Standard of Taste starts from one song a person can't stop playing. It tells them how that song came to be, offers words for why they keep playing it, and uses the words they pick to choose what they hear next. After three songs it offers one sentence about what those songs share, which they can take, change or refuse. The app itself is called The Key, after the key at the bottom of the wine cask in David Hume's essay on taste.

![Four screens of the app: the story of one song, the question below it, the next song that follows from an answer, and the sentence offered after three songs](img/app-2026-12-30.png)

*One visitor's path, with the AI switched off: a story, the question under it, the next song, and the sentence after three songs.*

My working claim is that people keep telling a product about themselves only while telling it changes what they get. Every screen in that test worked, every story on it named its sources, and the trade at the center was still empty. Finding that out changed the product: today, for all thirteen songs, two different reasons lead to two different next songs. In Section II, I describe how the work was set up so that a test could overrule me. In Section III, I walk through the decisions those tests forced. In Section IV, I say what is proven and what is not, and in Section V, I turn to the test that comes next.

## II. How the work was set up

The project began as a public website of hearing tests built on Hume's essay. Three rounds of fixes each kept everything already built, and none of them brought the research into the product. I stopped and rebuilt it with the method taught in Columbia Business School's product courses: research, ideation, a plan, a stress test, a feasibility review, requirements, a prototype, and then validation.

Three rules have held since. First, the mark for a pass is written before the result is seen, so that a result can't move the bar. Second, the history of a song never comes from a model's memory: an AI agent drafts each story from published sources, and a second agent opens those sources to check the facts. For ten of the 1,391 stories, part of that check still rests on a page that could no longer be opened, and those ten are marked. Third, the product never tells a person who they are. It offers a reading of their songs, shows which songs it rests on, and takes no for an answer.

I built with AI throughout. I directed AI coding agents that wrote and tested the code, separate agents that had not built a feature tried to break it, and I made the product decisions. In this repository a commit hook refused any code change that did not state its goal, three red-team findings and what was left unchecked, and the log holds 449 of those findings. That division matters below, because the agents were good at telling me whether the work was correct, and much worse at telling me whether anyone would want it.

## III. The decisions the tests forced

### Part A. The story leads

An early prototype read my listening back to me in five lines. Each line was true, each came with the plays behind it, and I would not have chosen to open it again. The designs that followed included cards that named the patterns in a listening history and a conversation that argued a case about someone's taste. What I responded to was smaller than either: the story behind one song.

I made that story the lead. The library now holds 1,391 stories, each written separately in English and in Chinese, and about 1,600 short facts for songs whose history yields nothing better. When the sources hold no story, the song gets one checked fact and the page says plainly that it isn't a story.

### Part B. Where a model may write

One early feature let a listener write a few sentences about a song that mattered to them, and a model replied. All 72 replies in the evaluation passed the safety check. Put to me on my own words, they gave me nothing: my sentences came back, joined by a cause I had never claimed. The next design let the model choose which checked fact to show and write nothing at all.

Today's rule is narrower and more useful. A model may ask questions, tell a person's own story back from what they said, choose songs and help write lyrics. The history of a song still comes only from the checked library. In other words, the model works on what the person said, where the person can correct it.

### Part C. One song instead of a listening record

Until December the product began with a file: a listener's exported history, or the plays recorded by a browser extension I had scoped, and AI agents had built, for Bilibili, the Chinese video site. The extension logged which of nine ways each play had started, so that only songs a listener had chosen, and never autoplayed ones, got a story. It worked, and most people still had nothing to bring. The front door is now one box for one song title, and a Spotify file is an optional extra later on.

That moved the risk to songs we don't have. I had the library compared with the listening histories of 929 people from a public research dataset. Short facts included, it held the most-played song of about 5 in 100 of them, and a library of the 5,000 most popular songs would have reached only 31. More stories, therefore, can't fix the door. A song without a story now gets a short fact where we have one, two reasons to choose from and songs to play next, and we never invent a history for it.

### Part D. Give first, then use every answer

A song's history is no answer to someone who plays the song for the mood they are in, and at first the app had nothing else to offer them. The first fix put a question about mood at the top of the page. When I opened that version, it felt wrong: the page wanted something from me before it had given me anything. The story went back to the top, and the question now stands below it, where a person can pick one of two reasons, tap a moment, such as when they miss someone or want quiet, or write their own words.

I then had every question in the app traced to whatever used its answer. There were 22. Four led nowhere, so I cut them. Several more stopped too early: a person could describe their taste in their own words, and the sentence about their taste never read it. Those answers now have a use, and the thirteen songs from the opening pass in both languages.

### Part E. A sentence that can be refused

Almost nobody in the ten listener interviews behind this project (from an earlier team project at Columbia Business School) could describe their own taste in words. Thus the product offers words and lets the person argue with them. With the AI on, a model writes the sentence. With it off, the app puts one together from phrases written ahead, as it did here for a listener who had named "Yellow", "Creep" and "Fast Car":

> I like slow songs that start as a whisper and end up loud enough for the neighbours, the kind where somebody's in love and has told the song but not the person.

A sentence like that could be charming and fit anyone. So each version was tested on the songs of 40 real listeners from public data, always against a sentence written for somebody else. An AI reader that saw only the sentence ranked its owner's other favorites above other songs 77 times in 100, against 56 for a stranger's sentence, where 50 is a coin toss. A version written only to be liked lost most of that lead, and I did not keep it. The phrases used without the AI reached only 58, just under the mark of 60 set for them, which is one reason the website opened with its AI on. An ordinary chatbot's sentence fits its owner about as well as ours (75). What a chatbot doesn't give is the rest of the trade: the songs that prove the sentence, a word to change, and a next song that changes with it.

### Part F. What was not built

A study I asked the AI agents for produced an elegant idea: hold several rival explanations of a person's taste, and pick each next song to tell them apart. Tested on the recorded likes and dislikes of 2,000 listeners, songs chosen this way barely beat songs chosen at random. It missed the mark set for it, and it was never built. For the same reason, the app doesn't claim to learn a person's taste from their reactions.

## IV. What is proven, and what is not

| What was tested | On what | What it can't show |
|---|---|---|
| Different reasons lead to different next songs | 13 songs, both languages, all 13 | Whether the songs are good. AI agents chose them, and no listener has judged them |
| The sentence belongs to its owner | Real songs of 40 listeners, 77 against 56 in 100 when a model writes it, 58 when it doesn't | Whether a person feels it is theirs. The reader was an AI model |
| The sentence against an ordinary chatbot's | The same listeners, 80 comparisons: better written 49 times, more interesting 31 | It missed the mark of 48 for interest, and it is the first thing I would improve |
| The library covers what people play | 929 listening histories, most of them English and from 2005 to 2009 | Today's listeners, and listeners in China |
| The app holds together when used out of order | Agents tapping early, twice, fast and after long pauses. The last round found 13 faults of order and timing, since fixed | A real phone in a real hand |

The listening data came from public research sets (Last.fm and Yandex Music). It was used only for testing, and none of it is in the product.

A few friends have tried earlier builds, and the product now goes to people who don't know me. One might ask: "Why not show strangers something smaller, and sooner?" A smaller version was built for RedNote, and I turned it down. Whether our words fit a person can only be judged by somebody who has read the story, picked a reason and heard what came next, so cutting those parts would have cut the test itself. What could be made smaller was the question, and I made it one belief, one path and one count.

## V. The next test

The first strangers will come from RedNote and from the website, and their answers are counted apart. The belief under test is the one everything else stands on: that people will take our words for why they play a song as their own. On RedNote, a person who has seen our two reasons can post one of three answers as a comment: spot on, close, or no. On the website, the choice itself is counted, with no name or song attached. In each place, the first 20 answers count.

If 15 or more say it fits, the direction holds. Were our reasons no better than a coin toss, that would happen by luck about 2 times in 100. If 10 or fewer do, the reasons lose their place under the story, and the product leads with mood and a list of similar songs. Between 11 and 14, there is one more round of 20 and no third. These marks were fixed on December 29, before any answer came in.

Much depends on that one answer, because everything else already reads it. The same words choose the next song, fill the passport, go on a card for a friend, and give a person's own song its sound, and that last step is part of what people will be asked to pay for. If strangers take the words as theirs, the rest of the product is waiting for them.

Everything up to here was judged by me, by friends or by a machine. The next answer has to come from somebody I have never met.
