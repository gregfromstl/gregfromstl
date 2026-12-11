# Are Unit Tests Useless Now?

There's a growing narrative among developers that LLM-driven development has made unit tests obsolete. It claims that because a modern LLM can perfectly one-shot or review localized logic, there's no need to test this logic directly. This would be true if that was the only purpose of unit tests.

### The Misunderstood Purpose of Unit tests

Like most tedious best practices in software, unit tests are more than their name suggests. They not only exist to test localized logic but also act as a forcing function for better code. If you have to write unit tests around a piece of code, that code has to be easily testable. Code that's not testable is (usually) not pure enough, so testability is a very handy code smell. This is the reason TDD is so effective. You write the tests first and will do so in the simplest/easiest way possible. With a clean test in place before you even write the code, you're forced to write clear, direct, pure logic. Any implicit or convoluted behavior won't fit the pre-written test.

The developers who write the best code often have unit tests that look redundant. These unit tests will probably never catch a bug, but their existence ensures the API is pure and practical. If you need a dozen mocks to test something or have to verify some implicit behavior, you probably took a wrong turn somewhere.

**Tests that are easy to work with bring code that is easy to work with (and vice versa).**

> Many other best practices are misunderstood in the same way (e.g. code reviews) and have also come under fire recently.

### How LLMs Ruin Unit Tests

Unit tests (done well) leverage humans' innate inability to work with convoluted tests to prevent convoluted code. LLMs don't have the same limitations. They can crank out the most confusing topsy turvy unit test imaginable in under a second, and it'll pass every time. Besides the fact that these tests often don't test anything meaningful, they also don't enforce any form in the implementation. So yes, those unit tests are absolutely useless.

### Does Code Structure Matter

The localized code LLMs write doesn't need to be tested, and the tests they write don't enforce any sort of code structure. The LLM evangelist among us will now say traditional code structure doesn't matter anymore. There is a world in which they are right (its just not this one).

If we assume that traditional code structure doesn't matter, all software engineering best practices begin to break down. We have years of learnings on how to write maintainable, dependable software (or at least try to). Given LLMs are [radically different](https://github.com/gregfromstl/gregfromstl/blob/main/blog/radical-novelty.md) from human developers, its very possible that their ideal code structure is nothing like what we're used to. If that's the case there is still an ideal structure. There's a way for LLMs to write code that best fits its intended purpose, and there's (currently unknown) best practices to reach that structure. That may be unit tests or it may be something completely different, its too early to say.

Regardless of what the ideal code structure for LLMs is, today we continue to treat LLM-generated code synonymously with human code. We haven't yet started a new field of best practices for LLM-generated code (although we should). Until that happens, I believe we should continue enforcing the same best practices we as developers have held as ideals for decades.
