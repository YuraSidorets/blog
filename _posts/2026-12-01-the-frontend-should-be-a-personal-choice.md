---
layout: post
title: "The frontend should be a personal choice"
date: 2026-12-01
lang: en
permalink: /en/posts/the-frontend-should-be-a-personal-choice/
categories: blog development
tags: [ai, web-development]
---

The more I use AI, the less I like modern websites.

I google something that interests me. I skip the first few ads and open results one by one. The first site has a top menu, nice animations and a beautiful landing page. I still can't find the information I need. After a few clicks, I might find it hidden in another section. Then I open the next link and repeat the same thing again.

Using AI, I can ask a question and get a direct answer. But I want to verify where it came from, so I still use a browser. Now I'm pissed that I need to find my way through a website when I already know what I'm looking for.

The same happens with web apps. I may know which information I need and what I want to do with it. The service has that information, but getting to it means following its menus, layouts and workflows. Sometimes they help me. Sometimes I spend more time working around them than I would like.

I think the frontend should be a matter of personal choice. People can work with the same service through different interfaces. We can share ideas and information without arranging them the same way on the screen.

I can understand why most services offer a specific view. It takes a lot of work to design, build and maintain. Same view that helps me answer one specific question may never be useful to somebody else to eventually to become a feature. I could ask the developers for it, or build another client myself if the service allows it. But both require effort that may be hard to justify for something I need at the moment.

AI could change that with generative UI. If a browser can make a personalized view from a normal request, it becomes possible to have it when I need it. Asking for a specific view and checking it could take less effort than finding a way to workaround the existing one. It can be useful to one person and still be worth making. At the same time developers of that service would not need to predict every case how someone might want to use its data.

Let's consider a project tracker. Before a release on Friday evening, I want to understand what is blocking us. A board may show which tasks are not finished without making it easy to understand that some of them block several others. I could ask the browser to arrange the tasks to answer that one question. A graph showing the dependencies and the people responsible could help to see where to start. My colleague still could keep using their version of the board. But a date changed in my view would also change in theirs, because we still work with the same data.

The graph might be useful for one meeting. Then I could return to a usual list view, while the tasks and changes stay part of the shared project.

The same idea applies to reading. If I open a long explanation of a system, I'd understand it better through a diagram I can explore. As I keep reading, I may want more detail about one part and skip what I already know. The form can change while I am reading. The author can't prepare a separate experience for every reader, but a browser with some knowledge of the reader might help.

This is why I'd put that ability in the browser. It seems like a more natural place to keep such kind of preferences. A new project tracker could start with the way I usually inspect projects. A new article could use the level of explanation I prefer. I could change those choices on the go and take them with me if I move to another browser.

I'd like web services to treat their frontend as one possible way to use their product. They would make their data and actions available to other clients and keep control of access, shared records and rules. [OpenAPI](https://spec.openapis.org/oas/v3.2.1.html) already gives services a way to describe their HTTP APIs. Choosing a frontend could then become a part of using a service.

Latest Vercel's [UI SDK](https://ui-sdk.dev/docs/core/changelog/introducing-ui-sdk) gives agents UI behaviors to combine into components. Its [WebMCP integration](https://ui-sdk.dev/docs/agents/connect-an-agent/webmcp) lets a browser agent read and use those components when both the site and browser support it. These are basic parts of the idea that are already available to us. I can imagine it helping a browser to build a view for a specific person, while the service provides the data behind.

Changing the form also brings us choices about meaning. A summary can omit a condition that changes the whole idea. A graph can make "related to" look like "blocks". The source can be correct but the view gives me the wrong impression. Keeping the original available would help with checking, though errors could still be easy to miss. I don't think generating a nice interface is enough to solve that.

There is also a reason why service owners can resist it. Their frontend may guide people to upgrades, recommended products or a certain way of working. A browser using my personal choices might hide or rearrange those things. Service owners would see this as losing control over the experience they sell.

That makes the choice of browser important. If my preferences and views are locked inside one browser, I would depend on its owner for the same freedom I wanted from websites.

I would still use a service's normal interface when it works well for me. But I want the option to keep using a service and change the way I use it. If a browser can make a view that helps me answer my question, it shouldn't matter how many other people asked for the same feature.
