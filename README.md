# local-kids-agent

By Blue Marshall, [bluemarshall.dev](https://bluemarshall.dev).

A chat agent for children, on the home network: each child has a PIN sign-in, an age, a
daily message limit, an allowed time window, and a safety layer between the model and the
page. Parents run it from a separate desk: accounts, per-child rules, transcripts, a live
log, and a pause switch that stops a child's chat instantly.

**This repository ships a README and screenshots only: the code is not published yet.**

It is a companion app to the family planner, a separate project by the same author that sits
beside it on the home network. The kids agent is a separate application with its own code
and data.

## Screenshots

A throwaway instance on a fresh database with demo accounts (the same made-up Rivera family as
the planner's demo). The model was replaced by a scripted stand-in, so the replies are demo text,
not model output.

| | |
|---|---|
| ![Child sign-in](docs/screenshots/login.png) | ![Chat with Sam](docs/screenshots/chat.png) |
| Sign-in | Chat, as Sam |
| ![Parent desk: Children](docs/screenshots/parent-desk.png) | ![Chat on a phone](docs/screenshots/chat-mobile.png) |
| Parent desk: per-child limits, transcripts and the pause switch | Chat on a phone |

## License

MIT: see [LICENSE](LICENSE). A personal project, shared as it is, with no support promise.
