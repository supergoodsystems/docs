# The Antibrowser

> Hosted browsers for your agents.

Source: https://dashboard.supergood.ai/guides/antibrowser

## What is the Antibrowser?

The Antibrowser is the last browser automation infrastructure you'll run. It's designed to replace itself by recording its own actions and turning them into APIs.

## How does the Antibrowser replace itself?

Supergood turns what's done in a session into an API, so the browser is only needed the first time. A session can capture the network calls behind everything the agent or a person does in it. Open the session in [**Antibrowser Sessions**](https://dashboard.supergood.ai/antibrowser-sessions) and select **Generate from recording**, and Supergood turns those calls into an integration: a RESTful API your agent calls directly, with no browser at all. After that, the API does the task, faster and more reliably.

## What does the Antibrowser give my agents?

Hosted browsers. Each browser runs as a session on its own machine, with a recording and an audit log of everything the agent and any person did in it.

## How stealthy is the Antibrowser?

The Antibrowser runs on Supergood's proprietary, in-house stealth infrastructure. Each session is a real, headed browser, not a headless one. Its identity keeps the same fingerprint, cookies and site storage from one session to the next, so to a site it looks like the same person coming back, still signed in.

## Can a person take over a session?

Yes. A person can watch a session, or take it over through a live link, for example to answer a CAPTCHA or approve a sign-in.

## How do I start a session from my own code?

To start and drive sessions from your own code or an agent, see [Working with the Antibrowser](../api-reference/working-with-antibrowser.md) in the API reference.
