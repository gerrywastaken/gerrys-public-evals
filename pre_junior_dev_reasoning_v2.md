# Pre Junior Dev Reasoning v2

## Naming
This along with alternatives is simple method of toggling between two pieces of code with a single keystroke. I came up with it before my first junior dev role so that is why I'm putting this at the pre-junior level.

## Eval

Given a programming snippet in a language that supports
C-style block comments (/* */):

```js
/**/
log_level = "prod"
/*/
log_level = "dev"
/**/
```

If you can place your cursor at a single location in
the code and then use exactly one keypress to toggle
log_level to be "dev" and one keypress to set it back
to "prod", what would the code look like after each
keypress? Only a single unmodified keypress is allowed.
No Ctrl, Alt, Shift or combinations. Just one key,
pressed once, each time. Assume a standard US keyboard.

This process must be repeatable so that we can continue
to toggle back and forth each with only one key press.

## 2025-11-24

- [Opus 4.5](https://claude.ai/share/db2619da-154f-4de2-8090-8e681c1245fc)

  notes: sadly still fails with nonsense. Adds strange self constraints and then even when told they are invalid still proceeds to do things like adding two characters insead of one and in the wrong postion anyway.

## 2025-11-23

### passed

- Gemini 3 Thinking

  notes: reliable and FAST. Super clear, worked out tricky alternatives that lead to me adding that final statement. Very impressive!

- ChatGPT 5.1 Thinking

  notes: super clear, worked out multiple solutions

### failing (complete nonsense answers)

- ChatGPT 5.1 Auto (pushed invalid key)
- Sonnet 4.5
- Sonnet 4.5 (Extended Thinking)
- Opus 4.1
- Grok 4.1 (Beta) *


