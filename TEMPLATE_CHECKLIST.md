# New vendor pack checklist

This repo is the **template** for s8sskills vendor packs. Follow the steps,
then **delete this file** — a finished vendor repo should not contain it.

## 1. Instantiate

```sh
gh repo create s8sskills/<vendor-id> --template s8sskills/vendor-template --public --clone
cd <vendor-id>
```

`<vendor-id>` is the lowercase install id (`gcp`, `fastly`, `keda`, …) — it
becomes `npx skills add s8sskills/<vendor-id>`.

Set the repo metadata to match the other packs:

```sh
gh repo edit s8sskills/<vendor-id> --description "<Vendor> serverless skills for AI coding agents — npx skills add s8sskills/<vendor-id>" --homepage "https://s8sskills.com"
```

## 2. Fill in the README

`README.md` uses two placeholders. Replace them everywhere
(`__VENDOR_ID__` → e.g. `fastly`, `__VENDOR_NAME__` → e.g. `Fastly`):

```sh
sed -i.bak 's/__VENDOR_ID__/fastly/g; s/__VENDOR_NAME__/Fastly/g' README.md && rm README.md.bak
```

Then rewrite the intro line, the skills table, the layout block, and the
contributing ideas for this vendor.

## 3. Write the skills

Copy `docs/SKILL-TEMPLATE.md` to `skills/<skill-name>/SKILL.md` for each skill
and follow the house rules documented inside it. Every pack starts with at
least:

- a **setup** skill (CLI install, auth, verification) that the others depend on
- a **deploy** (or equivalent core-task) skill

Validate locally before pushing — this is exactly what CI runs:

```sh
pip install pyyaml && python scripts/validate_skills.py
```

## 4. First push

The very first scaffolding commit may go straight to `main`; everything after
that goes through PRs.

```sh
git add -A && git commit -m "Scaffold the <Vendor> serverless skills pack" && git push
```

Check that the **Validate Skills & Security Scan** action is green.

## 5. Add the vendor to the catalog

In the [site repo](https://github.com/s8sskills/site), add a
`[[params.providers]]` entry to `hugo.toml` (id, name, blurb, accent color,
and the `skills` list) with `status = "available"` — via PR. Pick an accent
with enough contrast on the light theme (no near-whites; see the Vercel
`#171717` precedent).

## 6. Delete this file

```sh
git rm TEMPLATE_CHECKLIST.md && git commit -m "Remove template checklist" && git push
```
