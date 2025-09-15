theme: Cocoaphony,7
list: alignment(left)
code: alignment(left)
# AI
# What is it good for?
## (Probably not that.)
### (But not nothing.)

### Rob Napier (rob@neverwood.org)
### cocoaphony@mastodon.social

---- 

> “I come to bury Caesar, not to praise him.”
— *Julius Caesar*, Act  III, Scene  II

^I spend a lot of time working on AI “stuff.” I use AI in real projects. I build AI tools. I talk to people and get their stories. I catalog successes and failures and try to find the patterns.

^And that’s what I want to talk about today. Mostly about what AI is **not** good at, but a bit about what it can be.

^I don’t plan to change anyone’s mind today. If you hate AI, I respect that, and I hope this talk helps you fight it. I kind of like AI, but I spend more of my time stopping bad AI projects than starting good ones, so I hope this helps you do the same.

^If you love AI, I hope to help you avoid more of its problems. Places I’ve seen it fail repeatedly, and so maybe we could do less of that.

---- 
# A word about words

^Any time we talk about AI, it raises questions about what words to use. I’m going to say “AI” today as a shorthand for “things most people mean when they say AI,” which means systems built on large language models. There are a lot of other “AI” things that I think we should focus on more, but LLMs dominate everything today, so that’s what I’m mostly talking about.

---- 
# Generative vs chatbot
^I’m mostly going to talk about generative AI here, where you’re asking AI to generate the final product in some way. You can also use AI to ask questions and get answers. I think that can be really useful, and has its own pitfalls, and deserves its own talk. Today, I’m gong to focus on the generative side.

---- 
# What is “thinking?”

^The verbs we use are importnat. What does an AI do? Is it “thinking?” Probably not, but I’m not a philosopher. I don’t really know what “thinking” means.

---- 

# We turn things into humans so we can understand them

^We’re humans. We use metaphors to help things make sense. And so I’m going to use a lot of metaphors today. If I say my car “wants” to pull to the left, that doesn’t mean I think it has a rich inner life filled with desires. When I say an AI gets “confused,” it’s a metaphor that I hope helps you use the system better.

---- 

# But metaphors are not reality

^But they **are** metaphors. AIs do not behave like humans in many important ways, and you can get yourself in trouble if you push the metaphor too far, and people do.

---- 

# What does AI actually do?
* Assemble context (tokenize and embed)
* Apply model to generate ranked list of tokens
* Select token
* Append to context
* Repeat until “end of message” token

^So let me try to explain what AIs really do without getting too deep in the weeds. Some of this is simplified, but I hope to give a useful intuition. (read list) Let’s walk through that.

---- 
# The Context

^An LLM is a mathematical function that takes a very long vector of tokens called “the context” as input. That context is everything that’s part of this session. All the system prompts. The full contents of all attached documents. Source code files. The entire conversation up to this point, what you’ve sent, and what it’s replied, any tool output. Everything that isn’t its training data. That’s the input of this function. It’s about the size of a medium length novel or maybe two depending on the model, 200,000 to a million tokens. But it’s just one input value. One massive vector.

---- 
# Tokens/Emeddings

| Input       | Tokens              | Token IDs               |
| ----------- | ------------------- | ----------------------- |
| strawberry  | st  - raw - berry   | 302, 1618, 19772        |
| Strawberry  | Str - aw - berry    | 3504, 1134, 19772       |
| STRAWBERRY  | ST - RAW - B - ERRY | 1117, 46176, 33, 132354 |
| ␣strawberry | ␣strawberry         | 101830                  |
| ␣Strawberry | ␣Strawberry         | 138322                  |

^The values in that vector are tokens, which are numbers that each represent a sequences of bytes. Tokenization is a little complicated, so I’m not going to go deep into it here, but each token is generally a word, or a common part of a word like “ing”, and most of them represent about 4 characters in English. Yes, the language matters, and is highly dependent on the kind of text that was used in training.

---- 
### Tokens -\> Embeddings -\> (processing) -\> Tokens

