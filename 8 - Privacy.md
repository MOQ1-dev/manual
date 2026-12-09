# 8 - privacy

**data stays on the device by default.** readings from a band or ring go to the app, and the app keeps them on the user's phone or in their browser. nothing is sent to MOQ1.

**what you try in the playground and the hosted app stays in your browser.** both run the twin inside the page. they keep some things in local storage on your device: workouts, sleep nights, settings, and webhook deliveries that failed, kept until they are retried or you delete them. nothing is sent to MOQ1. webhooks go out only if the builder configures them, and only to the builder's own address.

**MOQ1 runs no server for app data.** there is no MOQ1 account, no cloud sync and no upload. we do not receive, store or see the data your users produce.

**the website.** the MOQ1 front door is a few static files. it sets no cookies, keeps nothing in browser storage, loads no outside scripts and runs no analytics of its own; its security policy only lets it load its own files. like any website, the host that serves the files may keep ordinary request logs; we do not use them to follow people.

**if you send data elsewhere, it is yours.** an app built on MOQ1 can be set up to send readings somewhere else, for example a webhook, a backend or a health platform. if you do that, you are responsible for that data: tell your users, ask for consent where the law requires it, protect it and delete it when asked. see [7 - disclaimer](7%20-%20Disclaimer.md) and the compliance guide in the code repo: [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).
