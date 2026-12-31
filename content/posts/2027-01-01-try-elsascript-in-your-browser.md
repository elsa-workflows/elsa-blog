---
title: "Try ElsaScript in your browser"
slug: "try-elsascript-in-your-browser"
description: "Does an order for exactly 500 need approval? Change one character in the Elsa Playground, run the workflow and share your version."
publishedAt: "2027-01-01"
status: "published"
authors: ["sipke"]
category: "Product"
tags: ["workflow-authoring"]
featuredImage: "../assets/2027-01-01-try-elsascript-in-your-browser/review-order.png"
featuredImageAlt: "The Elsa Playground shows the order approval script and diagram paused at requestApproval with an amount of 500."
---

# Try ElsaScript in your browser

An order for 750 needs a manager’s approval. An order for 250 goes straight through.

What about an order for exactly 500?

You can try this yourself in the new [Elsa Playground](https://play.elsaworkflows.io/). The first example, **Order approval**, is written in ElsaScript, a little language we’re experimenting with for defining Elsa workflows.

Under **Inputs**, change the amount to `500` and click **Run workflow**. You’ll see `Auto-approved` in the output.

Now leave the amount alone and add a single character to the script. On line 4, change `amount > 500` to `amount >= 500`.

Run it again.

![The order for 500 is waiting at requestApproval. The script and diagram highlight the same activity, and Output offers Reject and Approve.](../assets/2027-01-01-try-elsascript-in-your-browser/review-order.png)

You’re the manager now. Choose **Approve** or **Reject** and the workflow picks up where it left off.

What I particularly like about this example is that you can send it to the person who asked for the approval rule in the first place. Click **Share** and they’ll get a link with your script and the amount you entered. They can run it, change it and send it back. I suspect you’ll find out pretty quickly whether the rule was meant to include 500.

The playground runs ElsaScript in your browser using WebAssembly. There’s nothing to install. External services are simulated, and anyone with a share link can read the script and its inputs, so stick to sample data.

[Give it a try](https://play.elsaworkflows.io/). What’s the first workflow you’d want to put in there?
