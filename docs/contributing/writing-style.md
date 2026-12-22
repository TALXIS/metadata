# Writing style

Writing style is how the documents of every TALXIS repository read, sentence by sentence.

## How it works

Documents read like the Framework Design Guidelines or the design notes of dotnet/runtime: plain, short and technical,
written by an engineer for engineers. American spelling. Terms follow [TRM-1](using-glossary-terms.md#trm-1) to
[TRM-6](using-glossary-terms.md#trm-6). These are never written:

| Kind | Such as |
|---|---|
| Selling | powerful, seamless, robust, best-in-class, unlock, leverage, empower, effortless, exclamation marks |
| Filler | rhetorical questions, "It's not X, it's Y", "Here's the thing", "In short", triads for rhythm, a sentence that repeats the one before |
| Hedging | "generally" or "in most cases" without saying when |
| Emphasis | bold, emoji, chains of em dashes |
| A pointer without a link | "see above", "as described below" |
| Bullets as paragraphs | a bullet that runs to a paragraph, or ends with a period |

## Rules

- <a id="sty-1"></a>STY-1 DO start each block with a sentence that names its subject, never with "It", "This" or "Such".
  A block is the text under one heading, and a reader may land on it alone
- <a id="sty-2"></a>STY-2 DO link a term that a Dataverse developer doesn't know to the glossary at its first use in a
  block
- <a id="sty-3"></a>STY-3 DO NOT write what [the table](#how-it-works) lists
- <a id="sty-4"></a>STY-4 DO NOT name a command that the command line doesn't have; describe what it does. TALXIS/cli
  names its commands by the rules of its command surface
- <a id="sty-5"></a>STY-5 DO wrap prose at 120 columns, never inside a glossary term. The glossary analyzer reads one
  line at a time

## Related

- [Using glossary terms](using-glossary-terms.md): how documents use the words of the glossary
- [Glossary](../platform/glossary.md): the terms of every repository, and the words never used alone
- [Limits](writing-a-page.md#limits): the length of a sentence, a paragraph and a file
