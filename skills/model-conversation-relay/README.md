# model-conversation-relay

[简体中文](README.zh-CN.md)

Read an existing ChatGPT Web discussion into a local task. Recover the earlier
exploration, drafts, relevant turns, and later corrections with their sources
intact. The local task owner interprets that material alongside current user
input and local evidence, then continues the work.

The relay is one-way and read-only. It reads an exact existing target. Chat
creation, outbound messages, and model or account changes are outside its
operation. See [SKILL.md](SKILL.md) for the full method.

## Install and use

Install `model-conversation-relay@boluopai` through the collection's
[Codex instructions](https://github.com/boluopai-net/Yinyang/blob/main/docs/codex.md),
or provide this directory through your host's supported Skill mechanism.
Supply the existing conversation link, ID, or attributable task reference
and explain what the local work needs from it.

Use a native reader that can verify the conversation and read the relevant
turns. When it returns only previews or omits needed material, a controlled
browser can read the same target in the intended authorized session. See
[browser-relay](../browser-relay/) for supported route selection. Resolve
session, account, and any private task storage through your own host.

For example, ask to carry an existing Web design exploration into local work,
including the drafts it refers to and the user's corrections. The return
identifies the discussion and scope read, locates the relevant material, and
reports gaps such as missing turns, unavailable artifacts, or an answer still
generating. Keep any retained private material in the local task's records.
