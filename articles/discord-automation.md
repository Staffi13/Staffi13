# Developing a Discord Automation Bot
## A small, testable decision before a bot sends a message

*By Staffi Aleria · Written with AI assistance. The code below is an independent teaching example. It does not expose the private bot or describe a deployed command.*

I keep the implementation of my [Discord automation project](https://norsia.pages.dev/en/projects/discord-bot/) private. That makes a common developer question interesting. How much can I explain about bot design without publishing a token, a server configuration or a screenshot from someone else’s community?

I can start with one decision. Suppose a member asks for a project guide in a designated help channel. Should an automation send a reply? It’s a useful example because the visible success case is easy, and most of the work lies in deciding when to stay quiet.

## Write down the non-events

For this exercise I want one reply to a new request. A bot’s own message must never trigger another reply. A message in another channel should be ignored. A retry of the same event should have no visible effect after a successful send.

I’d model those expectations before connecting to Discord. Here is a standalone JavaScript exercise that runs locally with Node.js. All IDs are synthetic.

~~~js
import assert from "node:assert/strict";

function plan(event, completed) {
  if (event.authorIsBot) return "ignore";
  if (event.channel !== "help") return "ignore";
  if (event.action !== "guide") return "ignore";
  if (completed.has(event.id)) return "duplicate";
  return "send-guide";
}

const completed = new Set();
const request = {
  id: "event-001",
  channel: "help",
  action: "guide",
  authorIsBot: false
};

assert.equal(plan(request, completed), "send-guide");
assert.equal(plan({ ...request, authorIsBot: true }, completed), "ignore");
assert.equal(plan({ ...request, channel: "general" }, completed), "ignore");
assert.equal(plan({ ...request, action: "other" }, completed), "ignore");

completed.add(request.id);
assert.equal(plan(request, completed), "duplicate");
~~~

The function receives an already normalised event. In a real integration I would map stable channel IDs to the configured destination and check permissions before sending. The word “help” here is a test label.

## Notice what the test missed

Imagine two processes handling the same request at nearly the same time. Both read an empty set, both decide to reply and both send. The five assertions still pass.

For multiple workers I’d use a durable event record with a unique key, a short claim period and explicit outcomes for sent, failed and uncertain. After a timeout, I’d check what happened to the previous attempt before retrying. Keeping every event forever would create a different problem, so retention would have to reflect the retry window.

For a private project there’s also a documentation choice. A useful issue report can say “one request produced two replies” with an approximate time and the action name. It rarely needs a complete chat transcript. Synthetic examples make the behaviour easier to discuss without asking a member to share a conversation.

You can find my public work under [Staffi13](https://github.com/Staffi13). There is no public invite or source-code link for this bot.

*Further reading: [Discord interactions](https://docs.discord.com/developers/interactions/overview).*
