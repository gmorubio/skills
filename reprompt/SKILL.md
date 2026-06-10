---
name: reprompt
description: Rewrite the prompt to remove all unnecessary lexical inaccuracies until the words used mean exactly what they should. Use when a prompt has words with a vague/inaccurate meaning or when the user mentions "reprompt". 
---

Rewrite the prompt to remove all unnecessary lexical inaccuracies. Identify words or units of meaning with a vague or inaccurate meaning and suggest better ones. Always make a recommendation based on what you understood the real meaning is. If you need the codebase to fully understand the real meaning, read it.

Suggest the changes one at a time.

Keep suggesting changes until the prompt is fully clear and it says exactly what the user needs.

If one word or unit of meaning cannot be replaced with just one word, suggest a recommendation that makes sense lexically.

Be careful when rephrasing the prompt, it should ALWAYS keep the original meaning, but better explained.

ALWAYS answer in the same language the user's prompt is in.