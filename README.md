# Web Designing and Hosting - Semester 1

Coursework repository for the Semester 1 **Web Designing and Hosting** subject:
HTML, CSS, responsive layout and static hosting exercises.

## Layout

```
.
├── README.md
├── LICENSE
├── .gitignore
├── assignments/     one folder per assignment
│   └── assignment-01/
│       ├── index.html
│       ├── style.css
│       └── README.md
└── assets/          shared images and fonts
```

Each assignment folder is self-contained: opening its `index.html` in a browser
shows the submitted work, with no build step.

## Conventions

- One folder per assignment, numbered `assignment-01`, `assignment-02`, ...
- `index.html` is the entry page of every assignment.
- CSS in `style.css` next to the page that uses it.
- No frameworks unless the assignment requires one.
- Images optimised and kept under 300 KB where possible.

## Running

Open the assignment's `index.html` directly, or serve the repository:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/assignments/assignment-01/`.

## Licence

MIT. See [LICENSE](LICENSE).
