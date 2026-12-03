<div align="center">

#  Talk Emoji To Me 

**Build understanding with emoji presentations that everyone can understand at a glance**

more about it [here:](https://spin.atomicobject.com/reviewing-large-pull-requests-emoji)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent skill](https://img.shields.io/badge/agent%20skill-branch--explainer--deck-e8833a.svg)](skills/branch-explainer-deck/SKILL.md)
[![Works with Claude](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20claude.ai-1c2230.svg)](#-install)

<img src="docs/images/cover.png" alt="Cover slide of the example deck: a speaking head, a cool face and a teacher emoji above the title Talk emoji to me" width="720">

</div>

## What it does

Ask Claude to explain a branch and the `branch-explainer-deck` skill builds a short presentation:

- All slides are diagrams with fitting emojis with short word descriptions to add some context
- There is a hidden speaker notes for if you actually want the whole picture
- All of it is from the code or source material

<p align="center">
  <img src="docs/images/sample-the-problem.png" alt="Sample slide titled The problem: Fan A and Fan B both pick the same seat, both pay, and the seat is sold twice" width="720">
</p>

## Install

```bash
npx skills add ValNielson/talk-emoji-to-me
```

Or copy [`skills/branch-explainer-deck`](skills/branch-explainer-deck) into `~/.claude/skills/`. On claude.ai, zip that folder and upload it in your Skills settings.

## Use it

In a Claude session you can ask for the slides non directly by saying something like 
`Explain this branch to my team as slides` or use the skill directly with `/branch-explainer-deck`

The output is an working presentation in HTML format. If prompted for print it will print 1 slide per page. You can also have it be generated as an artifact which then can be downloaded as a slide deck. The world is your oyster. 

It has the following controls
- arrow keys to move around
- press N for speaker notes

## How it works

```text
📚 read the diff  →  📝 outline the story  →  🎨 draw 8–14 slides  →  🎁 hand you the file
```

If you are using it for code explanations it will only read the branch you are currently on. 

Every slide will have a diagram that is one of 5 shapes:
- a chain to show overall flow
- two-lane to compare and contrast
- converge to show where things come together
- split to show where things change
- hub to show blocks of data that is relevant but not related to each other directly

Colors:
- it will use orange for problems
- blue for good results 
- white/black (depending on light or dark mode) for neutral


## Make it yours
It's easy to make changes to this skill and make it more useful to your team.
- Colors and fonts: `references/style.md` and the CSS variables in `assets/deck-template.html`
- Emoji vocabulary: the list in `references/style.md`

## Examples

Download one of these and open it in a browser:

- [`how-it-works.html`](examples/how-it-works.html): the skill, explained in its own style
- [`seat-holds-sample.html`](examples/seat-holds-sample.html): a deck for a made-up ticketing branch

## Issues
If you run into a problem using this skill feel free to submit an issue and i'll get to it when I can!

## 📄 License

[MIT](LICENSE)
