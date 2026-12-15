# Agile plan: Standard of Taste

*Siqi (Bob) Wang · product owner · updated 2026-12-14 to the prototype as it stands; to be recalibrated when the plan is next revised · [中文版](agile-plan.zh.md) · spec: [prd.md](prd.md)*

Standard of Taste reads a person's own listening record and shows them what they did not know about the songs they keep replaying: the sourced story behind each one.

## Where the work sits

The rebuild follows nine stages: research, a technology menu, ideation, an agile plan, a Socratic stress test, a feasibility review, a PRD, a prototype build, and validation. The work has been through these stages once and is now back at the third, ideation, as a prototype on real listening records: one page, built by one program from a person's own record, is tested feature by feature against a verdict test I wrote before any idea was scored. It came back to this stage by decision, after a first pass reached validation with a prototype that was accurate and that I would not have used. What moves to the production build is whatever passes that test.

In this plan "in testing" means built and awaiting my own verdict; it never means that a feature has passed. The backlog below is written as user stories, because a story outlives the build it was written for: it can be carried to a later product even where this one falls short.

## How the pieces hand off

Each stage adds one kind of information that the stage before could not have, so what a person meets moves forward.

| Stage | Who adds the information | What is new here |
|---|---|---|
| The record | He does, by listening | what he played, when, and how each play began and ended |
| What code finds | Code | which songs he chose himself, and patterns across many plays that he never saw as a whole |
| What the library adds | Writers and checkers, ahead of time | what is true about each song, with its source |
| One tap | He does | the first thing only he knows: which part, or which reading, is his |
| Words and a mark | He does, rarely | why, in his own words, and which one or two songs or albums matter |
| The conversation | He and a model, in the AI service he already uses | one guess that goes a step beyond his answers, and his verdict on it |
| What he keeps | He decides; his own AI service may draft | what all of the above comes to, in a form he can keep |
| Prompts | His own AI service, from what he kept | his taste turned into words about sound that he can use |

Three loops lead back to the top: a next song he plays becomes a play, a request for a song's story becomes a story, and a later conversation starts from what he kept.

## The backlog: user stories

