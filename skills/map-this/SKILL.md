---
name: map-this
description: Turn the current conversation, or a topic the user names, into an interactive Brainstorm context map. Use when the user says "Brainstorm map this", "map this conversation", or invokes /map-this.
argument-hint: "[optional topic or focus]"
---

# Map this

Create an interactive Brainstorm context map of the current conversation.

1. Decide on the scope. If the user gave a topic or focus with the request, map only that.
   Otherwise map the main subject of the conversation so far.
2. Synthesize a concise outline: a specific title, 3–7 main branches, short topic labels,
   and a one-sentence note for every topic. Follow the outline and privacy rules in the
   `context-map` skill. Never send raw messages or a transcript.
3. Call `create_context_map_from_outline`, then `render_context_map` with the returned
   `shareToken` and `claimToken`.
4. Summarize the map in one or two sentences and suggest one next step that names a
   specific topic.

If the conversation is empty or too thin to map, ask the user what they would like to
map instead of inventing content.
