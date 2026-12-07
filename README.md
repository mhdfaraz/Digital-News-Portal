# Daybreak: Digital News Portal

A clean, fast, single-page news website built with plain HTML, CSS and JavaScript. No frameworks, no build step, no dependencies.

**Live site:** `https://<mhdfaraz>.github.io/<Digital-News_portal>/`

## Features

- Breaking-news ticker
- Lead story with a "Most read" sidebar
- Latest stories grid
- Category filters (World, Tech, Business, Science, Culture)
- Live search across titles and summaries
- Newsletter signup form
- Responsive layout for phones, tablets and desktops
- Automatic dark mode
- Keyboard-friendly, with visible focus states and reduced-motion support

## Project structure

```
.
├── index.html   # the entire site (HTML, CSS and JavaScript)
└── README.md
```

## Run it locally

Download or clone the repository, then open `index.html` in any browser. No server is needed.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

## Edit the content

All stories live in the `stories` list at the top of the `<script>` section in `index.html`:

```js
{
  title: "Your headline",
  cat: "World",          // World | Tech | Business | Science | Culture
  time: "2 hours ago",
  read: "5 min",
  image: "",             // e.g. "images/story1.jpg" (leave empty for a colour block)
  link: "#",             // page or URL the story opens
  summary: "A short description of the story."
}
```

The first story in the list becomes the lead story. The second appears in the ticker.

To add your own photos, create an `images/` folder, add your files, and point each story's `image` to its path.

## Customize the look

Colors and fonts are set as variables at the top of the `<style>` section:

```css
:root {
  --accent: #2347e8;   /* main brand color */
  --live: #ffb703;     /* "Live" badge */
  /* ... */
}
```

Dark-mode colors are in the `prefers-color-scheme: dark` block directly below. To rename the site, search for "Daybreak" in `index.html`.

## Deploy with GitHub Pages

1. Push the files to a public repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the **main** branch and the **/ (root)** folder, then click **Save**.
5. After a minute or two, your site is live at the URL shown on that page.

## Notes

- The newsletter form shows a confirmation message only and does not send data anywhere. Connect it to a service such as Mailchimp or Formspree to collect real signups.
- Fonts (Newsreader and Instrument Sans) load from Google Fonts. The site falls back to system fonts if they are unavailable.

## License

Free to use and modify for your own project. Add a license file if you plan to share it publicly.
