# TaxLens India

TaxLens India is a document research and review tool for Indian tax law. It searches the Income-tax Acts, CBDT circulars, and GST notifications, then checks each answer's citations against the retrieved sources.

- Ask questions about the public corpus or calculate tax for FY 2025–26.
- Review uploaded documents for findings tied to the source material.
- Mask Indian identifiers such as PAN, Aadhaar, and GSTIN before client text is indexed or sent to a language model.
- Manage users and documents in separate workspaces with audit logs.

## Run locally

Install Docker Desktop, then clone the repository and copy the example settings in PowerShell.

```powershell
git clone https://github.com/Devanshupardeshi/TaxLens-India.git
Set-Location TaxLens-India
Copy-Item .env.example .env
```

For hosted retrieval and answers, set `PINECONE_API_KEY` and a model provider key in `.env` before starting the stack.

```powershell
docker compose up -d --build
docker compose exec api python -m scripts.create_user --email you@example.com --admin
```

Open the [local API documentation](http://localhost:8000/docs) to try the endpoints. The [local setup guide](docs/03-local-setup.md) covers corpus indexing, provider configuration, and running outside Docker.

With Python 3.12 and `uv`, run `uv sync` followed by `uv run pytest` for the tests.

## Documentation

- [Architecture and project structure](docs/README.md)
- [API endpoints](docs/05-api-reference.md)
- [Evaluation suite](docs/06-evaluation.md)
- [Data handling and security](docs/07-security-compliance.md)
- [Deployment setup](docs/08-deployment-cicd.md)

Outputs are for research and document review. Consult a qualified professional for tax or legal advice.

## License

```text
MIT License

Copyright (c) 2026 Sam15b

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
