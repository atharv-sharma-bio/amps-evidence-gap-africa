# Problem log

Every problem I hit, the cause, and the fix. This is evidence for CREST criteria 3.3 and 4.4.

| Date | Problem | Root cause | Fix | What I would do differently |
| --- | --- | --- | --- | --- |
| 2026-12-31 | SyntaxError when I typed a text string on its own line | A string of letters is not code unless it is inside a function call | Put the string inside the function call with quotation marks | Read the line from the left and ask what Python is being told to do |
| 2026-12-31 | AttributeError: NoneType object has no attribute | I typed a zero instead of a letter O in the data, so the function returned nothing (None) and the next line tried to use it | Corrected the typo, then learned to check for None before using a result | Check every input for typing mistakes, and test on a small example first |
