# Mystery Museum — Website Project

## About
Mystery Museum is a responsive educational website for exploring historical mysteries, unusual objects and unexplained reports. It uses a dark charcoal and antique-gold visual theme, matching the polished editorial style of the earlier Explore the World project.

## Pages
- `index.html` — Homepage and featured sections
- `mysteries.html` — Searchable/filterable mystery archive
- `mystery.html?id=...` — Detailed story page generated from the JSON data
- `collection.html` — Collection gallery
- `quiz.html` — Ten-question multiple-choice quiz with feedback, score and restart
- `about.html` — Project purpose and explanation of evidence labels
- `contact.html` — Contact form demo (opens the visitor's email app)

## Easy content updates
Open `data/mysteries.json` in VS Code. Each mystery is one object with an `id`, `title`, `summary`, `overview`, `evidence`, `statusText`, `facts`, `image` and other fields. Copy an existing object to add a new mystery; change its `id` to a unique value. Update the status when reliable new evidence changes the current understanding. The archive and detail pages read from this JSON file automatically.

Keep the JSON syntax valid: use double quotes around keys and text, commas between fields/objects, and do not leave a comma after the final item. The `id` should use lowercase letters and hyphens.

## Run on your computer
1. Extract the ZIP file.
2. Open the `Mystery_Museum_Website` folder in Visual Studio Code.
3. Install/use the **Live Server** extension.
4. Right-click `index.html` and choose **Open with Live Server**.
5. Test all navigation links, quiz answers, search/filter and contact form.

Important: The mystery data is loaded using `fetch()`, so use Live Server rather than double-clicking the HTML file.

## Upload / publish
Upload the contents of this folder to your hosting provider, or put the files in the root of a GitHub repository and enable GitHub Pages. Keep the folder structure unchanged.

## Contact form note
The contact form currently validates the fields and prepares an email using the visitor's default email application. It does not store or deliver messages to a website inbox by itself. Before a public launch, connect a form service or backend and replace the demo email address in `js/app.js`.

## Future admin dashboard
This first version intentionally keeps updates simple: edit `data/mysteries.json` and upload the changed file. A secure admin dashboard (add/edit/delete mysteries and quiz questions without editing JSON) can be added in a later version using a database and authenticated admin login. Do not put admin passwords or secret API keys in front-end files.

## Notes
- The site is beginner-friendly and uses HTML, CSS, JavaScript and JSON only.
- Photos and Google Fonts are loaded from the internet; an internet connection is needed for those external assets.
- Check facts and update references from reliable sources before publishing. The starter text is educational copy, not a substitute for source citations.
- Add your name, roll number and class details if your assignment requires them.
Website deployed successfully using GitHub Pages.
Explore mysteries, solve puzzles, and test your knowledge through interactive quizzes.
Project includes a gallery, mystery stories, and interactive quizzes.
## Technologies Used

HTML, CSS, and JavaScript.
## Deployment
## How to Use

1. Open the Mystery Museum homepage.
2. Explore the mystery collections.
3. Read interesting mystery stories.
4. Attempt the interactive quiz.
5. Explore the different sections of the website.
This website is hosted using GitHub Pages.
## Project Purpose

Created as a university project to explore web development and interactive learning.
## Status

The Mystery Museum website is live and accessible through GitHub Pages.
## Website Pages

- Home
- About
- Mystery Collection
- Gallery
- Quiz
- Contact
## Future Improvements

- Add more mystery stories.
- Expand the quiz questions.
- Improve the gallery experience.
- Enhance mobile responsiveness.
- ## Future Improvements

- Add more mystery stories.
- Expand the quiz questions.
- Improve the gallery experience.
- Enhance mobile responsiveness.
## Project Features
## Project Purpose

This project was created as part of the AICT university assignment.
It provides an interactive Mystery Museum experience for visitors.
## User Experience

The website is designed with simple navigation and an easy-to-use interface.
Visitors can explore museum content and enjoy interactive features.
The website includes interactive pages, mystery collections, image galleries, and quizzes.
## Technologies Used

- HTML
- CSS
- JavaScript
- 
## Future Improvements

- Add more museum exhibits.
- Improve website animations.
- Add more interactive quizzes.
## Acknowledgement

This project was developed for a university assignment.
Thanks to everyone who supported and guided this project.
