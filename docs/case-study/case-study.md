# Standard of Taste: a case study in building a product against my own verdict

*Siqi (Bob) Wang · product owner and builder · [中文版](case-study.zh.md)*

## I. The prototype I would not use

The first prototype of my rebuild read my listening back to me in five lines. One of them said that five of the six songs whose key could be measured were in a major key. It was true, it carried the plays behind it, and I did not care. I had set one test before building anything: would I choose to use this? The answer was no, so the prototype failed, even though every number on it was correct.

That failure is what this case study is about. I argue that a product built on someone's personal data earns attention only when it shows that person something they sensed but could not have said, and that this is a different job from reporting facts accurately. Most listening tools (Spotify Wrapped, stats sites, AI roasts of a playlist) do the second job well. In Section II I explain how I set up the work so that I could fail cleanly; in Section III, what the failure taught; in Section IV, what I am building now and what is still unproven.

## II. How the work was set up

The project started as a "taste gym" with hearing tests based on David Hume's 1757 essay on taste. After three rounds of fixes that each kept everything already built, I stopped and rebuilt it with the method from the Product Management course at Columbia Business School: research, a technology menu, ideation, an agile plan, a Socratic stress test, a feasibility review, a Now-only PRD, a prototype, then validation.

Three rules made the rebuild testable. First, I wrote my own verdict test before scoring a single idea, so the result could not move the goalposts. The test asks whether the product shows me something about my taste that I sensed but could not have said, with the plays behind it, and whether it matters to me; "true, new, don't care" counts as a failure. Second, code decides every fact and number, and separate code recounts it, so a model may phrase a sentence but never decide what is true. Third, the product never says who a person is or how they feel; it names a listening pattern with its plays and offers readings as questions the person can reject.

I built with AI throughout, as one engineer working with several models. Claude wrote and tested the code; outside models (Gemini, then another reviewer) red-teamed each design before I saw it; I made the product calls. That division matters for what follows, because the most useful lessons came from where the models were weakest.

## III. What the failure taught

The first lesson came from a friend who sat with the next version on his own Spotify export. The cards that read his record back met a flat response. The one layer that worked was a short conversation at the end, where he argued with a guess about his taste. That changed the product. The cards became the input to a conversation, the conversation stopped being an afterthought, and I ruled that no plan could ever drop it again.

The second lesson was about who judges what. A model can list every true thing a listening record holds and check that each is true. It cannot tell which of those things will make a particular person want to talk. So I built a starter sheet: code computes about a dozen true claims of different kinds from a record, and I mark which ones would excite the person. My picks were all about a single song (a song where the listening stops, a song played twice in a row), while every claim I rejected was a rule spanning many artists or albums. The reason, once I saw it, was simple: a single song invites a guess about what in it holds you, whereas a rule over many artists leaves nothing to guess. That became the rule for choosing what a card leads with.

The third lesson was about the conversation's voice. I read five first messages from the "music friend" in one evening and rejected each for a different reason: it stayed at the song's name, it read like a report, it told me what I could hear myself, it named credits that changed nothing I heard. What finally drew "a bit" from me was a message that ended with a listening test (one or two songs that carry the same musical element, each with the moment to listen for), because a test gives me something to answer. The brief now asks the friend to talk like a musician, to state its premises in order, and to end on a test rather than a question.

The fourth lesson was about reviewers. An outside model red-teamed each change, and twice in a row it reviewed text we had never sent. Had I treated its word as authority, I would have fixed problems that did not exist. Every finding is now weighed against the actual text and code, and a reviewer's word alone proves nothing.

## IV. What I am building now, and what is not proven

The plan of record has three features that hand off to each other. Taste cards read a person's own Spotify export in their browser, where the file never leaves their machine, and name patterns in how they listen, each with its plays. The music friend continues the card the person picks, inside their own Claude chat, so the product pays no model cost: it makes one guess about the part of a song behind the pattern, and builds a case about the listening rule the record seems to follow and where it breaks. The digging is planned to end in something usable: the friend will turn the guesses the person kept into a prompt for his own AI music generator, so a track starts from the sound he already loves rather than from genre words. That prompt has not been built or tried yet. A listening passport, planned for the next release, keeps the guesses the person accepted.

Every claim on the page is checked by code. The friend's brief is guarded by a script that catches all 77 planted removals of its rules, and its conversations are checked by a log checker with 70 tests. None of that means the product works. My verdict test has not passed yet, and the next step is a real reader's test on his own record. If it passes, the build moves to production code; if it fails, his own words will say which part failed, and only that part gets redone.

One might ask why I would publish a case study before the test passes. My answer is that the method is the part I can already stand behind. A product that can fail its owner's test cleanly is one whose success, if it comes, means something.
