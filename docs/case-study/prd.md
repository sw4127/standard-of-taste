# PRD: Standard of Taste

*Siqi (Bob) Wang · product owner · updated December 31, 2026 · [中文](prd.zh.md) · [case study](case-study.md) · [agile plan](agile-plan.md) · [earlier research](research.md)*

Standard of Taste (in the app: The Key) shows people their taste in natural language, in words they can change, refuse and use. It starts from one song a person can't stop playing, tells them how it came to be, offers reasons why they keep playing it, and lets their answer choose what they hear next. It ends with a song of their own, written from those words.

This version replaces the one of December 14, which began with a listening record. In this document, "built" means that the feature is in the current app and has passed automated tests and walkthroughs by AI agents. It never means that strangers have confirmed it, because none of their answers has come in yet.

## 1. Problem

A recommendation system knows a listener by position: which songs and which other listeners sit near them. K-nearest neighbors (KNN) is the simplest form of the idea. That is enough to pick the next song, and it gives the person nothing to read, argue with or use. The tools around it don't fill the gap. A recap reports counts, a story card tells everyone the same story, and a recommendation seldom comes with a reason a person could dispute.

People can talk about what they like. The problem is that the account of their taste that decides what they hear is one they never get to read in plain language. Ten listener interviews from an earlier team project at Columbia Business School fed this idea, and they are too few to show how common the problem is.

