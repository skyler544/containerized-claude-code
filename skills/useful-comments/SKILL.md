---
name: useful-comments
description: Rules for code comments. Use it when you add or change a code comment, and to check the comments in a set of changes.
---

# Useful comments

## Rules

- Do not write a comment that repeats the code.
- Do not narrate changes in comments. Do not write a comment about the
  previous version of the code. Git keeps that history.
- Do not relitigate decisions with comments. Either the code does the right
  thing, or it doesn't.
- If you add a comment, stop and consider: is the structure inadequately
  communicating the requirements? If it is, change the structure. Then the
  comment is not necessary.

## Check a set of changes

1. Find each code comment that the changes add or move. A comment that stays
   at its location is not new.
2. Read the file as it is now. A comment that is not in the file now is gone.
   Do not check it. A file that does not exist now has no comments.
3. Ignore all code that is not a comment. Ignore Markdown and other prose
   files.
4. Apply each rule above to each new or moved comment.
5. For each bad comment, give the file, quote the comment and name the rule
   that it breaks.
