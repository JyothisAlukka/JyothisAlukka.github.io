# A Jyothis Raphael Joseph | Java Software Engineer Portfolio

My personal portfolio website. It shows my projects, experience, skills and education as a short guided path: an intro screen, a home page, and a menu to move between pages.

**Live site:** https://jyothisalukka.github.io

## About me

Java Software Engineer in Bengaluru, India. I build backend services with Java, Spring Boot, REST APIs, JDBC and MySQL, with an added strength in data analysis and machine learning.

- GitHub: https://github.com/JyothisAlukka
- Email: jyothisalukka7@gmail.com

## What's on the site

- **Intro screen:** my name with a falling-code background and a "Get to know me" button.
- **Home:** a short introduction, key numbers and shortcuts to the other pages.
- **About, Experience, Projects, Skills, Education, Contact:** one page for each, reached from the menu bar. The back button works, and each page has its own link (for example `#projects`).
- **Projects:** ten projects, with filters for All, Backend and Data & ML.
- **Skills:** click a skill to see which projects used it.

## Featured projects

| Project | Stack |
| --- | --- |
| Banking Application | Java, JDBC, SQL, OOP |
| Employee and Department Management System | Java, JDBC, SQL, Collections Framework |
| CRM Backend (customers, leads, tasks) | Java 17, Spring Boot, Spring Security, JWT, Spring Data JPA, MySQL |
| Order Management Backend | Spring Boot, JPA/Hibernate, MySQL, JWT, JUnit, Docker |
| URL Shortener with Caching and Rate Limiting | Spring Boot, MySQL, Redis, Docker |
| [Index Tracker API](https://github.com/JyothisAlukka/index-tracker-api) | Python, FastAPI, PostgreSQL, Docker |
| AI Job Market Analysis (Analytic Net winner) | Python, Pandas, Power BI |
| [Stock Price Prediction (LSTM)](https://github.com/JyothisAlukka/Stock_prediction) | Python, TensorFlow, Plotly |
| Bias Detection in Toxicity Classification | Python, TensorFlow, NLP |
| [Data Analysis and Visualization (EDA)](https://github.com/JyothisAlukka/Data_analysis_project_1) | SQL Server, Python, Power BI |

## How it is built

The whole site is one static file, so there is nothing to install or build.

- Plain HTML, CSS and JavaScript in `index.html`
- Handwriting font (Caveat) embedded in the file; body text uses IBM Plex Sans from Google Fonts
- Three colors only: navy, white and gold
- Works on phones, and animations switch off for visitors who prefer reduced motion

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire website |
| `og-image.png` | Preview image shown when the link is shared (LinkedIn and others) |
| `README.md` | This file |

## Run it on your computer

Download the files and open `index.html` in a browser. The body font and diagrams need nothing else, but you need an internet connection for the Google Fonts link to load.

## Put it online with GitHub Pages

1. Create a public repository named `JyothisAlukka.github.io`.
2. Upload `index.html`, `og-image.png` and `README.md` to the top folder.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. Open `https://jyothisalukka.github.io` after a few minutes.

If the repository has a different name, the site address is `https://jyothisalukka.github.io/REPOSITORY-NAME/`. In that case, update the `og:image` and `og:url` lines near the top of `index.html`.

## Update the content

Everything is in `index.html`:

- **Text pages** (About, Experience, Education, Contact): search for `id="view-about"`, `id="view-experience"` and so on, and edit the text.
- **Projects:** edit the list that starts with `var P=[`. Each project has a title, description, tags and a small diagram. GitHub buttons are set in the `gl` list just below it.
- **Skills:** edit the list that starts with `var S=[`. The numbers after each skill are the projects that used it, and `w` means it is used in my daily work.
- **Link preview:** edit the `og:` lines at the top of the file, and replace `og-image.png` to change the thumbnail.

## Contact

Open to Java backend and software developer roles. Reach me at jyothisalukka7@gmail.com or on [LinkedIn](https://www.linkedin.com/in/a-jyothis-raphael-joseph).
