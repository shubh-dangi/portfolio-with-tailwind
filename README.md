# Portfolio with Tailwind CSS

[Live website](https://shubh-dangi.github.io/portfolio-with-tailwind/) · [GitHub repository](https://github.com/shubh-dangi/portfolio-with-tailwind)

For Day 5 of my internship at CodeSprint Labs, I rebuilt [my original portfolio](https://github.com/shubh-dangi/semantic-html-portfolio) with Tailwind CSS. I kept the same layout, colours and JavaScript features.

## Preview

![Desktop layout in light mode](screenshots/day5-desktop.webp)

<details>
<summary>Mobile layout in dark mode</summary>

<img src="screenshots/day5-mobile.webp" alt="Mobile navigation and portfolio in dark mode" width="360">

</details>

## What I changed

- I used Tailwind classes in `index.html` to style each section.
- The skills use `grid grid-cols-1 sm:grid-cols-2`. They appear in one column on small phones and two columns from 640px.
- I set the `lg` breakpoint to 901px in `input.css` to match the original layout. The project cards switch to two columns at that width.
- The mobile menu closes when you select a link or press Escape. The theme button saves your choice in `localStorage`.

The contact form checks the name, email address and a minimum of 20 characters for the message. It shows errors below each field. This is a front-end demo and does not send messages.

## Run locally

Open `index.html` in a browser. The compiled Tailwind file, `output.css`, is included.

To edit the styles, install Node.js with npm and run these commands in the project folder.

```sh
npm ci
npm run build
```

Run `npm run build` again after changing Tailwind classes or the theme in `input.css`.

## Deployment

GitHub Pages serves the root folder of the `main` branch. I include the updated `output.css` when I push changes to the styles.
