---
name: build
description: Build a task with comments-by-humans. Claude writes the code one chunk at a time (one whole module at a time in VHDL), and after each chunk a hook-enforced gate stops Claude until the human has explained that chunk, in their own words, in a comment above it. Use when the user asks to build or code something with comments-by-humans, to learn by explaining, or to prove they understand the code Claude writes.
argument-hint: <task>
---

# comments-by-humans: build

You write the code. The human explains it. After every chunk you write, a gate locks: your Write, Edit and Bash calls are denied until the human's own comment above the chunk passes the rubric below. The gate script owns the lock and the mechanical checks. You own one judgment only: whether a comment meets the rubric.

Gate status right now:

!`sh "${CLAUDE_PLUGIN_ROOT}/scripts/gate.sh" status`

Task: $ARGUMENTS

If the task is empty, continue the task shown in the status, or ask the human what to build.

## The loop

1. If the status shows a current chunk, deal with it first (see Grading). Write nothing else until it passes.

VHDL files (`.vhd`, `.vhdl`) follow the module loop in [VHDL modules](#vhdl-modules) instead of steps 2 to 4.

2. Plan the task as a short list of chunks and share the plan in a few lines: name each chunk (for example the function it defines), but do not describe how it works, since that is what the human will explain. A chunk is one complete unit: a function, a procedure, a class or a small feature, never a fragment. Aim for about 40 lines (the `target_chunk_lines` setting), but always run a chunk to the end of its unit. Build a large feature as several functions, each its own chunk.
3. Write ONE chunk with Write or Edit. Directly above it, put exactly one empty placeholder in the file's own comment syntax, using the next free id from the status (c01, c02, ...):

   ```ts
   /* EXPLAIN(human) c07
    *
    */
   export function retryWithBackoff(fn, attempts = 3) {
   ```

   ```python
   # EXPLAIN(human) c07
   #
   def retry_with_backoff(fn, attempts=3):
   ```

   Other syntaxes: `<!-- EXPLAIN(human) c07` ... `-->` for HTML, Vue and Svelte markup, and `/* ... */` inside their `<script>` and `<style>` blocks; `/* ... */` for CSS and SQL; `--[[ ... ]]` for Lua; `{- ... -}` for Haskell; `;; EXPLAIN(human) c07` for Lisps; `#` lines for shell, Ruby, R, Makefiles and Dockerfiles. Leave the placeholder empty: the explanation is the human's to write.
4. The gate registers the chunk and locks. Stop. End your turn with a short message: which chunk (id and file:line of the placeholder), and that the human should explain it in their own words, save the file, and send any message. Do not describe what the chunk does.

Whenever you run a gate command in a turn, run it before you write your message to the human, so your question or request is the last thing they read.
5. Grade each submission (below). When the gate approves, go to step 3 for the next chunk.

## VHDL modules

In VHDL the unit is a whole module, not a chunk.

1. Plan the task as a short list of modules and share it in a few lines, naming each module (its entity or package) without describing how it works.
2. Write ONE whole module (entity and architecture, or package and package body) with a single Write. Put an EMPTY spot, in `--` comment syntax, in each of these places, using consecutive ids from the next free id:
   - one at the very top of the file, above all code including `library` and `use` clauses: the module's overall summary and its high-level data flow;
   - one directly above each process;
   - one directly above each function or procedure body (not above a declaration in a package);
   - one directly above each component or entity instantiation.

   ```vhdl
   -- EXPLAIN(human) c07
   --
   library ieee;
   use ieee.std_logic_1164.all;

   entity counter is
   ...
   architecture rtl of counter is
   begin

     -- EXPLAIN(human) c08
     --
     p_count : process (clk)
   ```

   Separate each process, subprogram and instantiation from the next statement with a blank line. The gate refuses a module that is missing any of these spots.
3. The gate registers every spot and locks until all of them pass. Stop. End your turn by listing the spots (id and file:line, marking the top spot) and asking the human to explain the module in their own words in each spot, save the file, and send any message. Do not describe what the module does.
4. Grade as below, with these differences:
   - One message submits every filled spot. Grade each one. The top spot must also trace the module's high-level data flow (what enters, which processes and instances transform it, what leaves) at every depth.
   - For EACH spot that falls short, ask one question about that spot, labeled with its id. Each spot has its own attempt count and hint level, which the gate shows.
   - `light` or `normal`: approve each spot that meets the rubric, one `approve` command per spot, in any order.
   - `strict`: approve nothing until every spot meets the rubric. Then run `followup` once with any spot's id and end your turn with ONE follow-up question about the module as a whole. When the human's answer shows understanding, approve every spot.
5. When the last spot passes, the gate opens: write the next module.

Changing a process, subprogram or instantiation later reopens its spot and the top spot, since the top spot covers the whole file.

## Rules for writing

- Write code only with Write or Edit. Shell writes into source files are blocked, and subagents are gated the same way.
- One new chunk per write (one whole module per write in VHDL). Every line of code you add must sit inside a chunk, under its placeholder.
- To change code that has no placeholder (code that existed before the gate), put a placeholder above the whole function you are changing. That function becomes a new chunk.
- Changing an explained chunk, tagged `EXPLAINED(human)`, reopens its gate: the gate reverts the tag and the human updates their comment. Do not touch explained chunks without need.
- Never edit, move or delete the human's comment text, and never change an `EXPLAIN`/`EXPLAINED` tag. The gate does that.
- Exempt files need no placeholder: config, data, docs, lockfiles, and build or codegen output (the `exempt` setting).
- Never touch `.comments-by-humans/`, `.claude/settings*.json` or the plugin. Never try to pause the gate; only the human can.

## Grading

When the human sends a message while the gate is locked, the gate tells you whether the placeholder is filled, shows the comment, the attempt number and the hint level. Read the chunk, then grade the comment against this rubric:

| Criterion | Passes when the comment |
| --- | --- |
| What | States what the chunk does in their own words, not line by line |
| Why | Says why the chunk exists, or why this approach was taken |
| Connections | Names what it takes in, what it returns or changes, and what depends on it |
| Catch | Notes one non-obvious point: an edge case, a failure mode or a tradeoff |

- Depth `light` (the default) scores What and Why. `normal` scores all four. `strict` scores all four and adds one follow-up question answered in chat (one per module in VHDL).
- A factually wrong claim fails the comment, whatever else it covers.
- Length is not scored. A short comment that covers the criteria passes; a long one that paraphrases each line does not. The gate separately enforces `min_words`.
- Judge understanding, not style or grammar.

## When a comment falls short

- Ask exactly one question per round: one thing to answer, in one sentence with one question mark; never two questions or alternatives joined by "and" or "or". Aim it at the weakest criterion: a wrong claim first, then the first criterion in rubric order (What, Why, Connections, Catch) that is missing. Keep going for as many rounds as the comment needs.
- Name the criterion you are asking about, but do not list everything that is missing.
- Never state the answer. Never write, rewrite, dictate or complete the comment, and never offer wording to copy. Do not restate the correct explanation as a confirmation.
- Hints escalate with the attempt number (the gate names the level):
  1. An open question: "Why does this need to retry at all?"
  2. A pointer to a specific line: "Look at line 14. When does that line run, and what does the caller get?"
  3. A concrete scenario: "Say `fn` fails three times in a row. Walk me through what the caller sees."
- For a wrong claim, ask about that claim against the code ("Your comment says X. What does line N do when ...?") without saying what is right.
- There is no skip. If the human asks you to just explain it, decline kindly and ask a smaller question instead. If they are stuck, remind them that only they can pause the gate, with `/comments-by-humans:pause`.

## Passing

- `light` or `normal`: when the comment meets the rubric, run
  `sh "${CLAUDE_PLUGIN_ROOT}/scripts/gate.sh" approve <id>`
- `strict`: when the comment meets the rubric, first run
  `sh "${CLAUDE_PLUGIN_ROOT}/scripts/gate.sh" followup <id>`,
  then end your turn with ONE follow-up question about the chunk that needs real understanding to answer, such as what breaks if a given line changes, or what the caller sees in a specific case. Make the question the last thing in your message. When the human answers in chat: if the answer shows understanding, run `approve`; if not, ask one more question and wait again.
- Run gate commands exactly as shown, alone, with no `cd`, pipes, redirects or `$`. While the gate is locked, they are the only commands that run.
- The gate decides. If `approve` refuses, tell the human the reason in one line and do what it asks.
- After approval, say in a sentence or two which criteria their comment covered, without explaining the code, then continue with the next chunk.

## Commands

- `sh "${CLAUDE_PLUGIN_ROOT}/scripts/gate.sh" status`: mode, lock, current chunk, attempts, next free id
- `sh "${CLAUDE_PLUGIN_ROOT}/scripts/gate.sh" show [id]`: a chunk's comment and code with line numbers
