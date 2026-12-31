---
name: frontend-sense
description: Guides UI and UX decisions before and during frontend work toward clean, comfortable screens with one crafted detail, avoiding generic AI-generated patterns in layout, copy, color, and interaction. Use when designing, building, or restructuring a page, form, table, dashboard, or user flow.
---

# Frontend Sense

Aim for **comfort first, then one crafted detail**. The screen should be easy to read and scroll before it is impressive. Design from the user's task, not from a template, and remove everything that does not help that task.

Read `references/taste.md` for the owner's examples when choosing a visual direction.

Use this skill before and while building. Use `cheap-ui-audit` afterward for spacing, radius, typography, and color fixes.

## When to Use

- Building or restructuring a page, form, table, dashboard, or flow
- Turning a backend feature into a usable screen
- When a UI works but feels like it could belong to any product

## Before Writing Markup

Write these five answers in at most five lines:

1. **User and moment:** Who opens this screen, and what just happened before it?
2. **Main job:** Which single task must be easiest?
3. **Decision data:** Which values does the user need to decide, and in what order?
4. **Frequency:** Is it used 50 times a day or once a month? Frequent work needs density and keyboard speed; rare work needs guidance.
5. **Existing pattern:** Which screen in this product already solves something similar? Reuse it unless there is a reason not to.

## Choose the Mode

Pick one mode per screen and state it before building. Do not mix them.

| | Work screen | Showcase screen |
| :--- | :--- | :--- |
| **Examples** | ERP, warehouse, admin, settings, checkout | Portfolio, landing page, icon library, product story |
| **Success** | The user finishes quickly and correctly | The user explores and remembers it |
| **Motion** | Feedback and state changes only | One interactive centerpiece, plus smooth hover responses; provide pause for autoplay |
| **Surprise** | None; behave like the rest of the product | Welcome, if content stays readable and reachable |

## Taste Rules

### Clean base (every screen)

- **Quiet surface:** Use a white or near-white background, or its dark-mode equivalent, with near-black text. Separate regions with space first, a soft tint second, and a hairline last.
- **Two-tone text:** Put the name in the strong color and its context in gray on the same line, such as **Orderhub** Menu management. Prefer this over a second line, a badge, or a smaller size.
- **Color lives in small objects:** Put color in icons, one chart highlight, a status, or the primary action. Keep text, borders, and large surfaces neutral.
- **Rows without boxes, for records people read:** A list is an aligned icon, name, context, and right-aligned value with generous row height. Do not draw a card around each row. This does not apply to things people choose by appearance.
- **Compose the frame first:** Settle the sidebar, content width, and gaps between regions before styling what is inside. Use one radius scale and one spacing scale.
- **Comfortable reading:** Keep body text between 45 and 75 characters per line, and leave clearly more space between groups than within them.

### Showcase composition

Clean is the base, not the result. A tidy page that looks the same from top to bottom is unfinished.

- **Show what people choose by appearance:** Themes, templates, products, photos, and icons need real previews, large enough to compare. A text list of visual products is a failure, even when it is tidy.
- **Give one section the lead:** Make the strongest proof of the product clearly larger or more immersive than the rest.
- **Vary the rhythm:** Do not use the same layout for more than two sections in a row, such as a title on the left with rows on the right.
- **Use empty space on purpose:** Space should frame something. A half-empty column beside a long list is leftover space.

### Next-level detail (one per page)

Add one detail that belongs to this product or person. It must come from the content, still make sense when static, and never slow down the main task. Enlarged logo shapes and background decoration do not count.

Connect the detail to the real product. For example, a name typed by the visitor should appear on the actual invitation preview, not only in a sample message.

- **Showcase screen:** real content the visitor can play with, an object placed inside the headline, a hand-drawn note, or an illustration that tells a true story.
- **Work screen:** a precise detail instead of a decorative one, such as live counts in the sidebar, a tree line that shows nesting, or one highlighted range in a chart.

If the clean base is not finished, do not add the detail yet.

## UX Rules

- **Start with the work:** Open on the list, form, or result the user came for, not on a welcome banner or summary cards.
- **Show a metric only if it changes an action:** A number without a comparison, a period, or a next step is decoration.
- **Use a table for comparable records:** Do not turn rows into cards on desktop. Align numbers right and keep the identifying column visible.
- **Keep context:** Edit simple values in place or in a side panel. Reserve modals for short, blocking decisions.
- **Name the action and object:** Write `Save product` or `Reject import`, not `Submit` or `Continue`.
- **Explain errors where they happen:** State what is wrong and how to fix it, next to the field or row. Keep everything the user typed.
- **Match friction to consequence:** Offer Undo for reversible actions. Confirm only destructive or financial ones, and name what will be affected.
- **Keep filters, sorting, and page in the URL** so refresh, Back, and sharing work.

## AI Slop to Reject

| Pattern | Do this instead |
| :--- | :--- |
| Four stat cards on top of every page | Start with the main task; add a metric only when it drives an action |
| A separate bordered, rounded card for every option in a list | One container with dividers, and a radio or check for the selected row |
| Colored text or borders that differ per item | Gray text; if items need identity, color only their icons |
| A glowing gradient border on the selected item | A check plus a subtle background change |
| Three lines of text per option | A name plus the one fact that separates it from the others |
| Three equal feature cards with icons | Rank the content and give the important item more space |
| Purple-blue gradient, glow, or glass by default | Use the product's own tokens and one meaningful accent |
| Mixed icon styles, or icons beside headings and body text | Icons are welcome in navigation and list rows; keep one family, size, and stroke |
| Subtitle that repeats the title | Delete it |
| Copy such as "Seamlessly manage your workflow" | State the concrete object, value, or action |
| A badge for every value | Use plain text; reserve badges for a status that needs attention |
| Invented charts, testimonials, or data | Use real data, or label it clearly as sample data |
| Every section fades or slides in | Animate only to explain a state or location change |

## Finish Check

When improving an existing showcase page, first compare before and after screenshots side by side. Name the biggest visible change in one sentence. If it is only alignment, borders, or spacing, the redesign is not done; if the page was already good, say so instead of adding decoration.

1. Name the main job after looking at the screen for five seconds. If that is hard, fix the hierarchy.
2. Remove one element at a time. If the task is still clear without it, leave it out.
3. Test with realistic content: long names, zero rows, many rows, an error, and slow loading.
4. Complete the main task with the keyboard, then at a 375px width.

## Red Flags

- Choosing components before naming the user's main job
- Making an unusual layout only to look different
- Copying a landing-page style into an internal tool
- Describing a visual product in words where a preview should be
- Covering part of a preview, date, or label with another element
- Declaring a UI finished without looking at it rendered

## Gotchas

- A reference is a direction, not a specification. Do not copy its layout, illustrations, or flaws such as text that is too faint to read.
- Distinctive does not mean decorative. Internal tools often feel best when they are quiet, dense, and fast.
- The project's design system wins over this skill when they conflict; report the conflict instead of silently overriding it.
