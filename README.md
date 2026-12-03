# Santhosh Reddy Malgireddy · personal website

Live at <https://smalgireddy.github.io/about/>. Built with Jekyll (the Particle theme) and served by GitHub Pages.

## Updating the content

- Title, short bio, links: `_config.yml` (`user_title`, `user_description`, `blog_url`, ...)
- Experience: `_data/experience.yml` (newest first)
- Skills: `_data/skills.yml`
- Education and certification: `_data/education.yml`
- Earlier projects: `_includes/projects.html`

## Styles

The page uses `assets/css/main.css`. The Sass sources are in `src/styles/` and are compiled
with gulp (`gulpfile.js`). If you change a `.scss` file without running gulp, also add the
same rule to `assets/css/main.css`.
