# Welcome to Cardi

Cardi is a new kind of **cloud-based** note-taking tool, like Google Keep or Apple Notes. It strives to be as convenient and maintenance-free as a managed service, while also matching the privacy a self hosted solution -- a Venn diagram which usually doesn't have a middle!

## Why This is Weird

All note keeping tools I've seen so far operate on one of a few well-established models:

- **Cloud-based**, where your notes are sent to a 3rd party service for storage
- **Self-hosted**, where you set up and maintain a server that hosts a note-keeping application
- **Local**, where your notes are stored simply as files on a local disk

Each of these solutions has one or more significant compromises in my eyes (centering around privacy, ease of use, and note accessibility), so I set out to make a tool that doesn't have the same disadvantages.

## Solution

We're able to accomplish this by deviating from the usual web-app model. Instead of sending your notes to a proprietary closed-source backend service, Cardi acts as a thin UI directly on top of AWS DynamoDB -- in _your own_ AWS account, where all your own data will live, no black box necessary.

Thanks to this unique design, we're able to support a vital combination of features in Cardi that I wasn't able to find in any other note-keeping tool:

*   Open source (check out the code here on GitHub)
*   Cloud-based (so you can access your notes anywhere, no setup required)
*   Zero setup (just as easy as using a managed service)
*   Total data ownership (it all lives in **your own** AWS account, forever)
*   Free for everyone (all I host is the static frontend, which doesn't cost me anything)

Hopefully, the end result is something you feel you can have faith in, knowing it'll never go down when you need it, or (worse) close its doors after you've been using it for years. Give it a try!