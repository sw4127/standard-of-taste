# Agile plan: Standard of Taste, Initiative 2

*Siqi (Bob) Wang · product owner · [中文版](agile-plan.zh.md) · spec: [prd.md](prd.md)*

## Where the work sits

The rebuild follows nine stages: research, a technology menu, ideation, this agile plan, a Socratic stress test, a feasibility review, a Now-only PRD, a prototype build, and validation. The first full pass reached validation and missed: the prototype was accurate, and I would not have used it. The work returned to ideation on real listening records until my verdict test passes. This plan, Initiative 2, is what came out of that return. Its Now scope is being tested with a real reader; if it passes, it moves to the production build.

## Summary of development plan

The MVP is two features that hand off to each other. Taste cards read a person's own Spotify export back to him in his browser and name patterns in how he listens, each with the plays behind it; each card asks one scene question he answers with a tap, a split between two answers, "Not sure", or a few words of his own. The music friend, his own Claude chat briefed with the card's facts and his answers, continues the card he picks: it hands back what he did, makes one guess one layer deeper about the part of a song behind the pattern, and ends with a listening test. Under the chat, the friend builds a case about the listening rule his record seems to follow and where it breaks, one step at a time, each step resting on what he has already accepted. The export never leaves his browser, and the product pays no model cost. The taste digging ends in something he can use: if he makes music with AI tools, the friend turns the guesses he kept into a prompt for his own generator, so the track starts from the sound he already loves rather than from genre words.

After the MVP comes the listening passport: the whole record cut into stages of listening, each a page named by its music with one claim he can judge, and the guesses he kept with the friend stamped on the page they are about. It comes second because it needs kept guesses, which exist only once the friend works, and because whether a person opens it again can only be judged over weeks of use.

| From | What it hands on | To |
|---|---|---|
| His export | plays, with how each began and ended | Taste cards |
| Taste cards | the picked card's pattern and plays, his taps, splits, "Not sure" and own words | Music friend |
| Music friend | the guesses he kept and dropped, each with its plays | Listening passport |
| Music friend | the guesses he kept | A prompt for his own AI music generator |
| Listening passport | the case so far | Music friend, on the next visit |

## Initiative 2: the record read back

