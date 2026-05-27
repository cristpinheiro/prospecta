# CLAUDE.md

Contexto pro Claude trabalhar nesse repo.

## O que faz

Scraper de contabilidades no Google Maps + análise de qualidade do site, gera CSV de leads ranqueados por prioridade. Uso pessoal (freelance — vendo desenvolvimento de site para escritórios com presença digital fraca).

## Stack

- Playwright async (Chromium) — scrape do Maps
- requests + cloudscraper (fallback Cloudflare) — análise dos sites
- ThreadPoolExecutor — análise em paralelo

## Setup

```bash
pip install -r requirements.txt
playwright install chromium
```

## Comandos

```bash
python prospecta.py "contabilidade <cidade>" --headless --no-cache
```

Flags: `--max N` (default 200), `--min-rating 3.5`, `--headless`, `--no-cache`.

## Buckets de prioridade (lead.status)

| status | prioridade | quando |
|---|---|---|
| SEM_SITE | 100 | sem campo site no Maps |
| LINK_SOCIAL | 95 | site é IG/WA/FB/Linktree, ou template no-code (Wix gratuito, Lovable, business.site, vitrinevirtual) |
| DOMINIO_PARKADO | 92 | HTML contém frases de domínio à venda |
| SITE_QUEBRADO | 90 | HTTP ≥400, SSL/Connection/Timeout error |
| SITE_RUIM | 50 | ≥2 issues (sem HTTPS, não responsivo, página pequena, layout antigo, ano <2020) |
| SITE_OK | 10 | resto |

## Convenções importantes

- **`urlparse(url).netloc` + `lstrip("www.")` é bug** — usa `if host.startswith("www."): host = host[4:]`. lstrip remove qualquer combinação de chars (`wa.me` virou `a.me`).
- **Copyright dinâmico filtrado**: `extract_copyright_year` ignora ano corrente porque `new Date().getFullYear()` gera falso positivo de "site novo".
- **Fallback HTTP em 3 etapas**: Chrome UA → Googlebot UA → cloudscraper. Cloudflare bloqueia muito sem isso.
- **Dedup por 3 chaves**: nome OR (telefone+site) OR (telefone+endereço). A última pega leads sem site mas mesma empresa com nomes diferentes no Maps.
- **Cache em `.cache/<slug>.json`** com TTL 30 dias. `wa_numero` e `ig_link` são sempre recalculados (não vêm do cache).
- **Rating e reviews vêm de fontes diferentes**: `rating` é a 2ª linha do `innerText` do `<div role="article">` pai do card (padrão `\n5,0\n`). `reviews` é extraído do `innerText` do panel após o click — padrão `5,0\n(198)` (parênteses logo após o rating). O Maps removeu a contagem inline `4,8(123)` do card preview.

## Privacidade

CSVs (`leads_*.csv`) têm dados reais de empresas — telefone, e-mail, endereço. **Nunca commitar.** Já no `.gitignore`.

## O que evitar

- Não adicionar features sem o usuário pedir. Foco no script funcionar bem para a query atual, não generalização especulativa.
- Não criar docs/README extra. Esse arquivo + docstring no `prospecta.py` bastam.
- Não mexer em estrutura/abstrações por gosto — código é flat de propósito (1 arquivo, fácil de iterar).
