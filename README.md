# My Portfolio

I rebuilt my portfolio using Tailwind CSS for Day 5 of my internship at CodeSprint Labs. I used JavaScript for the mobile menu, dark mode and contact form validation.

[Live website](https://shubh-dangi.github.io/portfolio-with-tailwind/)

## Video

[![Portfolio walkthrough showing the theme switch, mobile menu and form validation](screenshots/day5-preview.gif)](https://shubh-dangi.github.io/portfolio-with-tailwind/screenshots/day5-tour.webm)

[Watch the full video in 1080p](https://shubh-dangi.github.io/portfolio-with-tailwind/screenshots/day5-tour.webm)

## Laptop view

![My portfolio in light mode](screenshots/day5-desktop.webp)

## Mobile view

<img src="screenshots/day5-mobile.webp" alt="Mobile menu in dark mode" width="340">

## How I added Tailwind CSS

1. I opened the project folder in the terminal and installed Tailwind CSS and its CLI.

   ```sh
   npm install -D tailwindcss@4 @tailwindcss/cli@4
   ```

2. I created `input.css` and told Tailwind where to look for classes.

   ```css
   @import "tailwindcss" source(none);
   @source "./index.html";
   @source "./script.js";
   ```

3. I added this command under `scripts` in `package.json`.

   ```json
   {
     "build": "tailwindcss -i input.css -o output.css --minify"
   }
   ```

4. I ran `npm run build` to create `output.css` and linked it inside the `<head>` of `index.html`.

   ```html
   <link rel="stylesheet" href="output.css">
   ```

5. I added Tailwind classes directly to my HTML. For example, I used `grid grid-cols-1 gap-4 sm:grid-cols-2` to show my skills in one column on phones and two columns from 640px.

I run `npm run build` again whenever I change the classes.

## Commit history

[![Day 5 commit history](screenshots/day5-commits.png)](https://github.com/shubh-dangi/portfolio-with-tailwind/commits/main/)
