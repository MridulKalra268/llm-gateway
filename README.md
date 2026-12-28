# LLM Gateway

An API that sits between your app and LLM providers to save time and money.

- **Routing:** scores each question from 1 to 10 and sends easy ones to a cheaper model
- **Caching:** reuses an earlier answer when a similar question comes in
- **Fallback:** tries a lower-tier model if the first one fails
- **Budget:** moves a user to the cheapest tier once their daily limit is reached
- **Your own keys:** each user adds their own provider keys, stored encrypted

Works with Groq, OpenAI, Gemini, Anthropic and Together AI. Built with FastAPI, Redis, PostgreSQL and ONNX Runtime.

## Run it

You need Docker.

```bash
cp .env.example .env
```

Generate an encryption key and put it in `.env` as `ENCRYPTION_KEY`:

```bash
pip install cryptography
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Keep this key the same later on, or saved provider keys can't be read.

```bash
docker compose up --build
```

Open http://localhost:8000 for the dashboard, or http://localhost:8000/docs for the API docs.

## Use it

1. Register with `POST /v1/auth/register`. You get a gateway key, shown only once.
2. Send that key as the `X-Gateway-Key` header from then on.
3. Add a provider key with `POST /v1/providers/add`.
4. Pick a model for each tier with `PUT /v1/tiers/config`.
5. Ask something:

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -H "X-Gateway-Key: YOUR_GATEWAY_KEY" \
  -d '{"query": "What is a binary search tree?"}'
```

Usage and cost are at `GET /analytics`, and app and Redis status at `GET /health`.

## Test

With the app running:

```bash
GROQ_API_KEY=your_key python test_e2e.py
```

## Credits

Based on [LLM_GATEWAY](https://github.com/Akhilesh0605/LLM_GATEWAY) by Akhilesh Kovelakuntla, who designed and built the gateway.

Changed here:

- `/health` now pings Redis and reports `redis_connected`
- Cache hits report their real response time instead of 0
- Daily budget keys in Redis expire after two days
- `label_corpus.py` reads its API key only from the environment
- Shorter README

## License

[MIT](LICENSE)
