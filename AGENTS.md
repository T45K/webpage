# Project instructions

- This is a Hugo website. Make content and source changes in the relevant source files; `public/` is generated output and must not be edited directly.
- `themes/hugo-coder` and `public` are Git submodules. Treat their contents as separate repositories and preserve their submodule configuration.
- After changing files, validate the site with `hugo server -D`.
- Before pushing, run `hugo`, then commit and push any generated changes in the `public` submodule. Push the updated submodule reference with the main repository as needed.
- The production site is <https://t45k.github.io>.
