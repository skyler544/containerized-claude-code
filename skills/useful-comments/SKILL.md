---
name: useful-comments
description: Rules for code comments. Use it when you add or change a code comment, and to check the comments in a set of changes.
---

# Useful comments

## Rules

Every comment is suspect until proven useful. A comment always invites an
argument about its meaning, while code just does what it does.

1. Do not write a comment that repeats the code.
2. Do not narrate changes in comments. Do not write a comment about the
   previous version of the code. Git keeps that history.
3. Do not relitigate decisions with comments. Either the code does the right
   thing, or it doesn't.
4. Do not write a comment that a structural change can replace. Before you keep a
   comment, try to put its information into the code: rename a symbol, parameter or
   request field, change a type, extract or split a function, or move code. If one
   of these can carry the information, make the change and delete the comment.

## Check a set of changes

1. Find each code comment that the changes add or move. A comment that stays
   at its location is not new.
2. Read the file as it is now. A comment that is not in the file now is gone.
   Do not check it. A file that does not exist now has no comments.
3. Apply each rule above to each new or moved comment.
4. Remove each bad comment and/or refactor the code according to rule 4.
5. If any comments are still left, apply the skill a second time and judge the
   leftover comments more critically.
