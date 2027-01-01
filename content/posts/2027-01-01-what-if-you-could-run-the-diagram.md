---
title: "What if you could run the diagram?"
slug: "what-if-you-could-run-the-diagram"
description: "We checked stock, found zero and shipped the order anyway. Try it in the Elsa Playground and see what running a diagram can teach you about a process."
publishedAt: "2027-01-01"
status: "published"
authors: ["sipke"]
category: "Product"
tags: ["workflow-authoring", "studio"]
featuredImage: "../assets/2027-01-01-what-if-you-could-run-the-diagram/stock-check.png"
featuredImageAlt: "The BPMN process in the Elsa Playground takes the green path to Ship order. The stock check returned zero and the run produced a tracking number."
---

# What if you could run the diagram?

We’re out of sprockets.

We know this because we checked the warehouse. We went ahead and shipped the order anyway.

Would you have spotted that in a diagram?

Open the [Elsa Playground](https://play.elsaworkflows.io/), select **Designer** and switch to **BPMN**. Before you run anything, follow the arrows for a moment.

The process checks stock and waits two hours in parallel. Once both branches have finished, a manager reviews the order. If the manager approves, we ship it.

Select **Check stock** and change **Part** from `motor` to `sprocket`. Click **Run workflow**. The two hours go by rather quickly. You’re the manager, so go ahead and click **Approve**.

![The stock check for sprockets returned zero. The highlighted path leads to Ship order and the output shows tracking number TRACK-P-102.](../assets/2027-01-01-what-if-you-could-run-the-diagram/stock-check.png)

There’s your tracking number.

The parallel gateway labelled **Both ready** did exactly what we asked it to do. It waited for the stock check to finish and for the timer to expire. Did we have enough stock? Nothing in this process ever asked.

Somewhere between reading the words *Check stock* and following the arrow, it’s quite easy to add a business rule in your head.

## What exactly did the manager approve?

Perhaps the manager is allowed to accept an order for parts we don’t have yet. That sounds reasonable to me. I’d still like to know what we’re going to put in the box.

And now we have a rather interesting conversation to have with the people who actually fulfil these orders. Can we ship part of the order? Should we reserve what we have? If the customer is happy to wait, do we really need to ask the manager again when the parts arrive?

I’d love to be able to have that conversation with the workflow open in front of us and try a few answers while we’re all still in the room.

Here’s a small experiment you can do in **Flowchart**. Start a new flowchart and add **Stock On Hand**, **At Least**, **Ship Order** and **Send Email**. Connect the stock check to **At Least** and use the result of the stock check as its **Value source**. Connect **True** to shipping and **False** to email.

The warehouse has 12 motors. Set the threshold to 10 and run it. Then try 13.

At 10 you get a tracking number. At 13 you get an email instead. I’d keep those two cases for the integration tests.

## A little bit of code goes a long way

When we first discussed running ElsaScript in the browser, I was a little sceptical. How useful would it be if you were limited to the activities we happened to include in the playground?

This is probably my favourite part of the experiment so far.

Under **Sequence**, choose **New sequence** and then **Try a scripted activity**. In the warehouse example you’ll find this little piece of ElsaScript.

```elsa
export activity CheckStock(): { frames: Int, motors: Int } {
    return parallel {
        frames: stockOnHand("frame"),
        motors: stockOnHand("motor")
    }
}
```

Select **Use CheckStock in the designer**. You’ve just added an activity to the toolbox. The other activity in the same file, `ReserveBoth`, stays private because we left off `export`.

Add **CheckStock** to the sequence, followed by **Reserve Stock**. For **Units source**, select **1. CheckStock · motors**. Run it and you’ll reserve all 12 motors in our simulated warehouse.

![A sequence uses the motors output of the scripted CheckStock activity as the number of units to reserve.](../assets/2027-01-01-what-if-you-could-run-the-diagram/checkstock-activity.png)

The person building the sequence works with frames and motors. The person writing the activity decides how to look up those quantities. And if you happen to be both people, select **CheckStock** and click **Edit activity**. You’re back in the code.

Now imagine embedding a designer in your own application. What would you put in the toolbox? If you’re building software for a warehouse, I suspect someone will ask for **Reserve available stock** fairly soon.

## What’s running in the browser?

The playground reuses canvas components from Elsa Studio. Sequences and flowcharts run through ElsaScript and Elsa’s native workflow model using WebAssembly. The BPMN preview has its own in-memory interpreter and supports importing and exporting a subset of BPMN 2.0 XML.

These are separate models. The playground simulates external services, advances a virtual clock and starts each run afresh. You can try some fairly irresponsible things without inconveniencing anyone in the warehouse.

I used to think about a playground primarily as a way to try Elsa without having to install anything. What excites me now is the possibility of putting a working example right next to a paragraph in the documentation, a requirement or even a bug report.

Imagine getting a bug report that says “We shipped an order for a part we don’t have” with a small BPMN file attached. You open it in the [playground](https://play.elsaworkflows.io/), run it and see exactly how that happened.

I’d quite like to get that bug report before we ship the first order.
