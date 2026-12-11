# triad-leis — base de legislação tributária da Triad Tax

Recorte tributário do repositório público [ctresb/leis](https://github.com/ctresb/leis), complementado com as Soluções de Consulta COSIT de 2019 a 2023 baixadas do Sijut da Receita Federal em 11/12/2026.

## Conteúdo

| Pasta | O que tem |
|---|---|
| `federal/leis-complementares/` | Todas as LCs federais (inclui LC 123, 224, 227). LC 214/2025: `2025/lcp-214-2025-01-16-compilado.md` (texto compilado do Planalto, com LC 227/2026) e `-vetos.md` (republicação das partes vetadas) |
| `federal/leis-ordinarias/` | Leis-chave: CTN (5.172), 6.404, 7.713, 8.212, 8.383, 8.981, 9.249, 9.430, 9.718, 9.779, 10.406, 10.637, 10.833, 10.865, 11.033, 11.196, 11.457, 11.941, 12.973, 13.670, 13.988, 14.596, 14.789, 15.270 |
| `reguladores/rfb/<ano>/` | 2013–2026: Soluções de Consulta (Cosit e Disit), Soluções de Divergência, SCI, INs, ADIs e Pareceres Normativos |
| `reguladores/rfb/solucoes-de-consulta/` | SCs captadas do DOU pelo projeto original |

## Cobertura das COSIT (numeração comum, sem NCM 98.xxx e vinculadas 99.xxx)

| Ano | Tem | Maior nº | Faltam |
|---|---|---|---|
| 2019 | 321 | 321 | 0 |
| 2020 | 173 | 176 | 3 |
| 2021 | 217 | 223 | 6 |
| 2022 | 65 | 68 | 3 |
| 2023 | 296 | 317 | 21 |
| 2024 | 287 | 293 | 6 |
| 2025 | 255 | 258 | 3 |
| 2026 | 194 | 202 | 8 |

As lacunas são números que não aparecem na busca pública do Sijut (atos não publicados na internet ou fora do índice).

## Regras de uso

1. Ler o cabeçalho YAML: `revogada`, `versao_texto` e `fonte`.
2. Arquivos com `complemento_triad: true` trazem a **ementa oficial** (assunto, tese e dispositivos legais). A íntegra (relatório e fundamentos) está no PDF indicado em `anexo_pdf`, no link de `fonte`.
3. O texto não é oficial: conferir sempre no link de `fonte` (Sijut/DOU) antes de citar em parecer, petição ou conteúdo.
4. Uma SC tem efeito vinculante para a RFB (IN RFB nº 2.058/2021). Conferir o dispositivo exato antes de citar.

Licença e avisos do projeto de origem: ver [ctresb/leis](https://github.com/ctresb/leis).
