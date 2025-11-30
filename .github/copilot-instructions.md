<!-- .github/copilot-instructions.md - repo-specific guidance for AI coding assistants -->
# Copilot / AI agent instructions — Ruby_Practice

This repository is tiny and contains a single interactive Ruby script: `get_numbers.rb`.
Follow these focused, actionable rules when making changes or suggesting edits.

1. Big picture
   - Single-file CLI program: `get_numbers.rb` is an interactive script that prints prompts and reads from STDIN.
   - No tests, no CI, no dependencies (pure Ruby). Keep modifications self-contained and runnable with `ruby`.

2. How to run locally (developer workflow)
   - Run the program from the repository root with:
     ```bash
     ruby get_numbers.rb
     ```
   - The script uses `puts` and `print` for output and `gets` to read input. Note: `gets` returns a string containing the trailing newline — callers expect to use `String#chomp` if they want to remove it.

3. Editing and debugging guidance
   - Preserve the interactive behavior when changing prompts. Keep `print`/`puts` messages concise, and ensure input prompts include a trailing space for a good UX (e.g., `print "What's your name? "`).
   - If adding automated tests, refactor input/output interactions to be injectable (e.g., allow passing an IO-like object or extract core logic into pure functions). Tests should avoid calling `gets` directly.
   - For quick debugging, run Ruby with `-w` to see warnings, or try `ruby -rdebug get_numbers.rb` / use `pry` if added as a development dependency.

4. Project-specific patterns and caveats
   - Current code reads `input = gets` and then prints `Welcome, #{input}` — because `gets` includes the newline, the output will contain an extra line break. If you need a trimmed value, use `input = gets.chomp`.
   - Avoid changing the program's interactive prompts to non-interactive pipes unless you also add unit/integration tests and CI.

5. Suggested small tasks an AI agent may propose
   - Add `chomp` to user input so `input` contains a clean value, or explicitly show why `gets` newline is intended.
   - Extract a minimal game loop / logic function so the program can be unit-tested.
   - Add a `README.md` and simple tests (Minitest) demonstrating expected behavior for the main interactions.

6. Files to reference when making changes
   - `get_numbers.rb` — primary source of truth. Use this file to infer user-facing messages and program behavior.

If anything in this layout or the project's goals are incorrect or incomplete, leave a brief note in a review comment and I’ll iterate on these instructions.
