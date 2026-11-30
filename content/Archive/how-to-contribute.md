---
title: how to contribute
publish: true
---

this site is built from the markdown files in the `content` folder. open that folder as a vault in obsidian to edit.

## adding a student submission

1. make a new note in `submissions/`
2. insert the template from `templates/submission`
3. fill in the title, author, date, and tags
4. paste in the work. images go in the same folder and get embedded with `![[image.png]]`
5. confirm the student has agreed to have it posted publicly, and under what name
6. set `publish: true` when it's ready

## adding a newsletter issue

1. make a new note in `newsletter/`, named by date
2. insert the template from `templates/newsletter-issue`
3. set `publish: true` when it's ready

## what stays private

- anything without `publish: true` in its properties never leaves the repo's build
- images and files only go out if a published page uses them
- the `templates` and `private` folders are never published

one caveat: if the github repo itself is public, people can still read unpublished files there. keep the repo private, or keep sensitive drafts out of it.

## publishing

run `npx quartz sync` from the project folder. github rebuilds the site in a minute or two.