^The tokens are converted to embeddings, which are also vectors, but they represent more of the meaning of the word. So you’d expect all of these token sequences to map roughly to the same embedding vector that represents “strawberry.” Not exactly the same vector, but “close.” For example the token sequences that include a capital S ideally will be a little different since they also suggest this might either be the start of a sentence or might be a name. That’s the kind of information that’s in an embedding. And this is what the model really works on. That’s why it has trouble counting letters. It doesn’t really “see” letters. It barely sees tokens. It really operates on embeddings.

---- 
# Apply model
[.text: alignment(center)] 
$$\mathbf{tokens}_{next} = f(\mathbf{context})$$

$$\begin{array}{c}
\textbf{Context} \\
\begin{bmatrix}
\textit{...lots of stuff...} \\
\textit{...} \\
976 \; \text{(The)} \\
9029 \; \text{(␣capital)} \\
328 \; \text{(␣of)} \\
10128 \; \text{(␣France)} \\
382 \; \text{(␣is)} \\
\end{bmatrix}
\end{array}
\Rightarrow
\begin{array}{c}
\textbf{Next Token} \\
\begin{bmatrix}
12650 \; \text{(␣Paris)} & 91.2\% \\
6240 \; \text{(␣**)} & 1.9\% \\
25 \; \text{(:)} & 0.7\% \\
5542 \; \text{(␣known)} & 0.6\% \\
392 \; \texttt{(␣")} & 0.5\% \\
261 \; \text{(␣a)} & 0.5\% \\
4358 \; \text{(␣called)} & 0.5\% \\
\end{bmatrix}
\end{array}$$

^The context vector is the input to the model. The model is a mathematical function. It takes this vector and outputs a different vector of possible next tokens, ordered by how “good” they would be. The important point is that this is a pure function. There is no state except for the context. For the same input, it will always output the same result. Despite what you’ve heard, models are 100% deterministic if you control the context and set the temperature to zero. I’ll explain temperature in a second. Sometimes you don’t control the context as much as you think you do, depending on the tools involved, and small changes to the context can compound, but it is just a mathematical function.

---- 
# Select Token
^Once you’ve got that list of “good” next tokens, the system needs to pick one to actually use. The obvious thing to do is pick the first one. It’s the “best.” But models can actually perform better if you don’t always pick the first one. And that where some randomness comes in. There are several ways to tune the randomness, but an easy one is called temperature. Zero temperature will always take the first one. Higher temperatures pick more randomly from the list.

---- 
# Append token and repeat
^ However you pick that token, it’s appended to the context, and the whole process begins again. Yes, reevaluating thousands or hundreds of thousands of words all over again to figure out the next token. There are some optimizations, but that’s kind of why it’s so computationally expensive. Every token is based on the entire context including the output of the model.

^And this goes on until the model emits an “end of message” token. That’s it. That’s an LLM.

---- 

# But…
# How does it **do** stuff?

^So what’s missing in all this? Well, how does the model know what day it is? It doesn’t, unless it’s added to the context. How does it read a file? How does it search the web? How does compile code or any of the hundred other things agents do? It can’t. It is a mathematical function. It takes a context and outputs tokens. It can’t interact with the outside world.

^But it does. So how does it do that?

---- 

# Tools

^As part of a prompt, we often include instructions that tell the model if it emits certain tokens, some other software will interpret that as a tool request, and the result of running the tool will be added to the context.

^So the AI emits “modify this file,” and your tool, Cline, Claude Code, Cursor, whatever, sees that, performs the action, and then adds something to the context to say it was done. That’s the heart of how these systems work. Everything’s a tool. The model emits tokens, some other thing adds some result to the context, and we turn the crank on the model again.

---- 
# Thinking?

^“Thinking.” “Reasoning.” They’re similar to tools. Sometimes they’re literally implemented as tools. The AI puts essentially a “\<thinking\>” tag around some of the tokens it emits, and it uses that to write into its own context, to help steer itself towards better results. And bizarrely it actually helps. It’s not really “thinking” in the way people might imagine. The tokens that an AI “thinks” don’t always match up with what the AI outputs in the end. But it does help.

---- 

## **hallucination:** a sensory perception (such as a visual image or a sound) that occurs in the absence of an actual external stimulus and usually arises from neurological disturbance.

====

## **confabulation:** to fill in gaps in memory by fabrication.

^Let’s talk about hallucinations for a moment. It’s not a great word for what’s going on. I think “confabulation” is much more accurate. But it’s the word we use, so I’m not going to confuse people by switching vocabulary. What is it and why does it happen?

---- 

```
// Why did we even write this function?
func makeStuffUpThatNoOneWants() -> String { ... }
```

### This is not a real function….

^First, there is no `makeStuffUp()` method that we could stop calling. Hallucinations are not an active operation, or in some ways, everything an AI does is a hallucination. So it’s not meaningful to prompt an AI “don’t hallucinate” or the like.

---- 

# It’s all lossy compression

^What’s stored in the model is not the training data. It would never fit. It’s more like a jpeg of the training data. And a jpeg where you’ve had to turn the quality knob way down to make it fit. So any time you ask an AI anything, it’s working off of pretty low-resolution information filled with artifacts. Some subjects are better encoded than others, but all of them are lossy. The model is always “making things up” when it responds because it has to fill in missing data.

^We do that, too. Our hearing and sight and memory are all lossy. We’re constantly filling in gaps with plausible “confabulations.” That’s just how these systems work, us included.

---- 
# An AI is not a computer

^And the point of all this is: an AI is not a natural language interface to a computer. An AI is a terrible computer in very much the same way that you are a terrible computer. It’s ok at math, but it’s not a calculator. The surprising thing is that it can do math at all. There is no math subsystem. We didn’t program it to do math. When the models get to a certain size, they just start doing arithmetic, kind of poorly. It’s weird.

---- 

> If you want to reliably run an algorithm, write a program.

^ If you want to reliably run an algorithm, write a program. Don’t use an AI.

^ Most of my AI tools are almost entirely non-AI Python scripts that happen to call out in a few places to an AI for something an AI does well. Most of the program is about gathering all the data upfront so I can hand it all to the AI in a single prompt. That lets me avoid tools and MCP servers and other complexities. I avoid having the AI do orchestration as much as I can. In most cases, that better done in code than prompts.

---- 

# An AI does not learn

> The core barrier to scaling is not infrastructure, regulation, or talent. It is learning. Most GenAI systems do not retain feedback, adapt to context, or improve over time.
-- *State of AI in Business 2025 Report*, MIT.

^MIT released [a study][1] recently that found 95% of organizations were getting no value from AI projects they’d launched. 95%. 

^And one of the top complaints was that AI systems don’t adapt. They don’t learn. They don’t grow. Folks expect AI to be like a new employee. Making lots of mistakes at first, but steadily improving. But most AI systems have no feedback loop. Unless you put things into its context, it won’t know anything more a month from now than it does today. And context is a pretty limited resource, so you can’t just throw everything in there. And if you do, it confuses the model.

^The model itself was frozen at the point it was created. That, plus its context, is all it has to work with. New information doesn’t change the model day to day. And every time you start a new task, all of the previous context is generally lost. AIs do not have any state other than their context. It’s a pure function. Context in, tokens out.

---- 

# AI does not have “memory”
## At least not like human memory
## And not much like computer memory, either

^Yes, there are knowledge bases and RAGs and vector databases and memory systems. But they’re not like human memory. They’re more like a search engine. A knowledge base is something that an AI can choose to query, but it’s an active step, it’s a tool, and pretty expensive, and it won’t do it without pretty explicit prompting. You can’t just say “search anytime you don’t know.” AIs don’t know what they don’t know. 

^Saving a new memory is also an active operation, and AIs don’t often do it without being told. I use ChatGPT most days, and it has a memory system that I’ve had enabled for months. It has recorded a total of 8 memories, and most of them aren’t even valid anymore. Memory systems aren’t what people want them to be.

---- 
# AIs do not dream

^AIs do not dream. There’s no periodic process that applies the day’s events back into the training weights. Changing training weights is very expensive and requires a lot of human effort. It isn’t done that often.

---- 

# AI does not understand itself

^AIs also have no particular way to self-inspect. When you ask an AI “why” it did something, it’s kind of like asking your kids. You may get a plausible story, but it may or may not be accurate or useful. People don’t innately know how their brains work either.

^Remember, at each point in the process, the AI is looking at its entire context and deciding what to say next. There is no state except what is recorded in the context. It may have been trained on AI research papers, so it might have general knowledge about AIs that you lack, but it’s not self-reflection.

^ Similarly, asking an AI to improve prompts for you is a mixed bag. Again, it may have been trained on a list of best practices. But it doesn’t have any way to know much about itself.

---- 
# Let me look that up for you

^My favorite story about this is when I was using an agentic system called Q, which has a command line interface. And I wanted to know if there was an option to do something. So I asked Q. And rather than answering, it asked me for permission to run a command. And that command was `q --help`. And it proceeded to read its own help system, and then report to me that it had no such option. And it was the most passive aggressive response I’ve ever received from an AI.

^But it’s also the point. Q has no special knowledge about its own command line interface. It doesn’t have access to its own source code or its own operations.

---- 
# Playing to AI strengths

^OK, so AI is not a computer, and AI is not a person. It’s a kind of quirky tool, and it can be tricky to find how to use it best. Let’s talk about what it’s good at and isn’t good at.

---- 

# It’s not just you
## Coding tools are (often) more trouble than they’re worth

^Personally, I find AI coding tools more trouble than their worth most of the time. For complicated, existing code bases, I find them very slow, and they make lots of changes they shouldn’t and I have to spend a lot of time undoing. For brand new code bases, they’re pretty good at writing some scaffolding and sketching out some initial implementations so that I can get going quickly. But pretty soon they start making a mess of things. You can prevent that with aggressive prompting, but I find all the prompting isn’t faster or better than just writing the code.

---- 
[.autoscale: true]
# The Vibe Code Cycle

* This writes so much code for me!
* I can’t review all this. That’s ok. It’s fine.
* Why did fixing that bug write so much more code?
* Wait, the bug isn’t fixed.
* Still isn’t fixed.
* Fine, I’ll do it myself
* Oh, no.

^I follow a lot of “vibe coders” to get their stories, and the most common track, and I’ve lived it myself, is initial euphoria and amazement at how good this system is, followed eventually by the crushing realization of what a mess the code has become, unless you keep a very tight rein on it at every step, which is almost the same as writing it yourself.

---- 
# The 2 month rule

^Any time I see someone post about a cool new AI “thing,” I like to set a reminder to ask them about it in two months. Occasionally a get a great success story, which I love. But most of the time, the project doesn’t last that long.

---- 

> “Simplify this.”
> :+1:

^That said, I’ve found AIs are very good at writing small bits of code. Single methods with clear requirements. I don’t usually use agents for that. I just use chat bots and cut-and-paste because it’s faster, and it’s really easy to review and control it’s output.

^I often take 30-line methods that have gotten over-complicated, paste them into a chatbot, and say “simplify this.” And it spits back a five line answer that’s just better in every way. I’ve even had it find and fix bugs in the process. AI is good when code is small and obvious.

---- 

# Reviewing code

^I really like AI as a code reviewer. Every time I review someone’s code, I let an AI review it in parallel. When I’m done, I read over the AI’s review. I find it’s wrong about 30% of the time, and duplicates my findings about 50% of the time, which is actually a good sign. But about 20% of the time, it does find something I missed, and honestly, that’s worth it. It’s especially good at finding mismatches between the documentation and the implementation, bugs in error legs, and copy-paste errors in strings, which are all things that human reviewers often miss.

---

# Self-review cycle?
## Sure, kinda, but no.

^You might think, hey Rob, if AI is bad at writing code, but good at reviewing it, can’t you just have it review it’s own code? And you can, and that’s not dumb. But unfortunately it is not great at catching the kinds of mistakes AIs make. AIs typically overcomplicate things, and the bugs they create a more due to missing the big picture than localized mistakes, and those are the kinds of things the review side isn’t great at catching. So it’s not very good at self-correcting. So good idea, but no.

---- 

# Writing tests
## Stop it.
## Seriously. Stop it.

^Everyone wants to use AI to write tests, and you really need to stop that. AI, in my experience, is terrible at writing tests. I mean, it’s really good at *writing* the tests. It’s just terrible at writing *useful* tests. 

---- 

# Code first: Tightly coupled to implementation

^The most common situation I see is where people write the code first, and then they tell an AI to write tests for it to have code coverage before they commit.

^When you do that, AIs tend to write tests that are very tightly coupled to the implementation. I mean, they’ll pass. But only because they basically say “the implementation does what the implementation does.” And if anything changes in the future, you’re gong to be fixing dozens of really fragile tests, because AIs love to write lots and lots of tests that check very little.

^This is the approach I see people absolutely love when they get started, and really regret later.

---- 

# Tests first: Reviewing is very hard

^But if the AI writes the tests first, TDD style, then you have to very carefully review the tests its writes, and I find unit test code some of the hardest code to review for subtle bugs. If the tests are your ground truth about what the code should do, you really need to write them yourself. They’re the prompt.

---- 

# Oh, how they mock.

^For really simple code with no dependencies, no side-effects, and no race-conditions, AI tests aren’t the worst thing, but they’re also not that valuable

^ If it’s a bit more complicated, then you run into the problem that AIs love to mock things. They will mock and mock until there’s no actual code left being tested. They will mock when nothing needs a mock. They see “test” and immediately go “what can I mock?” And I’ve seen them build more than one mock for the same thing.

^Again, I find this code a nightmare to review because the bugs can be really subtle. Eventually you wind up prompting so carefully you’re basically just writing the tests yourself anyway.

---- 

# Seen in real-life AI-“fixed” tests

```
// This should return 5, but the implementation returns 4.
// Fix this test when the code is fixed
XCTAssertEqual(result, 4)
```

^Which brings me to the other thing people want to do: have AIs fix failing tests. This is worse than having AIs write the tests. I have personally seen AIs rewrite the test to check for the wrong result, with a comment noting that the code returns the wrong result. And I’ve seen AIs rewrite the code to check if its in a test, and if so, hard-code the result so the test passes.

^I’ve seen people prompt AIs well enough to get them to write decent code. I have yet to see a team create good AI-written tests, and I’ve talked to a lot of folks about it. Everyone I’ve talked who said “oh, AI writes great tests” hadn’t actually looked at the tests to make sure they were any good. Quantity is not quality.

^ You have to prompt like a lawyer worried the other side will exploit any loophole. I don’t find it very productive.

---- 

# AIs are better at reviewing things than writing them

^Like with code, in my opinion, AI is better at reviewing tests than writing them. Test code can be particularly susceptible to cut and paste errors that AI is good at finding. It can help you find duplicate tests. And when you have a big matrix of tests that are all very similar, AI can be ok at typing those out for you once you have some examples, though I usually find it’s faster to just do it by hand.

^ I’d really like to use AI to suggest tests given a spec and look for missing tests, and I’m currently working on a project to do that, but I haven’t had a lot of luck making it useful. I think AI might be able to do it, but I haven’t seen it work in practice yet.

^ Anyway, write the tests yourself. Those are what actually define what the software is supposed to do, which is the job.

---- 

# Writing test data

^On the other hand, AI is great at writing test data. When you need a bunch of records that are all kind of the same but a little different, AI writes much more realistic data than the “User 1 from Anytown” records you’re probably writing yourself. And you can ask it to corrupt the data in specific ways to test your error handling. It’s pretty good at writing broken things.

---- 

# Mutation Testing
## Let AI inject bugs for you
## Do your tests catch them?

^But speaking of that, I’m not going to talk about it here because I don’t have time, but search for “Mutation Testing.” It’s an approach that hasn’t been practical before, but I think AI should really be able to do it. It’s something I’m going to experiment with at some point.

---- 

# Documentation

^After tests, the number two thing I see people want to use AI for is writing docs, and that’s a mixed bag.

---- 

# AI architecture docs can be useful
## But you have to review them closely
## No seriously, not just skim them

^There’s value in letting AI explore your code and write high-level architecture docs, as long as you carefully read and revise them. And you’ll need to prompt it pretty well with documentation templates so that it doesn’t fall into its default “here’s how to install a Swift package” documentation. You want it to write architectural summaries to help navigate and understand your code, and you need to make sure it’s correct and well written. If it’s too long for you to review, it’s probably too long to be useful. More is not better. Ask the AI to be more concise and try again.

---- 

# Make your code so obvious that even an AI can understand it

^If the AI makes a lot of mistakes, it tells you your architecture is confusing, and you should improve that rather than just writing more docs. If the AI is getting confused, your coworkers probably are, too.

---- 

# Restating the signature is not “documentation.”
```
/// Search for name
///
/// Parameters:
///    name: (String) name to search for
///
/// Returns:
///    Person if found
func search(name: String) -> Person? { ... }
```

^But this is the kind of “documentation” I see most often when people try to use AI to write docs. I hate this. The point of method-level documentation is to explain **why** to call something. The preconditions. The corner cases. You don’t need to explain that the “name” parameter is a name, and it’s a String. We know that. We can read. We need to know whether “name” is case sensitive. Which fields are checked. How does it behave if there are spaces in it? What if there are multiple matches? That’s documentation. Not “name is a String.”

^These kinds of docs are often worse than nothing because they crowd out better docs. When people see existing docs, they are very hesitant to change them, even if they’re useless. So it can be better to have nothing rather than AI slop.

---- 

# AI is best when...

* It’s not a big deal if it’s wrong
* You can, and will, review the output
* It’s documented well enough that a new hire could do it

^AI is best when it’s not a big deal if it’s wrong. If the output is small enough that you can, and will, review it. For helping with things you could hand to a new hire, and they could be successful right away. And that’s not nothing. I find things like that every day.

^But if it has to be correct. If you can’t easily review it to be sure. AI isn’t the tool. AI is like a genie, and it can grant you wishes, but you need to know precisely what you want.

---- 

# You need to know what you want
## And write it down in a precise way
## Sounds like programming...

^ The most common cause I’ve seen for AI projects to fail is people not knowing what they want the AI to actually do.

^Sound a lot like programming? Yeah. The world still needs programmers.

^When I work with teams who are trying to create a new tool, the first thing I ask is they do the task once by hand. If they want an AI to read trouble tickets and report the most common root causes, I ask them to try doing it. Before you go build some massive RAG vector knowledge base or whatever, make sure the information you need is actually written down somewhere. I see so many people build tons of search infrastructure when there’s no actual content to search.

---- 
[.autoscale: true]
[.column]
## Bad for
* Writing large-scale, production code
* Writing tests and documentation
* Complex debugging
* Following strict instructions and algorithms
* Parsing very large amounts of data
* Speed and reproducibility

[.column]
## Good for
* Writing small-scale code and scripts
* Reviewing code, tests, and documentation
* Spotting mistakes
* Loosely following vague instructions
* Parsing messy and inconsistent data
* Flexibility

^If I can leave you with just one thing, it’s this. AIs are not computers. They’re not people. But most importantly, they’re not magic. They’re tools that are good at solving certain kinds of problems. But if you’ve tried and failed to get them to work, it’s not you. They’re just not that useful for most of the things people want them to do. But they’re good for some things.

^Let’s do more of the good stuff, less of the bad.

---- 
## rob@neverwood.org
## cocoaphony@mastodon.social
## robnapier.net
## cocoaphony.micro.blog
## github.com/rnapier/ai-what


[1]:	https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf