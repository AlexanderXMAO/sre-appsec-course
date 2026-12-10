# Security Policy

## Scope of this repository

This repository contains **educational materials and lab examples** for SRE and AppSec self-study.

- Do **not** commit real secrets, production configs, private keys, or customer data.
- Lab scanning and attack simulations must run **only against systems you own**.
- Example credentials in docs (`labpass`, `change-me`) are placeholders.

## Reporting a vulnerability in the materials

If you find a dangerous instruction, accidental secret, or unsafe default in this repo:

1. Open a GitHub Issue (or contact the maintainer privately if a live secret was exposed).
2. If a secret was published, **rotate/revoke it immediately** — removing the file from a later commit is not enough if history is public.

## Maintainer checklist before going public

- Search history and working tree for `BEGIN OPENSSH`, `API_KEY`, `token`, `password=`
- Confirm `.gitignore` excludes `.env` and key files
- Confirm AppSec labs are clearly marked as self-lab only
