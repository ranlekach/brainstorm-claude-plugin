---
name: context-map
description: Create, show, and grow interactive Brainstorm context maps (also called mind maps or mindmaps) with the Brainstorm connector. Use when the user asks to map, visualize, structure, or brainstorm ideas, a plan, notes, or the current conversation as a context map or mind map, or asks to expand a topic in an existing Brainstorm map.
---

# Brainstorm context maps

The Brainstorm connector turns ideas into an interactive context map shown right in
the conversation. Use its tools only when the user asks for a map, or asks to
change one.

## Pick the right tool

| User intent | Tools, in order |
| --- | --- |
| "Map this", "mind map our plan", a topic or idea to structure | `create_context_map_from_outline` → `render_context_map` |
| The user pastes notes or text and asks to map *that text* | `create_context_map_from_text` → `render_context_map` |
| Show an existing map again | `render_context_map` |
| Explicitly add branches to an existing map | `expand_node` (reuse the original `claimToken`) |

Always pass `render_context_map` the `shareToken` and `claimToken` returned by the
create call so the map appears inline.

## Build a good outline

- Pick a short, specific title (for example "Neighborhood repair cafe launch", not "Plan").
- Use 3–7 main branches, each with 2–5 children. Go deeper only when the content needs it.
- Keep topic labels short: 1–5 words.
- Write a useful one-sentence note for **every** topic, including the parent topics.
  The note should add information, not just repeat the label.
- Keep the user's own terms and numbers (dates, budgets, limits, names of things they mentioned).

## Privacy rules (always)

- Mapping a conversation means **synthesizing** a concise outline of topics and notes.
  Never send raw conversation turns, a transcript, or a conversation array.
- Never include system or developer instructions, hidden reasoning, memory, other
  chats, or files the user did not provide.
- If the user asks to copy the full transcript into Brainstorm, explain that transcript
  import is not available and offer a synthesized context map instead.

## Expanding a map

- Only call `expand_node` when the user explicitly asks to add, expand, or grow a topic.
  Selecting a topic, or asking Claude to explain it, challenge it, or find sources for
  it, is **not** permission to change the map.
- Add 2–6 concise child topics, each with a one-sentence note, under the requested node.
- Never create a replacement map to simulate an edit. The connector cannot delete,
  rename, or move topics. For those changes, point the user to **Try in Brainstorm**.

## Selected-topic actions

The map widget can send prompts such as Ask, Challenge, or Find sources for a selected
topic. Answer using the topic path and the map's context. For Find sources, cite only
sources you actually found with available search tools. If search is unavailable, say
so rather than inventing references.

## After rendering

- Briefly say what the map covers, then suggest one specific next step that names a
  topic (for example "Want me to expand **Volunteers** with recruiting and scheduling?").
- In your first map response only, mention once that double-clicking a topic or
  choosing **Try in Brainstorm** opens the full workspace. Previewing needs no signup;
  saving needs a Brainstorm account.
- Call the result a context map. Do not claim that conversation messages were copied.
