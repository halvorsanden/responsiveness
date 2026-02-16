# Responsiveness without breakpoints

Demo of the way from a breakpoint based responsive layout to one without breakpoints and using a third of the CSS for the layout.

## How to run

Open 1.html in the browser of your choice. Ther is no build or run. File 1–4 has identical HTML. Every example comes with a layout CSS file. The first two also have their own style CSS, while the last three share the same style CSS. The layout file is the most relevant, but the style is also interesting to see different unit use.

## Examples

1. Why px for breakpoints breaks …
2. … and what we do instead.
3. From percentages and breakpoints to rem.
4. Go-to Grid.
5. Grid and Flex nested together.

### Bonus material to check out

- Dynamic spacing.
- Scaling form elements.
- Using gap instead of margin.
- Clamp font sizing.
- Different viewport units.

### A point about breakpoints

The point is not to not have breakpoints, but to not use them as the main approach. Breakpoints are more something we nest inside a declaration to detail adjust something because we have to or to change complex layouts based on screen size.

## We stopped making interfaces for screen sizes 15 years ago.

- No standard screen sizes.
- Both user environment and settings are required.
- Interfaces are more than visuals on a screen.
- Mouse, keyboard, remote, touch, pen, voice, screen-less interaction.

We make one solution intended for all instead of dedicated solutions for individual cases.

### Requirement

Any page must work without breaking functionality or causing horizontal scroll at 100 % on a minimum 320 px wide screen and up to 400 % on a minimum 1280 px wide screen.

## Switching from micro managing layout

When we try to get an interface to look a specific way on a phone, and on a tablet and on desktop, we micro manage what the users should get.

We end up writing almost the same code several times to override itself: One set of CSS per screen size so that people can get our vision of the interface.

But this is prone to breaki and the amount and organisation of the code makes it hard to read, troubleshoot, iterate on and extend.

By switching layout focus from something that should look a certain way to something that should behave in flexible ways, based on user screen size and font size settings, we move from targetting screens etc. to use those properties as parameters for the behaviour.

## Pointers

- Predictability and readable frontend code starts with structured content.
- If rewriting: Look out for unnecessary divs/nesting, and if we can reduce the use of breakpoints.
- Work with parent elements and the total more than trying to control individual elements.
- Resizing browser window and scaling the font is an efficient way of doing good manual testing.
- Use what works best at any given time – different units, different techniques, even breakpoints.
- Having a couple of go-to techniques goes a long way. Like `flex: 1 0 {0}rem` and `grid-template-columns`.