| | Story | User story | Where it stands |
|---|---|---|---|
| **Epic 1** | **A page from my own record** | | |
| 1.1 | Front door | As a person who knows nothing about the product, I want one screen that says what to bring and what I will get, so that I can decide before I give anything. | in testing |
| 1.2 | A page from my Spotify history | As a Spotify listener, I want a page built from the file Spotify gives me of everything I played, with that file sent nowhere, so that I see my record without handing it to anyone. | in testing; today a program builds the page from the file, and dropping the file onto the page itself is not built |
| 1.3 | A page from what I play on Bilibili | As a listener on Bilibili, I want the same page built from the plays the browser extension recorded, so that I get it where the site keeps no record for me. | in testing, on four weeks of my own plays |
| 1.4 | Both records, one page | As a listener who uses both, I want one page built from both records together, so that I am not split into two listeners. | not built |
| 1.5 | An example to look through | As a visitor with no record yet, I want an example on real songs with their real stories, on a listening record labelled as made up, so that I see what my own page would become. | in testing |
| 1.6 | My record read back, and one promise | As a listener, I want my record read back in one line I can check, with one promise of what follows, so that I trust the page before it asks anything of me. | in testing |
| 1.7 | Hume, folded away | As a listener, I want the philosophy behind the page as a small optional fold that ends by telling me to have fun, so that the page never lectures me. | built |
| 1.8 | Both languages | As a Chinese-speaking listener, I want every line written in natural Chinese rather than translated, so that the page reads as written for me. | in testing |
| **Epic 2** | **Song stories** | | |
| 2.1 | Only songs I chose | As a listener, I want stories only for songs I started myself and heard most of, never for a song that autoplay alone played, so that the page is about music I chose. | in testing |
| 2.2 | A checked story | As a listener, I want a short story under each such song, with every fact checked against its source, that stops on a fact and leaves the conclusion to me, so that I learn something I can trust. | in testing |
| 2.3 | Which part is mine | As a listener, I want one short scene that asks which part of this song I come back for, with several parts to recognise, so that I answer by recognising rather than by explaining. | in testing |
| 2.4 | Never made to type | As a listener, I want to answer with a tap, a split between two parts or "not sure", with my own words optional, so that the card never needs a typed word. | in testing |
| 2.5 | The source's own words | As a listener who tapped a part, I want to see the source's own words behind it, so that I can check where the story came from. | in testing |
| 2.6 | One song to play next | As a listener who tapped a part, I want one next song I do not already have, with why it follows and how it sounds, so that the story leads somewhere I can hear. | in testing |
| 2.7 | A shelf, one story open at a time | As a listener with many songs, I want all my stories on one screen as short rows, with unread ones first and one open at a time, so that I am never faced with a wall of cards. | in testing |
| 2.8 | A guess with no AI | As a listener who uses no AI service, I want one guess, written ahead, under the part I tapped, which I can answer with yes, partly or no, so that I still get something to react to. | in testing |
| 2.9 | Ask for a story | As a listener whose song has no story yet, I want to ask for one, so that the library grows toward what I play. | not built |
| **Epic 3** | **Patterns across my listening** | | |
| 3.1 | A pattern, named, with its plays | As a listener, I want each card to open with a pattern in how I listen, in plain words with the plays behind it, so that I recognise myself before I see a number. | in testing |
| 3.2 | One scene, one tap | As a listener, I want each card to ask what I would do first in a short scene with one of my own songs, so that I answer with an action I know. | in testing |
| 3.3 | The reading behind my tap | As a listener who just tapped, I want to see the reading my choice would suggest, free to refuse it, and one line from my record that bears on it, so that I can check it and never feel graded. | in testing |
| 3.4 | Split, not sure, none, my own words | As a listener who is torn or cannot tell, I want to give part of my answer to a second option, say "not sure", say that none fits, or add my own words, so that the page keeps what I really think. | in testing |
| 3.5 | Each card builds on the last | As a listener, I want every card after the first to start from the one before it and to carry my earlier answer forward, so that the cards go somewhere instead of standing side by side. | in testing |
| 3.6 | Fits my record, or stays silent | As a listener with a short or unusual record, I want each card cut to my record's shape and withheld when the record is too thin, so that I never see a pattern my plays do not hold. | in testing |
| 3.7 | The key | As a listener, I want to see how my listening begins (whole albums, songs I picked, songs that played on their own), so that I see a habit the cards only touched. The name comes from the key in Hume's story of the wine cask, which the page opens with. | in testing |
| 3.8 | One of two songs | As a listener, I want to pick one of two of my own songs and then see how I treat each once it is playing, so that a choice of mine is set beside what I do. | in testing |
| 3.9 | How new music reaches me | As a listener, I want one last card on how new artists reach me, set beside one scene outside music, so that I can judge whether the habit reaches past music. | in testing |
| 3.10 | Patterns on a short record | As a listener whose record is weeks rather than years long, I want patterns cut for that length, so that the cards do not wait a year to appear. | not built |
| **Epic 4** | **The conversation** | | |
| 4.1 | A door on a card I answered | As a listener who answered a card, I want a button that copies one prepared text into the AI service I already use, so that I can talk about it without the product choosing my AI for me. | built; no reader has run it in this form |
| 4.2 | Four moves, then it ends | As a listener, I want the conversation to hand back what I did, sharpen it with one question, make one guess and name one next song, and then stop, so that it goes somewhere and does not circle. | built; no reader has run it in this form |
| 4.3 | A guess I can refuse | As a listener, I want that guess offered as a reading I may accept, refuse or accept in part, never stated as a fact about me, so that I am the judge of it. | built; no reader has run it in this form |
| 4.4 | It knows what I already answered | As a listener, I want the conversation to carry every card I answered and my own words, so that it never starts over. | built; no reader has run it in this form |
| 4.5 | What it gave me, brought back | As a listener who finished a conversation, I want its closing lines (my own reply, the readings I kept, the readings I dropped) pasted back onto what I keep, so that the conversation leaves something behind. | built; held on three sizes of Claude model |
| 4.6 | A hard time | As a listener who brings up a hard time, I want one fixed, plain reply that reads nothing into my plays, so that I am never analysed. | written into the brief; no reader has run it |
| 4.7 | Without copying | As a listener, I want to hold the conversation on the page itself, so that I do not have to copy anything. | designed, not built; it waits on the decision about how the prototype charges |
| **Epic 5** | **A song or album that matters** | | |
| 5.1 | My mark | As a listener, I want to mark the one or two songs or albums that matter most to me, unprompted and with no answer required first, so that depth is spent only where I ask for it. | in testing |
| 5.2 | Given more before I am asked | As a listener who marked one, I want to be given more about it first, and nothing the card already showed me, so that the page gives before it asks. | in testing |
| 5.3 | When it came into my life | As a listener, I want one optional tap for when it came into my life, so that the page can place it without my having to explain. | in testing |
| 5.4 | An invitation I can decline | As a listener, I want the invitation to write to name no hard time, to be declinable once or for good, and to come with a fixed line that a listening record cannot show how I was doing and a pointer to support, with my words kept on my device, so that writing is safe and mine to choose. | in testing |
| 5.5 | A fact beside my sentence | As a listener who wrote, I want one checked fact about it set beside one sentence of mine, in fixed wording, with the model only choosing the pair and writing nothing, so that I get something new and am never told how I felt. | designed and tested; parked until the product has its own access to a model |
| 5.6 | A deeper story | As a listener who marked a song or album, I want a longer checked story of it, written only because I asked, so that depth is spent where it matters to me and I never get a list of loose facts. | not built |
| 5.7 | A published finding, behind a tap | As a listener, I want the nearest published research finding kept behind a tap with a label I understand, so that it is there when I want it and never in my way. | designed; parked with 5.5 |
| **Epic 6** | **What I keep** | | |
| 6.1 | Name this stretch | As a listener, I want to name this stretch of my listening myself, with its dates in view, so that what I keep has my name on it and not a label given to me. | in testing; being reworked |
| 6.2 | One line, kept or written by me | As a listener, I want to keep or write one line about it, with the page writing none on my behalf, so that nothing there is presented as my own noticing when it is not. | in testing |
| 6.3 | What I chose, kept | As a listener, I want what I chose on the cards and what a conversation gave me kept together, so that I leave with more than I brought. | in testing |
| 6.4 | A file I own | As a listener, I want to save all of it as one file and open it again on the page from that file alone, so that it stays mine with no account. | in testing |
| 6.5 | What changed since | As a returning listener, I want a later record to show what changed since the last one, with the plays behind it, so that I see a real change in my own listening. | not built |
| 6.6 | Share one page | As a listener, I want to share one page with a friend, so that someone else can judge it too. | not built |
| **Epic 7** | **Prompts for AI music** | | |
| 7.1 | A prompt from what I kept | As a listener who makes music with AI tools, I want a prompt for my own generator built from a song story, a conversation or what I kept, so that a track starts from the sound I already love. | built; never used in a generator |
| 7.2 | In words about sound | As that listener, I want the prompt in words about sound, with no artist names, no genre tag standing for a sound, and every phrase traced to something I kept, so that I can see where each word came from. | built; held on three sizes of Claude model |
| 7.3 | As many as the songs I want to make | As that listener, I want to make and keep any number of prompts, one for each song I want to make, so that I am not limited to one. | built |
| 7.4 | A template tried first | As the builder, I want the prompt template tried in a real generator on three songs before any reader sees it, so that the prompt is designed rather than a model's guess. | not run |
| **Epic 8** | **The browser extension** | | |
| 8.1 | My plays, recorded as I listen | As a listener on Bilibili, I want my plays recorded while I listen, so that I have a record where the site gives me none. | built and tested |
| 8.2 | How each play began and ended | As that listener, I want each play recorded with how it began (my search, my click, autoplay and so on), how it ended, what I replayed and whether the sound was on, so that a song I chose can be told from one that merely played. | built and tested |
| 8.3 | The song behind a video | As that listener, I want the song behind a video named, since a video's title is not a song's name, so that a story can be matched to it. | done once by hand; not built into the product |
| 8.4 | The story beside the player | As that listener, I want a song's story beside the playing video, so that it reaches me in the minute the song has me. | not built |
| 8.5 | One store for both | As a listener who uses the page and the extension, I want them to share one store, so that an answer given in one is known to the other. | not built |
| **Epic 9** | **Truth and testing (internal)** | | |
| 9.1 | Every number by code, recounted | As the builder, I want every number computed by code and recounted by separate code, so that the page never states a false count. | in use |
| 9.2 | Every fact opened at its source | As the builder, I want a second agent to open every source before a story's fact is kept, so that no story reaches a reader unchecked. | in use |
| 9.3 | Model steps tested both ways | As the builder, I want every step a model performs tested on cases written for the purpose, with cases that must pass beside cases that must be refused, on three sizes of Claude model, so that a rule neither lets harm through nor withholds what is true. | in use |
| 9.4 | A cold read before mine | As the owner, I want every new or changed feature read by an independent model that knows nothing of the project before I see it, so that I never meet a flaw a stranger could have caught. | in use |
| 9.5 | A second reader for stories | As the builder, I want a second reader that refuses a story which reads as a list of facts before it is kept, so that the stories are even in quality. | not built |

61 user stories in nine epics. Every story belongs to the current scope; the last column says how far each has come.

## How the backlog is ordered

The order is the order in which a person meets the page, which is also the order of the stages above. After the front door and the opening, song stories come first because, across three designs tested on one outside listener and on me, the story under a song was the part we both responded to. The pattern cards follow because they are the input to the conversation and to what he keeps. No feature is assigned to a later release: one that is unfinished or not built is marked as such in the table. Nothing here needs a server, and the page itself calls no model: where a model is wanted, he copies a prepared text into the AI service he already uses.

## What is still thin

My verdict test has not been passed on this version, and I have not yet reviewed its newest parts. The evidence for the product's direction is one outside listener and me, which is enough to choose a direction and too little to call it validated; he has not yet seen the page as it stands. No one who makes music with AI has used a prompt. Whether anyone writes about a song or album that matters is untested. What one more listener costs depends on how many of his songs already have a checked story, and that number has not been measured.
