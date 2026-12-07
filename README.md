# Resume

Two targeted LaTeX resume variants with shared formatting and independently tailored content:

- **Software Engineering:** graduate software engineering, frontend, backend, full-stack and application development roles.
- **Information Technology:** graduate IT, IT support, technical support, application support and IT officer roles.

Both use a single-column, one-page A4 design. Typography, margins, spacing and reusable commands are defined in `resume.sty`.

## Public files

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── software-engineering.tex
├── information-technology.tex
└── resume.sty
```

## Build

Install a LaTeX distribution such as TeX Live or MiKTeX with pdfLaTeX, `latexmk`, Perl and the packages required by `resume.sty`.

Run from the repository root:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error software-engineering.tex
latexmk -pdf -interaction=nonstopmode -halt-on-error information-technology.tex
```

The PDFs are generated alongside the sources. Generated PDFs and LaTeX build artefacts are excluded from version control.

## Optional local contact details

Both resumes compile without private configuration, displaying the name, LinkedIn and GitHub links. An optional local `contact.tex` file can define `\resumePhone` and `\resumeEmail` using `\newcommand` to include private contact details and an email hyperlink.

`contact.tex` is ignored by Git and must never be committed or published. PDFs containing private contact details must remain local.

## Commit convention

Use Conventional Commits: `<type>(<scope>): <description>`, with a concise, lowercase imperative description. Supported types are `feat`, `fix`, `refactor`, `docs`, `style`, `chore` and `build`.

Example: `docs(repo): document resume build instructions`.

## Template attribution

Formatting is adapted from [Jake's Resume by Jake Gutierrez](https://github.com/jakegut/resume), based on [Sourabh Bajaj's resume template](https://github.com/sb2nov/resume).

## Licence

LaTeX template and formatting code are licensed under MIT. Upstream authors retain their respective copyright: Jake Gutierrez (2020) and Sourabh Bajaj (2015). Original personal resume content is not licensed under MIT and remains all rights reserved. See [LICENSE](LICENSE) for the complete terms and scope.
