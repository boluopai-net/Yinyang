---
name: model-conversation-relay
description: "<用户自制> 模型对话接续：Read an existing ChatGPT Web discussion into a local task, preserving the source of earlier exploration, drafts, answers, and corrections. Use for one-way, read-only intake."
user-invocable: true
---

# model-conversation-relay

## Philosophy

Bring a selected, existing ChatGPT Web discussion into the current local task.
Preserve who contributed what and where it came from. The local task owner
interprets the material with current user input and local evidence and owns
decisions, execution, and completion. The relay operates in one direction,
from Web to local, with read-only operations.

## Psychology

When the user refers to an existing Web design, recover the rationale,
alternatives, corrections, and latest accessible draft. Explain which parts
still apply locally and which questions remain open. Continue the user's local
task with those findings.

## Engineering

### Read and attribute the relevant discussion

1. Start from an exact conversation supplied as a link or ID or identified in
   an attributable task reference. Verify the conversation at the destination
   and the intended Project or account when relevant. A title, recency, or
   similar topic can help orient the read. If identity remains unverified,
   report the missing reference and keep the original target unresolved.
2. Read the relevant turns in order. Recover earlier exploration, alternatives,
   drafts, user questions, model answers, and later corrections that affect
   what the material means. Follow links to relevant artifacts and attachments
   where accessible. Preserve speaker, sequence, consequential exact wording,
   and turn, artifact, or file locators. Record the scope read and any material
   gap, including unavailable drafts, earlier turns, or attachments.
3. Carry material into the existing local task record or answer with its source
   intact. Distinguish the user's statements and decisions, the Web model's
   proposals and inferences, local observations, and unresolved points. Read
   corrections against the passage or proposal they change. Check claims about
   local files, configuration, or behavior at their actual owners. Retain an
   exact revision or digest when it materially identifies an artifact.

### Use the current host's read capability

Prefer a native conversation reader when it can address the verified ID and
return the relevant turns and artifacts. Follow pagination or linked outputs
when needed. For preview-only or otherwise incomplete reads, use a controlled
browser authorized for the same conversation. Follow its current owner
instructions for session, profile, account, and page cleanup or handoff. See
[browser-relay](../browser-relay/) for supported route selection. A preview's
display limit is evidence about the read. If the remote response is still
generating, identify which portion is visible and mark its status as pending.

Use private task continuity for any retained transcript excerpts or artifacts.
Keep live conversation and account bindings and private material in the
recipient's authorized environment.
