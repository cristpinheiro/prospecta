# prospecta

Scraper de leads via Google Maps com análise de qualidade de site. Útil pra prospecção em qualquer nicho local (contabilidade, advocacia, clínicas, etc.).

## O que faz

1. Busca no Google Maps por uma query (ex: `"contabilidade Curitiba"`).
2. Extrai nome, telefone, site, rating, endereço, categoria.
3. Analisa cada site e classifica em buckets de prioridade.
4. Salva CSV ordenado por prioridade.

## Buckets de prioridade

| Status | Quando |
|---|---|
| `SEM_SITE` (100) | sem site no Maps |
| `LINK_SOCIAL` (95) | usa Instagram/WhatsApp/Facebook ou template no-code (Wix gratuito, Lovable, business.site) |
| `DOMINIO_PARKADO` (92) | domínio à venda |
| `SITE_QUEBRADO` (90) | HTTP error, SSL, timeout |
| `SITE_RUIM` (50) | ≥2 issues (sem HTTPS, não responsivo, página pequena, layout antigo) |
| `SITE_OK` (10) | resto |

Maior prioridade = melhor lead pra abordar oferecendo desenvolvimento de site.

## Setup

```bash
pip install -r requirements.txt
playwright install chromium
```

## Uso

```bash
python prospecta.py "contabilidade Curitiba"
python prospecta.py "advocacia Porto Alegre" --max 300 --headless --min-rating 3.5
```

Flags:
- `--max N` — máximo de resultados (default 200)
- `--headless` — Chromium em background
- `--min-rating 3.5` — filtra por rating mínimo no Maps
- `--no-cache` — ignora cache local (TTL 30 dias em `.cache/`)

Saída: `leads_<query>.csv` ordenado por prioridade, com campos como `wa_numero` (WhatsApp pronto pra colar) e `ig_link` (perfil real quando disponível, busca por nome senão).