Spotify came closest in September 2026, when it [opened its Taste Profile to US subscribers](https://newsroom.spotify.com/2026-09-23/taste-profile-shape-home-feed/), who can read a description of their taste and correct it. In what I have read about it, I found nothing that shows which songs prove a statement and which one breaks it, or that turns the description into a song of the listener's own. A subscription is also the price of entry. That is the room this product has.

## 2. Users

The primary user has one song on repeat, and apps that answer it only with more songs. They may have little patience and no musical training, and they will give one title and one tap before they expect something back.

Two other groups can use the product without being its target. Listeners with a long Spotify history can open their file for a look at their year. People who already make music with AI tools may come only for the last step, the song. I haven't interviewed anyone from that group yet, so it stays secondary.

## 3. Goal and how it is measured

The goal is a product that strangers use, and that some of them pay for, because it shows them their taste in natural language and lets them use it: to choose the next song, to tell a friend, and in the end to make a song of their own.

| Question | Measure | Mark |
|---|---|---|
| Do our words for "why" fit? | The first 20 strangers who answer, counted apart on RedNote and on the website | 15 or more fit: continue. 11 to 14: one more round of 20. 10 or fewer: lead with mood and similar songs instead |
| Do people get through the door? | Of those who name a song, the share who name a second | Watched, with no target yet, because there is no baseline |
| Is the sentence worth having? | How many keep it, change a word or refuse it | Watched. A changed word counts as interest, not as failure |
| Do people reach the end? | Of those who keep a sentence, the share who start a song of their own | Not counted yet, and the next count to add |
| Is there a reason to return? | People who come back on another day | Watched |
| Will anyone pay? | Buyers among those who see the offer | If 150 people see it and nobody buys, stop selling |

If the truth were a coin toss, 15 of 20 would come up by luck about 2 times in 100. The other thresholds are judgment calls, and I would change them once there is a baseline.

## 4. Scope

| Feature | In one line | State |
|---|---|---|
| The door | One box for any song. Misspellings, nicknames and two songs with one title are handled | Built |
| Song stories | 1,391 checked stories in English and in Chinese, and about 1,600 short facts. The first step of the path | Built |
| Five roles behind one narrator | A journalist, a data scientist, a musician, a record collector and a person with taste, each with one job | Built. The last is thin: opinions stand under 115 stories |
| Why, or when | Two reasons to choose from, eight moments to tap, or the person's own words, all below the story | Built |
| Next songs | Four songs, each with a reason. One that misses is swapped with a tap | Built |
| Their taste in a sentence | After three songs, one line about what they share, to take, change or refuse | Built. Livelier with the AI on |
| The passport | Keeps each sentence, song and reason, and shows how the sentence changed from stage to stage | Built |
| The theatre | The home screen: an opera house whose audience sings when touched, with nothing to complete | Built |
| A song of their own | Where the path ends. A short talk, the person's story told back, then a lyric they can edit and a sound description for a music tool | Built. Needs the AI. The website's free try stops at the first four lines |
| My year | A look at a year of listening, from a Spotify file that stays on the device | Built |
| A line for the next listener | A person may leave their reason for the next listener of that song. A human reads each line first | Built, switched on December 31 |
| Hearing a song without leaving | A video player inside the page | Planned |
| Paid plans | After one free try: $4 a month, or $9 once for three months | Built, prices published, not on sale yet |

## 5. Requirements

### 5.1 The path every visitor walks

1. Any title leads somewhere worth reading. A song with a story opens its story. A song without one gets a short fact where we have it, and then four songs or two reasons to choose from. A gap is said plainly and never filled with an invented fact.
2. The story comes before any question. A quiet link near the top serves people who only want similar songs.
3. Below the story stands one question with several kinds of answer: two reasons written ahead, "neither", eight moments, or free text. A single tap is a complete answer.
4. The next songs follow from that answer and say so. Two different reasons for one song must lead to two different next songs.
5. From the third song on, the app offers the sentence. It shows the songs that fit and, where there is one, the song that doesn't.
6. Changing a word in the sentence changes the next song at once.
7. The path ends with a song of their own. What they said about a song becomes the lyric, and the sentence about their taste becomes the sound description.

### 5.2 Rules for every story and every question

A story borrows its pattern from the most-liked comments under songs, which are mostly about a life the song set off: one person, one concrete moment, an ending that leaves room. In a story that person is the one who wrote or sang the song, and every fact has a source. The other half of such a comment, the listener's own life, is never invented. The question under the story asks for it.

Five roles work behind the narrator, and their names never appear on screen. The journalist finds what happened. The data scientist finds the turn in how the song was used. The musician points to one thing anyone can hear, on about 650 songs so far. The record collector picks the next song and says why. The person with taste offers an opinion and calls it one. A new role needs a job that none of these does.

For questions the rules are these. Give first: nothing is asked before something has been given. Pay back at once: an answer changes something on the same screen. Use it again: at least one later step reads the answer. A question that fails the last rule is cut. In December, 22 questions were checked this way, four were cut, and the answers that stopped too early were put to use.

### 5.3 Rules for the sentence

The sentence is how the product shows a person their taste, so its wording has to leave them room. It is about the songs and never about the person. It names no mental state, and it never says "this is your taste". When three songs share nothing, it says so. Any version that replaces it must first pass the owner test: on real listeners' songs, it has to fit its owner clearly better than a stranger's sentence does. The version a model writes passes this test (77 against 56 in 100). The version put together without a model scores 58, under its mark of 60.

### 5.4 Rules for the song

- The lyric is written from what the person said about that one song. Their reasons for other songs stay out of it.
- It never names the song that started it, or the singer.
- Taps alone don't make a lyric, so the app asks one question first. Someone whose words are thin gets a four-line sketch beside that question.
- A line that holds a picture the AI added is marked, and the person can take it out or change any line.
- A lyric that fails the app's own checks, such as one that repeats itself, is not shown.
- The app stops at the lyric and a sound description. It doesn't make the recording.

### 5.5 Where a model is used

| A model may | A model may not |
|---|---|
| Ask a person about their song and tell their story back for them to correct | State the history of a song. That comes only from the checked library |
| Choose next songs, with a reason and an honest warning | Claim that the app has learned the person |
| Offer the sentence and the words to change it | Decide that the sentence is right |
| Draft lyrics from what the person said | Go on with songs when someone's words suggest they may be in danger. The app stops and shows free helplines |

The stories, the reasons, the next songs, the sentence and the passport all work without a model, in a plainer form. The talk, the story told back and the lyrics do not. The [website](https://the-key.playedtoomuch.workers.dev) therefore opened only on December 31, once the model worked there, because without it a visitor would meet the lesser half of the product. It has not been announced yet.

### 5.6 What is saved, and what reads it

Everything in this table stays in the person's browser unless they use the AI. The rule is that nothing is saved unless a later step reads it.

| What a person gives | What reads it later |
|---|---|
| A song | The sentence, the passport and the theatre, where it takes a seat |
| Why they play it | Next songs, the sentence, the passport and the lyrics |
| When they play it | The four songs, the sentence and the passport |
| "Not this one", and what was wrong | The rest of the list and the AI's next choice |
| What they like, in their own words | The sentence and the next songs |
| Yes, half, no or a changed word on the sentence | The next song, the passport and the sound of their own song |
| A year of listening, from a file | Their year page. While the AI is off, also the sentence |
| Their own story | The passport and the lyrics |

Five things leave the device. The words of a talk go to the AI provider, and only when a person uses the AI. The website counts steps without names. It keeps the title of a song we lack, without its sender. A person can also report a mistake in a story, or choose to leave a line for the next listener, which carries no name. "Erase everything" clears the browser, and it is tested on a second visit to make sure nothing returns.

### 5.7 Two languages and two places

Every line exists in English and in Chinese, and each is written for its own reader. The website is the full product. The RedNote version is built from the same app by a script, so the two don't drift apart. It uses the platform's own free model and leaves out what the platform blocks: the Spotify file, links to outside pages, copy buttons and saved files.

### 5.8 Quality bars

- Every story names its sources, and a second agent opens them to check the facts. Ten of the 1,391 stories still rest partly on a page that could no longer be opened, and they are marked. A fact that fails a later check is corrected or removed in every version.
- Each release is walked in both languages at phone width, with the AI on and off, and out of order: early taps, double taps, reloads, and Back.
- The same file that passed is the file that goes out. A changed file is checked again.
- On a simulated slow phone line, the two reasons for a song appear within about 8 seconds of opening the website. The first build took 13.

## 6. Business model

A visitor gets one free try of the AI. After that, there are two plans. The main one costs $4 a month and renews, with four written songs and 100 AI answers. The other costs $9 once for three months, with 12 songs and 250 answers, and ends by itself. What people pay for is the end of the path: a whole song costs the most to run, and it is something they can only get with their own words.

Until December 31 the plan was a pack of three songs for $3. I replaced it for two reasons. People dislike watching a meter run, and a pack turns every song into a tick on that meter. And few people will commit much money to something they have just met, so the month comes first and the longer plan stands beside it. A subscription is easy to make unfair, so the limits are stated before anyone pays, and the price stays close to cost.

By my estimate, a $4 payment from someone who writes two songs loses about 60 cents to payment fees, 90 cents to the model, and 40 cents to refunds and payouts. The $2.10 or so that is left pays for other people's free tries. If buyers stay two months on average, about 2 buyers per 1,000 visitors would cover them. Someone who uses the whole plan leaves much less. Each payment has a ceiling on what its AI may cost, and all AI use pauses at a daily limit.

The stories, the reasons, the next songs, the sentence and the passport stay free, since they are the reason to come back. Nothing is on sale yet, and none of these estimates has met a customer.

## 7. Out of scope

Finished audio is out: better music generators exist, so the path ends with a lyric and a sound description that the person takes to one of them. Accounts, feeds, streaks and leaderboards are out as well. The browser extension that recorded plays on Bilibili works and is parked, because the product no longer needs a record to begin.

## 8. Risks

*Will the reasons fit?* Nobody knows yet, and the rest of the product stands on the answer. That is why this belief is tested first and why "neither" always leads to songs.

*Isn't a chatbot's sentence just as good?* Taken alone, it is. It fits its owner about as well (75 against our 77). When an AI model compared the two 80 times without knowing which was ours, ours was better written 49 times and more interesting only 31. The product therefore can't rest on the sentence alone. Its advantage has to be what surrounds the sentence: the songs that prove it, the word a person can change, the next song that follows, and the song of their own at the end.

*Will the song at the end be worth keeping?* The first version wasn't. It repeated one line nine times, because the reason a person had picked never reached the request that wrote the lyric. The current version reads what they said. In a check on four made-up people, two AI judges kept the stronger model's lyrics over a cheaper model's all eight times. No stranger has judged one.

*What if their song isn't there?* Usually it isn't. For 929 listeners in a public dataset, the library, short facts included, held the most-played song of about 5 in 100. The path for a missing song therefore matters more than the next hundred stories.

*Will a story state something false?* The two-agent check lowers that risk and doesn't remove it. Three lines were corrected in the last week of December, when a claim turned out to rest on a source nobody had read or to say more than its source did.

*Could a platform refuse the app?* Yes. RedNote's review passed the first version by December 31, and it could still refuse a later one. The website depends on no platform's review, so a refusal can't stop the product.

## 9. Open questions

Whether a stranger accepts our reasons, keeps the song at the end, comes back on another day, or pays. Whether the platforms' own models write well enough. Whether people want to say their sentence to somebody else. How the product behaves on many real phones. Only strangers can answer the first of these, which is why they come next.
