---
layout: post
title: 'API Vulnerability Research'
description: 'First-author research paper on automatically detecting broken access control vulnerabilities in Android app APIs.'
image: /assets/img/thumbs/api.jpg
context: 'Published on arXiv, October 2023. First author, team of four.'
skills: ['Cybersecurity', 'API testing', 'Security research', 'Technical writing']
---

Mobile apps are constantly talking to servers through APIs, and if a server doesn't check who is asking, it can hand one user's private data to another. This is called broken access control. I led a team of four to find out how common it is in Android apps.

We built a modular tool that automates the search. It intercepts an app's valid API requests, modifies them using a set of attack heuristics, then parses the responses to look for sensitive data that shouldn't be there.

After running it on a wide range of Android apps, we found that easily exploitable vulnerabilities were present in **over 50%** of them. They ranged from small leaks of unintended data to full disclosure of passwords, names, addresses, and Social Security numbers. The tool is open source, so developers can use it to test their own endpoints.

Read the full paper: [Finding Vulnerabilities in Mobile Application APIs: A Modular Programmatic Approach](https://arxiv.org/abs/2310.14137).

{% include fig.html src="proj-5/arxiv.webp" alt="The paper's page on arXiv" %}
