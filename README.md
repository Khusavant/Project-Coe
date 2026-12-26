# Project-Coe

A beginner HTML and CSS website about the Holi festival. It includes a festival overview, cultural history, a sample schedule, a gallery, and registration and contact form previews.

## Built with

HTML, CSS, and a little JavaScript. No build tools or package installation are required.

## Run locally

Open `index.html` in a modern browser. Use the navigation to explore the page and open the history and registration pages.

For a local server, install Python 3 and run this command from the project folder:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. On Windows, use `py -3 -m http.server 8000` if `python3` is unavailable. On macOS and Linux, `python3` is commonly available or can be installed through your system package manager.

## Forms

The forms demonstrate browser validation and show a confirmation message. They do not send messages, create accounts, or store personal information. A backend would be needed for real registrations and contact delivery.

## Check the pages

With Python 3 installed, run `python3 tests/check_site.py` on macOS or Linux, or `py -3 tests/check_site.py` on Windows. This checks local page links, image paths, and section links.

The site uses standard browser features on Windows, macOS, and Linux. The layout adapts to narrow screens. The local server is optional.

## Hosting

The static pages can be hosted on GitHub Pages. No live deployment is configured in this repository. Check image usage rights before publishing a public deployment.
