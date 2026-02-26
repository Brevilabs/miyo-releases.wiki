# Context hub as Ambient Context

- A smart ambient context provider is the main selling point. 
- Better search is hard to recognize by users, and being a QMD alternative can't be the main selling point. 

## Preloaded context for any agent
Generate a *miyo.md* file like claude.md, with "claude insight"-like content. This includes who the user is, what they often do with AI, the structure and high-level content of their folder, important topics, and more to help with future interactions.

- **To be addressed:** UX and privacy concerns at the generation step.

## Unified chat history hub
- Copilot chat history from vault
- ChatGPT chat history export -> miyo.md insight
- ChatGPT / Claude app MCP call to write to miyo that ensures all chats after miyo installation are saved to miyo's local folder (when to call?)
- Claude Code hook at `/quit` and `/new, /clear` (?)

## Efficient and effective memory recall
Use progressive disclosure [OpenViking](https://github.com/volcengine/OpenViking) style, with L0 L1 L2 memory.

- Chat history and knowledge base content should be separate. Memory recall should be hierarchical and focus on chat history.