---
title: "Why we’re building Elsa Studio in React"
slug: "why-were-building-elsa-studio-in-react"
description: "How a demo by Cristina changed my mind about Studio, what you can try in Elsa 3.11 and what the move to React means for your Blazor modules."
publishedAt: "2026-12-13"
status: "published"
authors: ["sipke"]
category: "Engineering"
tags: ["studio", "extensibility", "architecture"]
featuredImage: "../assets/2026-12-13-why-were-building-elsa-studio-in-react/designer.png"
featuredImageAlt: "The Order intake workflow in Elsa Studio’s React preview, with the POST /orders endpoint selected and connected to Log order and Return response."
---

# Why we’re building Elsa Studio in React

One of the things I particularly like about the new workflow designer is the little **+** on an activity’s output port.

Click it and an activity picker appears right there. Here I’ve clicked the **+** next to **Log order** and searched for “Write HTTP Response”.

![The activity picker beside Log order shows HTTP Response as the result for “Write HTTP Response”.](../assets/2026-12-13-why-were-building-elsa-studio-in-react/picker.png)

When I select **HTTP Response**, the designer adds it to the workflow and connects it to **Log order** for me.

I realise this probably doesn’t sound terribly exciting. Try it a few times though, and then go back to creating the activity first, positioning it where you want it and connecting the two.

The new designer uses [React Flow](https://reactflow.dev/) and is part of a React implementation of Elsa Studio that you can try as of Elsa 3.11. If you’ve spent any amount of time extending Studio with your own Blazor components, you might be wondering what on earth we’re doing writing another version of it. I would too.

## Why I was reluctant to switch

The first time I had second thoughts about our choice of Blazor was when I noticed how much faster Studio felt to me running on Blazor Server than it did running on WebAssembly. I considered making Blazor Server the default, but I knew we had customers who relied on the WebAssembly hosting model. Besides, we already supported both, so why not let people decide for themselves?

The second time was when Cristina, a fellow member of the Elsa steering committee, showed us an early version of Studio she’d been working on in React.

I was quite impressed. The application felt snappy, the layout was more consistent and I liked the way she’d organised the information on screen. There were lots of little details, like the one I mentioned earlier. Ever since that demo, the UI we’d built with MudBlazor has looked a bit messy to me.

So why the hesitation? Suppose you’re a .NET developer and you’ve just implemented a custom activity in C#. You’d like to provide a nice editor for one of its inputs. With Blazor you can write that editor in C# too, which was one of the things I liked most about our choice of Blazor for Elsa Studio. It still is.

## Who are we making this easy for?

When I first started working on what eventually became Elsa, one of the things I wanted to be able to do was to write activities that someone else could use to put together a workflow. I love figuring out how to implement something complicated and then making it available to someone else as a single activity with a few fields to fill in.

I might spend a day or two writing the editor for those fields. How often will the person designing workflows use it over the next few years?

Elsa is very much a developer-oriented project and I’d like it to remain easy to extend. But if I have to choose, I’m inclined to give more weight to the experience of the person who’s going to be using that editor every day.

As Cristina’s work progressed, I suggested to the team that we do much the same thing we’d done with the two Blazor hosting models. Why not make the React version available as an option and let people try it? The team agreed.

## What about Elsa 4?

For Elsa 4 we decided to go ahead with React exclusively. Seeing what Cristina had accomplished with Elsa 3 had quite a bit to do with that decision.

Something else had changed for me in the meantime. At the time of writing, it’s been about eight months since I last wrote a line of code myself. I’ve been working with AI agents and, in my experience, they were considerably better at building applications with React than they were with Blazor. For all I know that may have changed by now.

I still think it’s easier for a .NET developer to write a Blazor component. How many of us will actually be writing those components ourselves a few years from now, I wonder?

Incidentally, if you were to open the Elsa 4 Studio solution, you’d still find a whole bunch of .NET projects. Studio is a modular ASP.NET Core application built with CShells and Nuplane. The UI consists of React modules served by .NET libraries.

## And my existing Blazor modules?

If you’ve invested in extending the Blazor version of Elsa 3 Studio, I wouldn’t start rewriting your modules on account of this announcement. Blazor is still the default in Elsa 3 and I don’t see it going away anytime soon.

How much we’ll invest in each implementation over time is a question I can’t answer yet. Maintaining two versions of an application the size of Studio is a considerable undertaking. Some of us work on Elsa in our spare time, some of us get to work on it on our employer’s time, and in my case much of the work is funded by customers. If most of my customers want me to spend time improving the React version, that’s where more of my time will go. The same goes for Blazor.

I’m quite curious to see how this plays out.

You can [try the React preview alongside your existing Elsa 3 Studio](https://github.com/elsa-workflows/elsa-core/blob/3.11.1/studio/docs/try-react-studio-preview.md). If you do, I’d love to hear how you get on. Take a workflow you know well and make a change you’d normally make in Blazor. What felt easier? What did you miss?
