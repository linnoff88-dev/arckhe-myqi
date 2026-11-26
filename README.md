ï»¿# MyQI

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


![MyQI ê¢â¬â Teste de QI inteligente êÂ· INEMA.CLUB](./public/cover.webp)

Teste de QI online, gratuito e open-source. Baseado em matrizes progressivas (estilo Raven/ICAR) com geraêÂ§êÂ£o procedural ê¢â¬â sem itens proprietêÂ¡rios.

ê°Å¸ÅÂ **Demo:** https://myqi.vercel.app  êÂ·  **Por:** [INEMA.CLUB](https://inema.club)

**Live:** publique grêÂ¡tis em GitHub Pages ou Vercel (build estêÂ¡tico).

## Recursos (V1)

- **IdentificaêÂ§êÂ£o por idade** com ajuste automêÂ¡tico de interface:
  - Kids (6ê¢â¬â12), Teen (13ê¢â¬â17), Adulto (18ê¢â¬â59), SêÂªnior (60+)
- **16 matrizes 3êâ3** geradas proceduralmente, balanceadas por dificuldade (fêÂ¡cil/mêÂ©dio/difêÂ­cil)
- **6 regras** de raciocêÂ­nio: progressêÂ£o, constêÂ¢ncia, distribuiêÂ§êÂ£o-de-trêÂªs, rotaêÂ§êÂ£o, preenchimento, regras combinadas
- **CronêÂ´metro global** (12ê¢â¬â18 min conforme perfil) e **tempo por questêÂ£o**
- **Score QI** (escala 100êÂ±15) com **intervalo de confianêÂ§a 95%** + **percentil** + faixa qualitativa
- **Curva normal** interativa mostrando sua posiêÂ§êÂ£o
- **Mapa de calor temporal** ê¢â¬â onde vocêÂª gastou mais tempo e onde errou
- **Insights automêÂ¡ticos** sobre relaêÂ§êÂ£o tempo êâ acerto
- **Export PDF** do relatêÂ³rio
- **PersistêÂªncia** local (LocalStorage) + opcional Supabase para sessêÂµes anêÂ´nimas

## V2 (jêÂ¡ implementado) ê¢â¬â escolha na Home

VersêÂ£o de bateria completa com 5 subtestes:

| Subteste | Itens | O que mede |
|---|---|---|
| RaciocêÂ­nio Fluido (matrizes 3êâ3) | 8 | inteligêÂªncia fluida |
| RaciocêÂ­nio Verbal (analogias PT-BR) | 8 | inteligêÂªncia cristalizada |
| RaciocêÂ­nio NumêÂ©rico (sêÂ©ries) | 8 | raciocêÂ­nio quantitativo |
| RotaêÂ§êÂ£o Mental (2D rotaêÂ§êÂ£o vs espelho) | 6 | habilidade espacial |
| MemêÂ³ria de Trabalho (digit span reverso) | 5 | memêÂ³ria operacional |

V2 adiciona:
- **Score composto** (mêÂ©dia dos z-scores por subteste) + IC95% mais apertado
- **Perfil cognitivo** em grêÂ¡fico radar
- **Anti-cheat passivo:** contagem de perdas de foco / troca de aba, exibido no relatêÂ³rio

## V3 (jêÂ¡ implementado) ê¢â¬â Modo Treino + pêÂ¡gina educacional

- **Modo Treino:** itens ilimitados por subteste, sem cronêÂ´metro, sem score de QI.
  ApêÂ³s cada resposta exibe a regra correta + explicaêÂ§êÂ£o. Tracking local de acertos por dia.
- **PêÂ¡gina "Como melhorar"** (`/melhorar`): conteêÂºdo educacional honesto sobre o que
  realmente aumenta cogniêÂ§êÂ£o (sono, exercêÂ­cio, leitura, problemas difêÂ­ceis) e o que
  êÂ© marketing (Lumosity, nootrêÂ³picos, Mozart effect).
- **RecomendaêÂ§êÂ£o automêÂ¡tica** no resultado: aponta o subteste mais fraco e oferece
  treino direcionado.
- **Aviso êÂ©tico:** o app deixa claro que treinar melhora *desempenho em testes*
  (test familiarity effect) e raciocêÂ­nios especêÂ­ficos, mas nêÂ£o aumenta diretamente
  o fator g.

## Roadmap futuro

- Anti-cheat ativo: fullscreen obrigatêÂ³rio, bloqueio de copy-paste, rate limit por device
- RecalibraêÂ§êÂ£o contêÂ­nua via IRT 2PL com dados anêÂ´nimos
- Subtestes adicionais: velocidade de processamento (symbol search), conhecimento geral

## Stack

- React + Vite + TypeScript
- TailwindCSS + temas CSS por perfil
- Zustand (estado), Recharts (grêÂ¡ficos), html2canvas + jsPDF (export)
- Supabase opcional (free tier) para arquivo anêÂ´nimo

## Rodando local

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

SaêÂ­da em `dist/`. Pronto pra GH Pages, Vercel, Netlify, Cloudflare Pages.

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

Estimativa nêÂ£o-clêÂ­nica. NêÂ£o substitui WAIS-IV, WISC-V ou avaliaêÂ§êÂ£o por profissional habilitado.

## LicenêÂ§a

MIT.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>