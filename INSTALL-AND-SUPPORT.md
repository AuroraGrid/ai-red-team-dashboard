# Authorized local evaluation — dependency and support boundaries

This repository is a public reference CLI/dashboard for authorized AI evaluation. It is not a certification or guarantee of security. The source imports OpenAI and PyRIT and can contact a configured model provider. Do not run it against a real account, model, third-party system or customer record without explicit scope, credential handling and expenditure authorization.

## Dependency reproducibility

The repository currently declares only `openai>=1.0.0` and unversioned `pyrit` in requirements.txt; no Python lockfile or declared Python minimum is present. Therefore dependency resolution is not reproducibly pinned. Do not install into a production or shared environment. A fully reviewed, approved dependency lock and supported Python version are required before runtime acceptance. Do not claim installation or provider compatibility from this guide.

## Safe source-only check

In an isolated checkout with existing Python, syntax-check without importing or executing the CLI:

```sh
python -c "import ast,pathlib; ast.parse(pathlib.Path('master_dashboard.py').read_text(encoding='utf-8'))"
```

This exact source was independently parsed successfully without executing imports, provider calls or model prompts. No runtime suite, endpoint, authorization, spend limit or repeatability was established. Environment configuration names remain examples only; never copy credentials into source, reports or screenshots. Do not test actual keys or reactive integrations from documentation.

Security reporting and safe disclosure are governed by SECURITY.md; use the current authorized owner contact and sanitized reproduction only. Historical contact/pricing references are not current commercial terms. Public Vercel deployment is a separate release gate; no automatic build or publication is authorized.
