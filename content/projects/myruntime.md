---
title: "MyRuntime"
weight: 3
summary: "Paste any coding problem and get a LeetCode-style environment for it, with tests verified in a sandbox."
link: "https://github.com/dyakubu/myRuntime"
---

Practice problems from a textbook, a blog post, or an interview you just failed aren't on LeetCode. MyRuntime takes that raw problem text and turns it into a runnable exercise: an LLM drafts a function signature, a reference solution, and a test suite, and every test case is executed against the reference in a Cloud Run sandbox before you ever see it. Cases that crash are thrown out instead of being used to grade you. Then you solve it in the browser editor and submit against the full suite. It's bring-your-own-key: generation runs in your browser against your own Anthropic or Gemini key, so the key never touches the server. The backend is a stateless FastAPI service that only runs code; the frontend is React with a CodeMirror editor.

[Try it live](https://myruntime-api-352837256578.europe-west1.run.app/), or press "Load example" to run it without a key.