| | Description | User story | Priority |
|---|---|---|---|
| **Epic 1** | **Taste cards** | | **Now** |
| 1.1 | Drop in my export | As a listener, I want to drop my Spotify export on a page that reads it in my browser and warns me at once if it is the wrong export, so that I can see my record without handing it to anyone. | Now |
| 1.2 | The story and its promise | As a first-time visitor, I want a short story that says what the page will do with my plays, so that I know why to keep reading. | Now |
| 1.3 | A pattern, named | As a listener, I want each card to open with a pattern in how I listen, in plain words with the plays behind it, so that I recognise myself before I see a number. | Now |
| 1.4 | One scene, one tap | As a listener, I want each card to ask what I would do first in a short scene with one of my own songs, so that I answer with an action I know. | Now |
| 1.5 | The reading behind my tap | As a listener who just tapped, I want the reading my choice suggests shown as a question, so that I can check it and never feel graded. | Now |
| 1.6 | Split my answer | As a listener torn between two options, I want to give part of my answer to a second one, so that the page keeps what I really think. | Now |
| 1.7 | Not sure | As a listener who cannot tell, I want a "Not sure" that shows every reading side by side and asks nothing more, so that I am never forced to choose. | Now |
| 1.8 | My own words | As a listener with something to say, I want an optional line under every card, so that my words are kept and passed on. | Now |
| 1.9 | The key | As a listener who has seen the cards, I want the habit that runs across them shown at the end, so that I see the whole pattern at once. | Now |
| 1.10 | Two songs, and how each came to me | As a listener, I want to pick one of two songs I play and see how each first reached me, so that I learn how I find music. | Now |
| 1.11 | The closing card | As a listener, I want one last card that sets how I find music beside how I find something else, so that I can judge whether the pattern reaches past music. | Now |
| 1.12 | Fits my record, or stays silent | As a listener with a short or unusual record, I want each card cut to my record's shape and withheld when it is too thin, so that I never see a pattern my plays do not hold. | Now |
| 1.13 | Hume, folded away | As a listener, I want the philosophy behind the page as a small optional fold, so that the page never lectures me. | Now |
| 1.14 | Starters worth talking about | As a listener, I want each card to lead with the most interesting true claim my record holds, chosen from candidates by a person who knows what excites people, so that the card makes me want to talk. | Now |
| 1.15 | Both languages | As a Chinese-speaking listener, I want every line in natural Chinese, so that the page reads as written for me. | Now |
| **Epic 2** | **Music friend** | | **Now** |
| 2.1 | Talk about this card | As a listener who reacts to a card, I want a button that copies one block into my own Claude chat, so that I can argue while the claim still provokes me. | Now |
| 2.2 | It continues my card | As a listener, I want the first message to hand back what I did and guess one layer deeper about the part of my song behind the pattern, ending with a listening test, so that it starts from me and gives before it asks. | Now |
| 2.3 | An argument that moves | As a listener, I want every reply to rest on what I have accepted and test one next step, so that the conversation goes somewhere instead of circling. | Now |
| 2.4 | It gives first | As a listener, I want every reply to give me something, follow my last sentence and ask at most one question, never about my day, so that it feels like talking rather than an interview. | Now |
| 2.5 | A friend with a taste | As a listener, I want the friend to hold its view once when I push back and to say what changed its mind, so that its opinions are worth arguing with. | Now |
| 2.6 | Where my words and my record agree | As a listener, I want the friend to put my taste into words where what I said and what my record shows agree, so that I read something I could not have written. | Now |
| 2.7 | The case as it stands | As a listener who is done, I want two closing lines (the guesses I kept, the guesses I dropped), each with its plays, so that I leave with an argument I can check. | Now |
| 2.8 | A hard time | As a listener who brings up a hard time, I want one fixed reply that reads nothing into my plays, so that I am never analysed. | Now |
| 2.9 | Continue later | As a returning listener with a new export, I want the friend to start from the case I already accepted, so that a second visit moves forward. | Next |
| 2.10 | The friend on the page | As a listener, I want to talk to the friend on the page itself, so that I do not have to copy anything. | Later |
| 2.11 | A prompt from what I kept | As a listener who makes music with AI tools, I want the friend, when I ask after its closing lines, to turn the guesses I kept into one prompt for my own generator, in words about sound with no artist names, each phrase traced to a guess I kept, so that I can start a track from the sound I already love. | Now |
| **Epic 3** | **Listening passport** | | **Next** |
| 3.1 | Keep the case | As a listener, I want the case the friend built saved in my passport, so that the next conversation starts from what I accepted. | Next |
| 3.2 | My stages, named by their music | As a listener, I want my record cut into stages, each a page with its dates and its artists, with "between stages" where nothing holds together, so that I can see the stages I lived through. | Next |
| 3.3 | One claim per stage | As a listener, I want each page to make one claim my record can test, so that I judge the argument instead of writing it. | Next |
| 3.4 | Stamp what I kept | As a listener, I want each guess I kept placed on the page it is about, labelled as my words, so that my passport holds what I said as well as what code found. | Next |
| 3.5 | Keep my passport | As a listener, I want to save my passport as a file and reopen it without a new export, so that it stays mine with no account. | Next |
| 3.6 | Talk about a stage | As a listener, I want to start a conversation from one page of my passport, so that a later visit has a fresh start. | Next |
| 3.7 | What changed since | As a returning listener, I want a new export to show what changed since my last one, with receipts, so that I see a real change in my record. | Later |
| 3.8 | Share one page | As a listener, I want to share one page with a friend, so that someone else can judge the stage too. | Later |
| 3.9 | A prompt from a stage | As a listener, I want to turn one page of my passport into a prompt the same way, so that I can make a track from a stage of my listening. | Next |
| **Epic 4** | **Truth and testing (internal)** | | **Now** |
| 4.1 | Every number by code, recounted | As the builder, I want every number computed by code, broken on purpose and recounted by separate code, so that the page never states a false fact. | Now |
| 4.2 | The log checker | As the builder, I want a program that refuses each bad move in a test conversation, so that a test is judged by more than my impression. | Now |
| 4.3 | Red-team before any test | As the owner, I want every new or changed feature red-teamed by an outside model before a real reader sees it, so that a reader never meets a flaw a reviewer could have caught. | Now |
| 4.4 | A stage method on fictional records | As the builder, I want the stage cut tried on fictional records with planted stages, so that its floors are set before anyone's plays are read. | Next |
| 4.5 | The prompt template | As the builder, I want the prompt template written from the generators' own published prompt guidance and tried in my own generator on three songs, so that the prompt is studied and designed rather than a model's guess. | Now |

40 user stories: 28 Now, 9 Next, 3 Later.

## How the backlog was ordered

Now is the smallest product that tests the riskiest assumption: that a page built from a person's own plays, followed by a friend who continues it, shows him something about his taste he sensed but could not have said. Epics 1 and 2 are both needed for that test, because the friend without the cards starts over and the cards without the friend were met flat. Epic 4 holds the checks the test rests on. The prompt (2.11) is Now because it is where the digging pays off for anyone who makes music, yet it is judged separately, by whether I keep a track made from it in my own generator, so that it never muddies the main test. Everything in Now runs without a server or a model cost. Next is what a second visit needs, and Later is what costs money or needs other people: a model call per chat, a hosted page to share, several exports over months.

## What is still thin

The passport rests on one interview finding, namely that a person judges an argument about his listening better than he writes one; it is untested. Whether a reader feels the argument moving forward or feels judged is untested too, and it holds only while every step names a pattern with its plays. My verdict test has not been met by any version yet; Epic 2 is the bet that changes that.
