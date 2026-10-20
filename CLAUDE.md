# Kaiju

Mechanical design of Kaiju, the zUrp Astronomics all-in-one alt-az astro head. This repository holds
mechanics only: no board, firmware or software, so there is nothing to build or test. Apart from
`9_Assets/` (product sheet, poster, product-page manual), its folders hold only their `README.md` for
now.

## Conventions

- Public documentation is shared between the project and the organisation, as decided on 2026-10-20.
  The project writes the content of the root `README.md`, in French then in English, and of
  `9_Assets/` (product sheet, manual, images). Their form follows the organisation's standard, § 2
  and § 7 of https://github.com/zUrp-Astronomics/.github/blob/main/readme-kit/README.md, and the
  website's architect reviews it before publication.
- The header and footer blocks of the root `README.md` belong to the organisation: the project
  neither writes nor modifies them.
- `LICENSE`, `LICENSE-HARDWARE` and `.github/workflows/zurp-site.yml` remain organisation files: a
  project ticket does not touch them.
- The `0_` to `9_` folder tree and the naming of board files are defined once, by the organisation, in
  § 5 of the kit: https://github.com/zUrp-Astronomics/.github/blob/main/readme-kit/README.md — follow
  it, do not restate it here.
- Kaiju's electronics live in the Unicorn repository (https://github.com/zUrp-Astronomics/Unicorn),
  not here: no board files in this repository, and `0_Datasheets/` only takes datasheets of mechanical
  components and purchased modules.
- What each folder takes is said in its own `README.md`.

## Doc

The product-page manual lives in `9_Assets/manual/`, under the fixed tab file names set by § 7 of the
organisation's standard. `7_Docs/` holds the mechanical design notes. The root `README.md` stays the
entry point.
