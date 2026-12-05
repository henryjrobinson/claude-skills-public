---
name: criteria-mockup
description: >
  Before building or changing a screen, make one self-contained HTML page that shows the
  acceptance criteria on the left and a clickable mockup of the planned screen on the right.
  Numbered pins on the mockup link to comment boxes. The user comments on the design, pastes
  the comments back, and only then does the build start. Use for any UI build or redesign,
  when the user says "mockup", "show me what you're thinking", "criteria next to the design",
  "/criteria-mockup", or when a written spec alone would leave the user unable to picture
  the result.
---

# criteria-mockup

## What this skill is for

A written spec for a screen can pass every test and still produce a screen the user dislikes. The reason is simple: people judge a screen by looking at it, not by reading a list of rules. This skill puts both in front of the user at the same time. The acceptance criteria say what the screen must do. The mockup shows what it will look like. The user reacts to the picture, and the reaction changes the criteria before any code is written.

The page replaces a long question-and-answer spec review. The user comments on what they see, which is faster and catches more than answering questions about a design they have to imagine.

## Terms used in this skill

- **Acceptance criteria** are the numbered rules a finished screen must meet.
- **A mockup** is a drawing of the screen, built here as working HTML with example data.
- **A pin** is a small lettered circle placed on one area of the mockup. Each pin links to one comment box.
- **Provenance** is where a criterion came from: the user, the existing product, or Claude.
- **A container query** is a CSS rule that reacts to the width of a box, not the browser window. The template uses it so a phone layout can show inside a laptop window.

## The workflow

1. **Read the real screen first.** Open the current code for the screen, or the closest one. Note the section names, the buttons, the data each section shows, and the app's color and spacing tokens. The mockup must look like the real app, or the user will comment on the wrong things.

2. **Draft the user story and criteria from the conversation.** Write one user story in the user's own words. Then write numbered criteria. Tag every criterion with its provenance:
   - **you said**: the user stated it.
   - **inferred**: it keeps what the product does today.
   - **my lean**: a design choice Claude made that the user has not approved.
   Be strict here. Every choice the user did not state is "my lean", even if it seems obvious. The tags show the user exactly where to look.

3. **Add "How we check it works".** List the tests. Include one check only the user can run, such as: "You open the screen cold and say what needs you within five seconds." Tests prove the screen meets its spec. Only the user can say whether the spec was right.

4. **Build the mockup.** Copy `assets/template.html` to the project's working folder and edit it:
   - Replace the color tokens with the app's own.
   - Replace the example screen with the planned screen. Make tabs, folds and links clickable.
   - Use realistic example data: plausible names, counts and timings for a normal day. Label it "Example data, not live" on the page. Never paste real personal or customer data into the mockup.
   - Add one pin per design decision worth a comment. Put pins on sections inside the heading, so they never cover text. Put pins on whole blocks at the block's left edge.
   - Add one comment box per pin in the `COMMENTS` list. Each box asks one pointed question about its area, not "any thoughts?".
   - Link each "my lean" criterion to its pin, so the user can jump from rule to picture.

5. **Check the page yourself before showing it.** Take headless screenshots at laptop width and check that nothing overlaps or clips. Check the mockup's phone mode by setting the frame width to 390px in a copy of the file. A headless browser often refuses a window narrower than about 500px, so a phone-width window screenshot can look broken when the page is fine. Test the frame, not the window.

6. **Open it for the user.** Open it in a new browser window. Tell them in a few lines which choices are yours to judge (the "my lean" items) and any weak spots you found yourself, such as a tab bar that scrolls off-screen on a phone.

7. **Take the comments and update.** The user presses "Copy all comments" and pastes them back. Change the criteria and the mockup to match. Re-tag any "my lean" item the user approved as "you said". If the comments change the design a lot, show the page again. If not, start the build.

8. **Build from the page.** The final criteria on the page are the spec. The mockup is the visual target. Keep the page next to the code and check the built screen against both.

## Rules

- **One page, self-contained.** No external scripts, fonts or images. It must open from a local file.
- **Flat colors only.** No gradients.
- **A specific page title and its own favicon**, so the user can find the window among many.
- **Comments autosave in the browser**, and the page offers Download if the clipboard is blocked.
- **The mockup is not the product.** Do not copy mockup HTML into the app. Build the real screen with the app's own components.
- **Do not add pins for things nobody will argue about.** Too many pins teach the user to skip them. Five to ten is a good range.

## When not to use it

- A change with no visible screen, such as an API, a background job or a data migration. Use plain criteria.
- A one-line visual fix, such as a color or a label. Show a screenshot instead.
