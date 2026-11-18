# MyQI

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


![MyQI â€” Teste de QI inteligente Â· INEMA.CLUB](./public/cover.webp)

Teste de QI online, gratuito e open-source. Baseado em matrizes progressivas (estilo Raven/ICAR) com geraÃ§Ã£o procedural â€” sem itens proprietÃ¡rios.

ðŸŒ **Demo:** https://myqi.vercel.app  Â·  **Por:** [INEMA.CLUB](https://inema.club)

**Live:** publique grÃ¡tis em GitHub Pages ou Vercel (build estÃ¡tico).

## Recursos (V1)

- **IdentificaÃ§Ã£o por idade** com ajuste automÃ¡tico de interface:
  - Kids (6â€“12), Teen (13â€“17), Adulto (18â€“59), SÃªnior (60+)
- **16 matrizes 3Ã—3** geradas proceduralmente, balanceadas por dificuldade (fÃ¡cil/mÃ©dio/difÃ­cil)
- **6 regras** de raciocÃ­nio: progressÃ£o, constÃ¢ncia, distribuiÃ§Ã£o-de-trÃªs, rotaÃ§Ã£o, preenchimento, regras combinadas
- **CronÃ´metro global** (12â€“18 min conforme perfil) e **tempo por questÃ£o**
- **Score QI** (escala 100Â±15) com **intervalo de confianÃ§a 95%** + **percentil** + faixa qualitativa
- **Curva normal** interativa mostrando sua posiÃ§Ã£o
- **Mapa de calor temporal** â€” onde vocÃª gastou mais tempo e onde errou
- **Insights automÃ¡ticos** sobre relaÃ§Ã£o tempo Ã— acerto
- **Export PDF** do relatÃ³rio
- **PersistÃªncia** local (LocalStorage) + opcional Supabase para sessÃµes anÃ´nimas

## V2 (jÃ¡ implementado) â€” escolha na Home

VersÃ£o de bateria completa com 5 subtestes:

| Subteste | Itens | O que mede |
|---|---|---|
| RaciocÃ­nio Fluido (matrizes 3Ã—3) | 8 | inteligÃªncia fluida |
| RaciocÃ­nio Verbal (analogias PT-BR) | 8 | inteligÃªncia cristalizada |
| RaciocÃ­nio NumÃ©rico (sÃ©ries) | 8 | raciocÃ­nio quantitativo |
| RotaÃ§Ã£o Mental (2D rotaÃ§Ã£o vs espelho) | 6 | habilidade espacial |
| MemÃ³ria de Trabalho (digit span reverso) | 5 | memÃ³ria operacional |

V2 adiciona:
- **Score composto** (mÃ©dia dos z-scores por subteste) + IC95% mais apertado
- **Perfil cognitivo** em grÃ¡fico radar
- **Anti-cheat passivo:** contagem de perdas de foco / troca de aba, exibido no relatÃ³rio

## V3 (jÃ¡ implementado) â€” Modo Treino + pÃ¡gina educacional

- **Modo Treino:** itens ilimitados por subteste, sem cronÃ´metro, sem score de QI.
  ApÃ³s cada resposta exibe a regra correta + explicaÃ§Ã£o. Tracking local de acertos por dia.
- **PÃ¡gina "Como melhorar"** (`/melhorar`): conteÃºdo educacional honesto sobre o que
  realmente aumenta cogniÃ§Ã£o (sono, exercÃ­cio, leitura, problemas difÃ­ceis) e o que
  Ã© marketing (Lumosity, nootrÃ³picos, Mozart effect).
- **RecomendaÃ§Ã£o automÃ¡tica** no resultado: aponta o subteste mais fraco e oferece
  treino direcionado.
- **Aviso Ã©tico:** o app deixa claro que treinar melhora *desempenho em testes*
  (test familiarity effect) e raciocÃ­nios especÃ­ficos, mas nÃ£o aumenta diretamente
  o fator g.

## Roadmap futuro

- Anti-cheat ativo: fullscreen obrigatÃ³rio, bloqueio de copy-paste, rate limit por device
- RecalibraÃ§Ã£o contÃ­nua via IRT 2PL com dados anÃ´nimos
- Subtestes adicionais: velocidade de processamento (symbol search), conhecimento geral

## Stack

- React + Vite + TypeScript
- TailwindCSS + temas CSS por perfil
- Zustand (estado), Recharts (grÃ¡ficos), html2canvas + jsPDF (export)
- Supabase opcional (free tier) para arquivo anÃ´nimo

## Rodando local

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

SaÃ­da em `dist/`. Pronto pra GH Pages, Vercel, Netlify, Cloudflare Pages.

## Supabase (opcional)

Crie um projeto free, uma tabela `sessions`, e coloque as keys em `.env`:

```
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
```

Schema sugerido:

```sql
create table sessions (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz default now(),
  age int, gender text, education text, profile text,
  iq int, raw int, total int,
  avg_time_ms int, timeouts int, duration_ms int,
  answers jsonb
);
alter table sessions enable row level security;
create policy "anon insert" on sessions for insert to anon with check (true);
```

## Aviso

Estimativa nÃ£o-clÃ­nica. NÃ£o substitui WAIS-IV, WISC-V ou avaliaÃ§Ã£o por profissional habilitado.

## LicenÃ§a

MIT.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>