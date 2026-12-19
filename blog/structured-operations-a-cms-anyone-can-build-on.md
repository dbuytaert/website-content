---
url: 'https://dri.es/structured-operations-a-cms-anyone-can-build-on'
title: 'Structured operations: a CMS anyone can build on'
author:
  name: 'Dries Buytaert'
  url: 'https://dri.es/about'
date: '2026-12-16T08:47:17-05:00'
license: 'https://creativecommons.org/licenses/by/4.0/'
type: blog
summary: 'Drupal has long been good at structured content. If it gets just as good at structured operations, anyone can build applications on top of their CMS.'
tags:
  - Drupal
image: blog/orchestrating-nodes
discussions:
  - { platform: LinkedIn, url: 'https://www.linkedin.com/feed/update/urn:li:activity:7538984088481812480/' }
published: true
featured: true
id: 6576
---

# Structured operations: a CMS anyone can build on

![A person stands before a large, glowing dark sphere filled with stars and surrounded by smaller orbiting nodes.](http://default/files/cache/blog/orchestrating-nodes-640w.jpg)
*© Tithi Luadthong.*

I suspect that for every customization an organization makes to its websites, there are many more that never get built. Think of all the little things that would make your job easier if the CMS behind your website worked slightly differently. 

It can be hard to justify a developer's time to build something that only one or two people will use.

But what if those two people could build these customizations themselves in a few minutes?

Most of the [photo albums on my website](https://dri.es/albums) don't have a description. Adding one is easy. Adding hundreds of them is tedious. I've been meaning to ask the developer of my photo album module for a better workflow. Unfortunately, that's me.

https://www.youtube.com/watch?v=Z-pfdGRgluQ

In this [10-minute video](https://youtu.be/Z-pfdGRgluQ), I show you how I used Claude Desktop to build two custom applications on top of my Drupal site.

<p class="pullquote">My site is just my playground. But I think large organizations will eventually run hundreds of small applications on top of their CMS, many of them built by the people who use them.</p>

Drupal has long been good at *structured content*. I think we need to get just as good at *structured operations*. (Kudos to [Scott Falconer](https://www.linkedin.com/in/scottfalconer) for suggesting the term in one of our Rosetta meetings. I like it a lot.)

Imagine a university that manages its course catalog in Drupal. Each course has a course number, a title, a description and a list of prerequisites. That is structured content.

Looking up a course schedule is an operation. Using Drupal's [Tool API](https://www.drupal.org/project/tool), the course catalog module can describe what that operation does, what inputs it requires and what it returns. That's a structured operation.

The university's IT team could expose that operation as a tool using the Model Context Protocol (MCP). Every call then goes through the module's own validation, permissions and workflows. If the operation is built well, such custom application can't corrupt data, break the site or bypass a workflow, no matter who wrote it.

That is what makes it possible for anyone in an organization, technical or not, to build their own applications on top of a CMS like Drupal.

A department chair could then give an AI agent a list of required courses and ask it to build a custom application that flags scheduling conflicts. An academic advisor could use the same MCP tool to build a course planner for students.

Now give a few hundred students access to that same tool. What will they build for themselves? I have no idea, and neither does the developer of the course catalog module.

A single Drupal developer could enable hundreds of people to build applications that the developer would never have thought of, let alone had the time to build.

What I want is for Drupal modules to [describe their data and operations once](https://dri.es/one-description-inside-and-outside-drupal), so that APIs, AI agents, workflow engines and Drupal's own user interfaces can all work from the same definitions.

That's what I'm pushing for with Rosetta, the initiative I introduced in [my DrupalCon Rotterdam keynote](https://dri.es/state-of-drupal-presentation-september-2026).

Most of [the Rosetta work in Drupal Core](https://www.drupal.org/project/issues/search?issue_tags=rosetta) today focuses on how Drupal describes data. That work is a prerequisite for structured operations, as we need to describe what data each operation accepts and returns.

As Lauri Timmanee points out in [*AI and the future of the CMS*](https://www.timmanee.com/blog/ai-and-the-future-of-the-cms), this could make Drupal's contributed modules even more valuable. The cheaper it becomes to build custom applications, the more valuable the shared building blocks they depend on become.

If you'd like to try this on your own site or modules, the [Agent Access recipe](https://www.drupal.org/project/agent_access) is the easiest way to get started.

PS: Follow the discussion on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7538984088481812480/).
