---
layout: post
title: "Refining work with AI and the GitHub Copilot app"
date: 2026-12-01
categories: [AI, agentic-assisted development, SDLC]
---

## TL;DR

I ran a small experiment using the GitHub Copilot Desktop app to help get work items ready to be worked on by me and my team of software engineers. I found that it was really useful to add suggestions/comments/questions by combining knowledge of the codebase with the existing context in the work item (that we had partially refined) and much better refined piece of work.

## Introduction
As I have mentioned in previous blogs, I've been using the <a href="https://docs.github.com/en/copilot/concepts/copilot-surfaces/github-copilot-app" target="_blank">GitHub Copilot desktop app</a> at work (in an enterprise, regulated, insurance-based environment) for several weeks. 

I'm always exploring how AI can improve me and my team's effectiveness throughout the SDLC (Software Development Lifecycle). I've been reading more about this recently (e.g. <a href="https://www.atlassian.com/software/confluence/ai" target="_blank">Rovo, Atlassian’s AI solution</a>) and I wanted to understand how the app could help us improve the quality of our refinement by combining product understanding from a work item thats been pre-refined by the team and understanding of the codebase.

I've worked in product teams for over 10 years and I have a relatively uncommon perspective on how work is brought into a team, shaped and refined given I have worked in both product management and engineering roles across different sized organisations. While there are lots of different ways to specify 'problems to be solved' and bring them into a product team, a core belief I have is 'garbage in, garbage out', and that it's important to spend the time up front to get your work items ready for whatever 'definition of ready' your team has.

Onto the experiment.

To keep things really simple and take the smallest possible step, all I did was pass a work item that we had already refined as a team to a new session in the GitHub Copilot app and give it this, quite basic, prompt.


> See this ADO work item #12345.
>
> You are going to help me refine it, ready for handoff.
>
> Identify up to 5 unanswered questions whose answers would materially change user-visible behaviour, implementation scope, or acceptance tests.
>
> For each, explain the decision the team needs to make and give a concrete example.
>
> Cite relevant files where the repo establishes existing behaviour. Flag any conflict between the ticket and the code. Leave product decisions open and make no code changes.

It whizzed away and added the 5 points as a comment on the work item in ADO.

# The question - what was I trying to understand?

As well as improving the rate at which we write code, I'm really interested in other ways AI can improve the 'left hand side' of the SDLC in my team. Specifically, can AI improve the quality of our refinement?

By way of measuring 'quality' here, I mean: can unknowns, product decisions and understanding/specification gaps be found and handled _earlier_ before being discovered during implementation (by an AI agent!) to avoid revisiting the ACs (Acceptance Criteria)/specs in a ticket after implementation starts.

# What I initially thought - my hypothesis

I thought this process would help us correct any assumptions we had made in preparing this work item already. I've been really impressed in general with how well these agentic-assisted development tools can spot patterns/anti-patterns and gaps in functionality, so I thought and hoped that it would able to spot if we had made an invalid assumption anywhere.

# What I discovered - research, experiments and observations

I found the output of the app to be really consumable. Each of the 5 numbered bullets points that the app produced had a consistent structure with a bold-emphasised question, references to the ACs in the ticket and specific references to the files/methods/constants that were relevant. 

Here is what it added to the work item in ADO. I've redacted any sensitive or confidential information. For context, I work in an insurance domain and part of the product that I lead on is essentially a digitised insurance claim journey in a web app.

## (1)

_"Which field should use the [system2] cause list? … Claim Type Question should use the [system2] Claim Cause List …"._

It then went on to cite the relevant chunks of code files and constants for more context.

My thoughts: 'Claim type' and 'claim cause' in this domain are different concepts, but we had obviously got these concepts mixed up when we originally refined the work item, and as a team we had missed them even after 2 rounds of human-led refinement (!). Good catch from AI here!

## (2)

_"What is the authoritative set of Property-eligible causes? The AC says every value must apply to a “Property Claim Type,” but does not define the set or mapping…."_

My thoughts: We hadn't specified this anywhere in the ticket and it wasn't written down anywhere accessible by the tool, and this encouraged us to document this as pre-requisite to working on this task.

## (3) 

_"What should users see when the [system2] list cannot be loaded or is empty? …Also, the older 404 blocker comment and newer “should not be blocked” comment are unresolved against each other"_ 

My thoughts: This is a good spot for an unhappy path which we hadn't thought of, which was useful. 

Interestingly, it wasn’t able to work out for itself that although there are indeed 2 comments on the ticket that do contradict each other, it was because we update tickets when things get blocked/unblocked, so the later comment says "this is unblocked for work". I would have thought that was self-evident for the AI to work out.

## (4)

_"What must remain unchanged for non-[system2] claims? The ticket only states the [system2] path …[code details]"_

And it followed up with some references to components and constants that I recognise and have in my mental model of the code. 

My thoughts: This is an interesting one and worth pausing on: I have worked on this codebase for a few years now, including in the pre-agentic-assisted development era (!), so I have an intimate knowledge of how everything fits together through writing code 'by hand'. I'm sure the details of components/files/methods etc would still be useful in an area of the codebase I hadn't worked on 'by hand', but I'm not sure how much. At what point does it become unnecessary noise, in a world where I am going to get AI to generate the code for me anyway (and I might not even review the code it generates).

## (5)

_"Is this strictly UI work, ... the title says Frontend, but selecting a new code is only useful end-to-end if the form submission maps it correctly…"_

My thoughts: This is a really good comment about the scope of the ticket, and the boundaries of the work. All sensible questions to ask when refining!

And it really made me reflect on how to approach and structure requirements in an agentic-engineering age.

In a world where code wasn’t as cheap to generate, my ethos has always been to make work items as small as possible (but no smaller) to get feedback faster etc. So in that sense, I would always opt for separating out front-end and backend work so they can be worked on independently. This also keeps PRs smaller to make code reviews for humans easier. But when AI leads the coding effort, I think this unit of work is too small and focussing on an end-to-end slice is more appropriate.

# Open questions - what I still don't know

What is the smallest next step to connect individual work items to wider context about our product? We have some wikis and Sharepoint sites etc. where other information lives, and this is something else to explore (to be clear, we are currently using Azure Dev Ops which isn't as advanced as other project management tools like Linear or Confluence which probably do this out of the box).

The broader and larger open question that this leads to is: Are we heading towards an era where product teams iteratively work on specs (e.g., wikis, Confluence docs, etc.), agents autonomously handle the implementation + verification of work and then just report back on results for the next iteration (which is wiki edits!)? I think so, and this is both exciting and slightly daunting.
