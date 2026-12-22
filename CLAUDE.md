# Polo Médio Amazonas 2026 — Guia de Contexto para IA

## O que é este projeto

Site HTML responsivo (`index.html`) para gerenciar designações semanais e ausências dos Defensores Públicos do Polo Médio Amazonas em 2026. Tecnologias: HTML5, CSS3, JavaScript vanilla. Publicado via GitHub Pages em https://lumabandeira.github.io/polo-medio-amazonas/

- **5 defensores ativos:** Ênio · Thays · Eliaquim · Emilly · Miguel (Ícaro saiu em 01/06/2026 — 3ª DP coberta cumulativamente pelo Eliaquim)
- **12 Defensorias Públicas:** DPs 1, 2, 4, 5, 6 com titular; 3ª DP vaga (cumulativa); DPs 7–12 vagas desde 02/05/2026
- **Regra central:** alternância semanal obrigatória entre Grupo A e Grupo B — **2026:** A = 1ª, 3ª, 6ª DP · B = 2ª, 4ª, 5ª DP; **2027 em diante:** A = 1ª, 3ª, 5ª, 11ª DP (ímpares) · B = 2ª, 4ª, 6ª, 12ª DP (pares) (07–10/01/2027 = A). Ver `docs/defensorias/grupos-alternancia.md`
- **Firebase:** Auth + Firestore (`polo-medio-as`). Login obrigatório; admins veem botões de edição.

---

## Mapa de Tarefas → Arquivos a Ler

Antes de qualquer alteração, leia **apenas** os arquivos listados para a tarefa.

| Tarefa | Arquivos |
|--------|---------|
| Adicionar férias / folga / licença de defensor | `docs/regras/ausencias.md` · `docs/defensores/[nome].md` · `docs/site/processo-atualizacao.md` |
| Verificar quem é o defensor de uma DP | `docs/defensorias/lista-completa.md` |
| Entender os grupos de alternância | `docs/defensorias/grupos-alternancia.md` · `docs/regras/alternancia.md` |
| Alterar estrutura ou comportamento do site (HTML/CSS/JS) | `docs/site/estrutura-html.md` · `docs/site/padroes-codigo.md` · `docs/site/validacoes-js.md` |
| Consultar ausências de um defensor específico | `docs/defensores/[nome].md` |
| Entender o Firestore (schema, auth, funções JS) | `docs/firebase.md` |
| Entender ou modificar a automação do Diário Oficial | `docs/automacao.md` |
| Criar ou mudar uma categoria/filtro do Diário Oficial | `docs/diario-oficial-categorias.md` · `docs/automacao.md` (seção "Categorias só da lista") · `docs/site/estrutura-html.md` (seção "Diário Oficial — filtros por categoria") |
| Entender decisões de arquitetura ou padrão de cache | `docs/arquitetura.md` |
| Ver o que foi implementado em sessões anteriores | `docs/historico-sessoes.md` |
| Mexer na seção Prestação de Contas (prontos pagamentos) | `docs/site/estrutura-html.md` (seção "Prestação de Contas") · `docs/firebase.md` (schema `prestacoes_contas`) |
| Mexer na seção Plantão (escala de plantão do interior) | `docs/site/estrutura-html.md` (seção "Plantão") · `docs/firebase.md` (schema `plantao_admin`/`plantao_info`) |
| Mexer na seção Viagens e Eventos (tabelas de viagens/eventos da equipe) | `docs/site/estrutura-html.md` (seção "Viagens e Eventos") · `docs/firebase.md` (schema `viagens_tabela1`/`viagens_tabela2`) |
| Mexer em Fichas do Dia (PDF das fichas de atendimento) | `docs/site/estrutura-html.md` (seção "Fichas do Dia") |
| Mexer na seção Audiências (pauta Projudi/SEEU por DP) | `docs/site/estrutura-html.md` (seção "Audiências") · `docs/firebase.md` (schema `audiencias_semanas`) |
| Mexer na seção Estagiários e Residentes (primeiro dia, por área) | `docs/site/estrutura-html.md` (seção "Estagiários e Residentes") · `docs/firebase.md` (schema `secoes/estagiarios_residentes`) |
| Mexer na seção Escala Semanal (atendimento/audiência/plantão por semana) | `docs/site/estrutura-html.md` (seção "Escala Semanal") — somente leitura, sem Firestore próprio |

---

## Estrutura de Arquivos

```
index.html                            ← site completo (único arquivo do site)
CLAUDE.md                             ← este índice
verificar-diario-completo.py          ← Projeto 2: todas portarias → JSON (04:00 Manaus)
backfill-calendario-do-estruturado.py ← backfill histórico do DO
limpar-backfill.py                    ← limpeza de registros duplicados do backfill
limpar-copias-audiencias.py           ← apaga cópias integrais de audiências de semanas passadas (segunda 00:10)
docs/
├── INDEX.md                          ← índice de todos os arquivos docs/
├── firebase.md                       ← schema Firestore, auth, funções JS
├── automacao.md                      ← Projeto 2 (Projeto 1 removido na sessão 50), backfill
├── arquitetura.md                    ← decisões, padrão de cache, arquiteturas internas
├── historico-sessoes.md              ← log do que foi implementado por sessão
├── logo-fichas.png                   ← logo da DPE usado nas Fichas do Dia (300 px, do modelo .docx)
├── gavel.png                         ← ícone do botão Adote
├── defensores/                       ← um arquivo por defensor (ativos e ex-membros)
├── defensorias/                      ← lista-completa.md · grupos-alternancia.md
├── regras/                           ← alternancia.md · ausencias.md · destaques-cores.md
├── escalas/                          ← ferias-folgas-2026.md (desatualizado após abr/2026)
└── site/                             ← estrutura-html.md · padroes-codigo.md · validacoes-js.md · processo-atualizacao.md
```

---

## Estado atual (sessão 70 — 18 a 22/12/2026)

**Implementado nesta sessão (Coordenação → histórico automático):** o cartão "📒 Coordenação" (texto
livre, com erros) virou histórico montado pelo site: titulares de `coord` + substitutos da coordenação
nos afastamentos + `coordenacao_historico` do `docs/designacoes-2026.json` (atos de jan–mai/2026).
Futuras → atual → anteriores, 5 visíveis e o resto num botão; número da portaria é link do Diário.
Emilly = Portaria 426/2026-GSPG, a contar de 01/05/2026 (Edição 2640, título na pág. 9 e inciso VI na
pág. 10). A IA tinha gravado "414/2026" no JSON do Diário Oficial (corrigido): o número da portaria deve
ser conferido no PDF, pelo último título antes do inciso. As 13 designações foram conferidas assim. Testado no
navegador local com os dados reais simulados (hoje, 10, 17 e 18/01/2027; desktop e 375px).
Ver `docs/site/estrutura-html.md` (seção "Coordenação do Polo").
Também: vista "📈 Linha do tempo" ao lado da "📋 Lista" (que segue como padrão), com faixas de titulares e
substitutos, marca "Hoje" e detalhes ao clicar (`_coordTempoHtml()`). Testado localmente (hoje,
10/01/2027 e 06/2027; desktop e 375px).
**Cadastro (pelo site):** designações da Portaria 1272/2026-GSPG (Edição 2792) nas DPs 7 a 12,
01/01 a 31/03/2027. A partir de 01/04/2027 essas DPs ficam sem defensor até a próxima portaria.

**22/12/2026 — Portarias 1287 e 1288/2026 (Edição 2792):** a IA da automação gravou o texto da 1287
(Eliaquim na 1ª e 2ª DP, Pedro Paiva na 7ª, dias 15 e 18/01/2027) com o número da 1288, e o texto da
1288 se perdeu. Separadas à mão no JSON, conferidas no PDF. Coordenação atualizada pelo site: Miguel até
06/01/2027, Ênio de 07/01 a 31/03/2027 (1288, posterior à 1147, que ia até 17/01), Miguel de novo em 01/04.
**Pendente:** é o 2º caso de número trocado (o 1º foi 414/426, Edição 2640) — conferir as demais edições
de 2026 e fazer a automação checar se cada trecho está sob o número da portaria.

## Estado atual (sessão 69 — 17/12/2026)

**Implementado nesta sessão (automação do Diário Oficial):** a Portaria 1286/2026-GSPG (escala do
recesso forense, Edição 2791) não entrou porque a resposta do Claude veio com JSON inválido e o
script tratava isso como "sem portarias" e marcava a edição como lida. Agora tenta 2 vezes e, se
falhar, manda e-mail de erro e não avança `ultima_edicao`. Leitura sem IA da escala corrigida para
o cabeçalho do recesso ("20/12/2026 a 22/12/2026 (três dias)") e para o rótulo "Assess oria".
Edição 2791 incluída à mão no JSON (Portarias 1285 e 1286 + CSV das escalas). Testado com o PDF
real e API simulada; nas edições antigas de escala os defensores não mudaram.
**Pendente (opcional):** as edições 2758–2781 têm `plantao_polo` com assessoria vazia por causa
do mesmo rótulo; dá para regravar com o extrator corrigido.
**Pendente (usuária):** cadastrar no Plantão o lote do recesso (Diário Oficial → Edição 2791 →
"📋 Copiar CSV" → Plantão → Importar CSV).

## Estado atual (sessão 68 — 15/12/2026)

**Implementado nesta sessão (formulário de afastamento → Coordenação do Polo):** o seletor de
substituto da Coordenação passa a incluir o próprio defensor afastado, que pode continuar na
coordenação durante férias/folga (nas DPs ele segue excluído). `_criarSubstitutoRow()` passa `null`
para `_opcoesSubstituto()` quando `dpKey === DP_COORD`. Testado com node sobre as funções do
`index.html` (Coordenação lista o afastado, 3ª DP não, valor salvo volta selecionado); não
conferido no navegador. Ver `docs/site/estrutura-html.md` (seção "Coordenação do Polo").

## Estado atual (sessão 67 — 11/12/2026)

**Pendências da revisão para 2027 (deixadas para outro dia, a pedido da usuária):**
Já revisados para 2027: Designações, Escala Semanal, Plantão, Férias Equipe, Audiências, Viagens e
Eventos, Diário Oficial, Prestação de Contas e Atribuições. Falta:
1. **Adote uma Comarca** — revisar para 2027 (cabeçalho fixo "14º Ciclo… 16/03 a 15/06/2026").
2. **Estagiários e Residentes** — revisar (datas de início/fim e prazos por mês).
3. **Fichas do Dia** — conferir rapidamente (depende da data do dia).
4. ~~**`<title>` da página** fixo em 2026~~ — feito em 11/12/2026: um `<script>` logo após o
   `<title>` troca o ano por `new Date().getFullYear()`.
5. **Mesmo bug de fuso (UTC)** já corrigido em Prestação de Contas e Atribuições, em mais 3 lugares
   — trocar `new Date().toISOString().split('T')[0]` por `_isoLocal(new Date())`:
   `getCurrentTitular()` dentro de `renderDefensorias()` (aba Defensorias troca o titular às 20h
   do dia anterior), `_renderEntradas()` e `_adicionarEntrada()` (cadastro de titulares, admin:
   o "Último dia" sai com a data de amanhã depois das 20h).
6. **Teste geral em janeiro/2027** com dados reais: recesso até 06/01/2027 e Grupo A em 07/01,
   plantão da 1ª semana na Escala Semanal, seções abrindo em 2027 sozinhas.
7. **Usuária:** cadastrar o plantão de 2027 e a portaria geral de 2027 (Plantão → ano 2027 →
   "Editar link") quando publicados — sem isso a coluna Plantão da Escala Semanal fica "—".

**Atribuições → 2027:** verificado, não depende de ano (mostra os titulares vigentes hoje). Só
corrigido `_atrResolverDefensor()`: usava `toISOString()` (UTC) e, a partir das 20h em Manaus, já
mostrava o titular do dia seguinte; agora `_isoLocal(new Date())`.

**Prestação de Contas → 2027:** verificado, não depende de ano (lista por status/tomador). Só
corrigido `_pcAplicacaoVencida()`: usava `toISOString()` (UTC) e marcava "⚠ prazo encerrado" um dia
antes, a partir das 20h em Manaus; agora `_isoLocal(new Date())`.

**Diário Oficial → 2027:** barra "📆 Ano" (`diarioAno`/`setDiarioAno()`); título e contadores
do ano. O JSON segue único (`diario-oficial-completo-2026.json`, nome mantido de propósito para não
mexer na automação, que já acrescenta as edições de 2027 nele); a tela filtra por `data`.

**Viagens e Eventos → 2027:** botões de ano (Calendário e Lista) gerados de
`_desigAnosDisponiveis()`; a Lista filtra por sobreposição com o ano/mês (evento que atravessa a
virada aparece nos dois). **Audiências:** verificado, nada a ajustar (semana ISO, 2026-W53 =
28/12/2026–03/01/2027, igual ao script de limpeza em Python).

**Férias Equipe → 2027:** já funcionava para qualquer ano; corrigido só o título e os botões de
ano, que eram fixos no HTML ("2026"/2026 ativo) e não acompanhavam o ano aberto — em 01/01/2027 o
calendário abriria em 2027 com título de 2026. Agora `_equipeSincronizarAno()` (chamada em
`renderEquipeCalendar()`) gera os botões de `_desigAnosDisponiveis()` (mantém `id`
`btn-equipe-ano-{ano}`, cor amarela do 2027) e o título. Testado no navegador.

**Implementado nesta sessão (Plantão → 2027):** barra "📆 Ano" (`plantaoAno`/`setPlantaoAno()`):
a tela mostra só os períodos do ano (o que atravessa a virada aparece nos dois). Link geral da
portaria **por ano** em `secoes/plantao_info` (2026 nos campos de topo; demais anos em
`por_ano.{ano}`, gravado com merge). Corrigido o bug pendente de escape de HTML nesse link.
"✏️ renomear" lote vale para todos os anos; "Novo período" sugere o lote do ano exibido; selo
"atual" com data local. Testado no navegador com Firestore simulado.

**Implementado nesta sessão (Escala Semanal → 2027):** barra "📆 Ano" própria na seção
(`escalaAno`/`setEscalaAno()`), semanas de `_semanasDoAno(ano)` e títulos com o ano. As contas de
cada semana partem da segunda-feira (`week.mon`): a 1ª semana pós-recesso mostra "Recesso forense
até 06/01" e quem atua a partir de 07/01 (em jan/2026 esse aviso também passou a aparecer). Grupos
de 2027 via `_grupoDaDP()`. Também: colunas **PAVs** (Urucará = 10ª DP, Urucurituba = 9ª DP) depois
das UDIS, mostrando o responsável da própria DP — **só a partir de 2027** (2026 sem PAVs, a pedido). Plantão de 2027 ainda não cadastrado → "—". Conferido no navegador
local (dez/2026 inalterado; jan/2027 com A = 1ª, 3ª, 5ª, 11ª em 07–10/01 e B em 11–17/01).

## Estado atual (sessão 66 — 10/12/2026)

**Implementado nesta sessão (Designações, Férias e Folgas → 2027):** barra "📆 Ano" abaixo das
abas (2026 | 2027, `desigAno`/`setDesigAno()`) que vale para todas as abas da seção, **menos Defensorias**
(a pedido da usuária: continua só com as designações vigentes hoje e a barra fica oculta nela);
Lista de Substituições e Resumo de Afastamentos filtram pelo ano (afastamento que atravessa a
virada aparece nos dois; Resumo soma dias por tipo); Designações diárias geram as semanas do ano
(`_semanasDoAno()`); Calendário usa a mesma barra. Testado no navegador local com afastamentos
simulados (28/12/2026–15/01/2027 e mar/2027), desktop e 375px. Ver `docs/site/estrutura-html.md`.
**Coordenação → cobertura livre:** só para a Coordenação do Polo, o período do substituto pode
começar antes ou terminar depois do afastamento (caso real: Portaria 620/2026, Ênio 17–30/08 com a
Emilly afastada até 28/08). Nas DPs a regra continua. Testado com Firestore simulado.
**Grupos A/B a partir de 2027** (pedido da usuária): A = 1ª, 3ª, 5ª, 11ª DP (ímpares) e
B = 2ª, 4ª, 6ª, 12ª DP (pares) — trocaram 5ª×6ª e, em 11/12/2026, 11ª×12ª; 07–10/01/2027 = A,
11–17/01 = B, alternando. 2026 inalterado. `GRUPOS_A_PARTIR` / `_grupoDaDP()`; `getWeekGroup()`
ancorado em 04/01/2027.
Bugfixes junto: `validateWeekendHighlights()` usava ano fixo 2026; `removeWeekendHighlightsFromRows()`
tirava o destaque das 2 últimas colunas mesmo em semana parcial sem fim de semana (27–31/12);
`validateAlternation()` confundia 11ª/12ª com 1ª/2ª e ordenava mal as semanas — acusava erro em
todas (só no console). Conferido no navegador: 0 erros em 2026 e 2027.
**Pendente:** outras seções ainda fixas em 2026 (lista atualizada em "Pendências da revisão para 2027", sessão 67). O card "Regra de Alternância"
fala em pares (1ª×2ª, 3ª×4ª, 5ª×6ª), que continuam valendo em 2027 — só mudou quem começa junto.

## Estado atual (sessão 65 — 10/12/2026)

**Implementado nesta sessão (Diário Oficial):** incluídas à mão no JSON a Portaria 2219/2026-GDPG
(Edição 2784, Thays no "Expandir Presença" — a automação não pegou) e a Portaria 1269/2026-GSPG
(Edição 2786, altera o período da viagem da Larice a Urucará). Filtro corrigido: ato de
deslocamento/diárias que altera uma portaria já presente no site não é mais descartado por não
citar cidade (`_portarias_no_site()` em `filtrar_portarias_fora_do_polo()`); prompt ajustado.
Testado com o texto real. Ver `docs/automacao.md`.
**Observação:** o cron das 04:00 de Manaus tem rodado com horas de atraso no GitHub (12h–19h).

## Estado atual (sessão 64 — 27/11/2026)

**Implementado nesta sessão (Viagens e Eventos):** 3ª sub-aba **🚤 Lanchas**, ao lado de Calendário
e Lista, com os horários das lanchas Itacoatiara ⇄ Urucurituba do Expresso Anneth Martins
(Anneth Martins I e V, conforme o panfleto do prestador), telefones (92) 99285-9253 /
(92) 99128-9504, Instagram @lancha_annethmartins e Wi-Fi grátis a bordo. Conteúdo fixo na
constante `LANCHAS_INFO` (`_viagensLanchasHtml()`), sem Firestore nem edição pelo site.
Conferido no navegador local (desktop e 375px, Firestore simulado).
Depois: `LANCHAS_INFO` virou um array (um item por prestador) e entrou a **Lancha do Dib**
(Itacoatiara → Urucará 14h e Urucará → Itacoatiara 6h, seg/qua/sex; tel. (92) 9151-7906 — número
com 8 dígitos, como informado pela usuária). Conferido no navegador local.
Também: valor da passagem — Anneth Martins R$ 45,00 por trecho (campo `valor` do prestador).
Lancha do Dib passa por São Sebastião do Uatumã antes de Urucará (campo `rota`): tabelas próprias
de Itacoatiara ⇄ São Sebastião do Uatumã, R$ 140,00 (volta às "06h15 (aprox.)"), e Itacoatiara ⇄
Urucará, R$ 150,00 — preço por tabela em `trechos[].valor`.
Também: **Lancha A. Felipe**, também conhecida como Nagibe (Urucará → Itapiranga 6h, Itapiranga →
Urucará 11h, seg a sáb; tel. (92) 9138-0808). **Pendente (usuária):** valor da A. Felipe.
Também: **Exp. Bianca II Viagens** (Urucurituba ⇄ Itacoatiara, do panfleto; R$ 45,00) com faixa amarela
"⚠️ Sem CNPJ" (campo `aviso`), importante para pronto pagamento de Pessoa Física. Considerado que
"saindo" no panfleto = saída de Urucurituba.
Ordem: Anneth Martins (azul), Bianca II (verde), Dib (laranja), A. Felipe (roxo) — cada prestador
virou um cartão com cor própria (campo `cor` → `LANCHAS_CORES`). A. Felipe ganhou aviso amarelo
(recibo demorado; CNPJ 13.317.633/0001-70). A. Felipe: R$ 80,00 por trecho (era R$ 70,00; reajuste informado pelo prestador) (vale para
Urucará e São Sebastião do Uatumã) e uma tabela por trecho — Urucará → Itapiranga 6h, São Sebastião
do Uatumã → Itapiranga 6h15, Itapiranga → Urucará 11h, Itapiranga → São Sebastião do Uatumã 11h.
Ordem atual: Anneth Martins (azul), BAE (verde), Bianca II (rosa), Dib (roxo), A. Felipe (laranja).
Também: **Expresso BAE Urucurituba** (cartão verde, antes do Bianca II; tel. (92) 9375-1229; Wi-Fi; R$ 45,00):
Urucurituba → Itacoatiara 7h todo dia; volta de Itacoatiara 10h30/11h alternados seg–sáb e 15h dom.
**Pendente (usuária):** CNPJs do Anneth Martins, Dib e BAE.
Também: sub-abas de Viagens e Eventos viraram cartões (ícone, título e descrição), no formato das
abas de Designações, com classe própria `.viagens-subtab-btn` em grafite.
**Cotação de viagem (🧾):** botão "Montar cotação" na aba Lanchas → modal com origem, destino, ida,
volta, passageiros e observação; lista as lanchas que fazem o trecho naquele dia da semana (todas
marcadas, a usuária desmarca) e gera **PDF** (`_cotBaixarPDF()`) ou **texto para copiar**. Sem
Firestore. CNPJ em campo próprio (`cnpj`/`semCnpj`). Notas com marcador (¹) só entram na
cotação quando um horário com o mesmo marcador foi incluído. Testado no navegador local (PDF renderizado e
conferido, desktop e 375px).
**Bugfix (Escala Semanal / Designações diárias, virada do ano):** `getTitularForDPOnDay()` usava
sempre o ano 2026 — em 01/01/2027 voltavam os titulares de jan/2026 (José Antônio, Ícaro, Mariana,
Elton, Elaine). Agora recebe `ano`; titularidade sem `fim` não expira mais em 01/01/2027. Testado
com node e o JSON; conferido pela usuária no site publicado.
**Escala Semanal → recesso forense** (`RECESSOS_FORENSES`, 20/12/2026–06/01/2027, 18 dias): semanas
inteiras no recesso mostram "⚖️ Recesso forense" no lugar dos defensores (Plantão continua); a semana
de 14–20/12 ganha aviso e cada célula mostra o membro "até 19/12" + "A partir de 20/12: Recesso
forense". Plantão: escala definida só até 19/12/2026 → "até 19/12" + "A partir de 20/12: —"
e semanas seguintes "—" (sem designação). Conferido no navegador local com plantão simulado.
**Pendente (usuária):** cadastrar o plantão a partir de 20/12/2026 quando houver designação.
**Designações, Férias e Folgas → recesso forense:** Designações diárias mostra "⚖️ Recesso" nas DPs
nos dias do recesso (com aviso nas semanas) e o Calendário de afastamentos marca esses dias em cinza
com etiqueta "⚖️ Recesso". Mesma constante `RECESSOS_FORENSES`. Conferido no navegador local.

## Estado atual (sessão 63 — 26/11/2026)

**Implementado nesta sessão (Audiências):** o `classificacao.csv` passou a ter a coluna opcional
`defensores` (`processo;DPE;defensores;observações`). O site grava o número na classificação e,
quando a audiência é da DPE e precisa de 2 ou mais, mostra o selo amarelo "👥 N defensores" logo
abaixo do selo DPE (`_audDefensoresExtra()`, `.aud-dpe-def`); com 1 defensor fica como antes.
Exportações: coluna "DPE" vira "SIM (2 defensores)" (`_audDpeTexto()`), sem coluna nova. Testado
com node e o CSV real de 30/11–06/12 (só 0005047-24.2026 com 2) e conferido no navegador.
Também: linha mesclada com o dia da semana ("Terça-feira 01/12/2026") antes de cada grupo de
audiências do mesmo dia (`tr.aud-dia`, `_audDiaSemana()` em `_audRenderTabela()`), também no
DOCX (`gridSpan`) e no XLSX (`mergeCells`). Conferido no navegador com dados simulados (arquivos
gerados e relidos; não abertos no Word/Excel).
Bugfix: o site não aceitava arrastar a pasta da pauta numa aba nova ou fora de Audiências (o arrastar
global só ligava ao abrir a seção já como admin). Agora `_audIniciarDropGlobal()` roda no login e
confere o papel a cada evento; `#audiencias` é redesenhada quando o papel muda. Testado com eventos simulados.
(O caso real da usuária era estar logada como visitante.) Visitante que solta arquivo agora vê o aviso
"Só administradores podem importar audiências"; drop já tratado por outra área (`e.defaultPrevented`,
ex.: encaminhamento de Estagiários) não vai mais para a importação de audiências.
**Pendente (usuária):** arrastar a pasta de 30/11–06/12 no site publicado.

## Estado atual (sessão 62 — 23/11/2026)

**Implementado nesta sessão:** nova seção **🎓 Estagiários e Residentes** (`#estagiarios`, todos os
logados veem; só admin cadastra/edita/exclui). Quatro cartões por área (Família, Cível, Registro,
Criminal), cada um com Estagiários e Residentes: nome, primeiro dia e tempo no Polo. Estagiário fica
**amarelo** a partir de 3 meses antes de completar 2 anos (`_estSituacao()`; residente não). O admin
arrasta o PDF do encaminhamento no formulário e o site lê nome, tipo e primeiro dia
(`_estLerEncaminhamento()`, PDF.js). Dados em `secoes/estagiarios_residentes` (array `pessoas`); PDF
em `prestacoes-contas/_estagiarios/` (caminho já admin-only no `storage.rules`) — só o **caminho**
fica no Firestore, a URL é pedida na hora do clique (📄), então só admin abre. Nenhuma regra nova.
Testado no navegador com Firestore/Storage simulados e o encaminhamento real da Anne (lido:
Anne Lais da Costa Teles, estagiária, 13/01/2025 → amarela, 2 anos em 13/01/2027), desktop e 375px.
Bugfix no mesmo dia: o botão "➕ Novo cadastro" usava `.btn-salvar` (oculta por padrão) → `.btn-salvar-form`.
Também: tipo **Estagiário(a) de nível médio** (`estagiario_medio`, também fica amarelo) e leitura da data
no formato "a partir de 26/03/2026" (encaminhamento da Heloisa). Testado localmente com o PDF real.
Anne cadastrada pelo site publicado (Criminal, 13/01/2025, PDF anexado e aberto por admin) com a usuária logada no navegador.
Depois: Heloisa, Jordana, Erick, Carlos Eduardo, Andella e Paloma cadastrados do mesmo jeito (7 no total).
**Regra de prazo (a pedido da usuária):** estagiário até 2 anos, residente até 3 anos; amarelo 3 meses antes.
Bugfix: com a aba nova (sem `pma-role` em cache) a seção era desenhada como viewer e o "➕ Novo cadastro"
sumia até reabrir a seção; agora o `onAuthStateChanged` redesenha `#estagiarios` quando o papel muda.
Giderlane (Família) cadastrada a partir do TCE (sem encaminhamento): 1º dia = início da vigência, 13/10/2026.
Ver `docs/site/estrutura-html.md` (seção "Estagiários e Residentes").

## Estado atual (sessão 61 — 21/11/2026)

**Implementado nesta sessão (Prestação de Contas → modal de Anexos):** o "🧷 Baixar anexos em 1 PDF"
passa a incluir, depois de Justificativa → Pesquisa de mercado → Recibo/NF, todas as Fotos e os
Outros documentos (`_baixarAnexosMerge()`). Foto WEBP/GIF é convertida para PNG via canvas. Não
testado no navegador.
Também: botão "🗑️ Apagar" (só `userRole === 'admin'`) nos slots Justificativa, Pesquisa de mercado
e Recibo/NF — `removerAnexoSlot(campo)` grava `''` (ou `comprovacao_mercado: {}`) e o slot volta a
Pendente; o arquivo no Storage não é apagado. O ✕ de Fotos e Outros documentos passou a aparecer só
para admin. Testado no navegador com Firestore simulado (admin vê 3 botões; usuário comum, nenhum).

## Estado atual (sessão 60 — 20/11/2026)

**Implementado nesta sessão (Audiências):** varas de violência doméstica (2ª Vara de Itacoatiara,
mesmo com o nome cortado pelo Projudi) passam a ser criminais → 5ª/6ª DP pela paridade. Antes
ficavam sem DP e não apareciam para nenhum defensor. Audiências já salvas sem DP são recalculadas
ao abrir a semana (`_audCompletarDps()`). Testado com node; não conferido no site publicado.

## Estado atual (sessão 59 — 19/11/2026)

**Implementado nesta sessão (Prestação de Contas → Lista):** o card de cada pronto pagamento
mostra a linha "Prazo Prestação de Contas: dd/mm/aaaa" logo abaixo de "Aplicação" ("—" se vazio).
Conferido no navegador com dados simulados.
Também: retirados do formulário "Novo/Editar Pronto Pagamento" os campos Banco, Agência e Conta da
Unidade Gestora Concedente (fica só Órgão/CNPJ). Não são mais gravados; documentos antigos mantêm
`unidade_gestora_banco/agencia/conta` como legado, sem limpeza. Testado com Firestore simulado.
Também: removido o slot "Atesto" do modal de Anexos por despesa — o atesto agora é feito no próprio
recibo. Contador de anexos passa a /4 e o "Baixar anexos em 1 PDF" junta só Justificativa →
Pesquisa de mercado → Recibo/NF. `atesto_url` antigo fica como legado. O "Modelo de Atesto" da
biblioteca de Modelos de Documentos ainda existe.

## Estado atual (sessão 58 — 13/11/2026)

**Implementado nesta sessão (Prestação de Contas → modal de Anexos):** só um texto fixo
(`.pc-merge-dica`) abaixo do "🧷 Baixar anexos em 1 PDF": "Junte primeiro e assine depois" — a
assinatura gov.br dos anexos não passa para o PDF juntado. Um slot "PDF final assinado" com
detecção de assinatura chegou a ser publicado e foi **revertido a pedido da usuária** (14/11).
**Pendente (usuária):** conferir com o Controle Interno da DPE/AM se aceitam o PDF único assinado.

## Estado atual (sessão 57 — 13/11/2026)

**Implementado nesta sessão (Audiências):** a pauta passou a vir **descompactada** (pasta com
`Pautas/*.pdf`, `Copias_Integrais/*.pdf`, `classificacao.csv`, `classificacao_previa.csv`,
`processos.csv`, `indice_textos.csv`, `Resumos/`, `Textos/`) e o site só aceitava .zip/.csv.
Agora dá para arrastar a pasta inteira (ou PDFs soltos, ou "🗂️ selecione uma pasta"):
`_audColetarDrop()` lê subpastas; `_audProcessarZip` virou `_audProcessarPauta(nome, entradas)`;
auxiliares são ignorados; prévia só sem a classificação revisada. **Cópias integrais só sobem se
DPE = SIM ou POSSÍVEL** (NÃO fica de fora; sem classificação → aviso). Testado no navegador com
Firestore/Storage simulados e os arquivos reais de 16–22/11: 45 audiências (= `processos.csv`),
43 classificações (revisadas, não a prévia), cópias SIM enviadas e NÃO deixadas de fora.
**Pendente (usuária):** arrastar a pasta de 16–22/11 no site publicado.

## Estado atual (sessão 56 — 09/11/2026)

**Implementado nesta sessão (Audiências):** bugfix — PDF do SEEU com cabeçalho "TJAM - Corregedoria
de Presídios…" (não VEP) era lido como Projudi e a audiência ficava sem DP (caso: processo
5000086-52.2026.8.04.4700, 13/11). `AUD_SEEU_RE` agora aceita qualquer "TJAM - <vara>". Testado no
navegador com as pautas reais SEEU 02–08/11 e 09–15/11 e Projudi 09–15/11 (todas com DP).
Também: aviso de problemas na importação, que só fecha no botão "Fechar" — lista arquivo com erro,
PDF ilegível/sem audiência, bloco sem número de processo e audiência sem DP ou sem data/hora; a
falha de um arquivo não interrompe os demais. Testado com Firestore simulado.
**Pendente (usuária):** reimportar o ZIP do SEEU de 09–15/11 no site.

## Estado atual (sessão 55 — 04/11/2026)

**Implementado nesta sessão:** nova linha **Coordenação do Polo Médio Amazonas** em "Designações
Atuais" (abaixo da 12ª DP), chave `coord` em `defensorias` do `docs/designacoes-2026.json`
(titular Emilly desde 29/04/2026, Portaria nº 426/2026-GSPG/DPE/AM; área "Coordenação
administrativa do Polo"). Reaproveita o mecanismo das DPs: ✏️ de titulares, card da Emilly,
bloco de substituto no formulário de afastamento e exibição no popup do Calendário e na Lista de
Substituições ("Coordenação do Polo"). Ordenação das chaves via `_dpCmp`/`_dpOrdem()` (coord
sempre por último). Testado no navegador com afastamento simulado (coordenação dividida entre
dois substitutos). **Pendente (usuária):** reeditar afastamentos já cadastrados da Emilly para
indicar quem assumiu a coordenação. Ver `docs/site/estrutura-html.md` (seção "Coordenação do Polo").

## Estado atual (sessão 54 — 04/11/2026)

**Implementado nesta sessão:** badge do Pedro Paiva no Calendário de afastamentos com cor fixa
`#a7f3d0` (texto `#065f46`; contorno `#059669` no Trabalho em Trânsito, `BADGE_COR_CONTORNO`) — antes
caía no mesmo verde do Miguel pela paleta dinâmica. `BADGE_PALETTE_INICIO = 8` mantém as cores de
quem segue na paleta (Thays continua azul). Conferido no navegador com dados simulados.

## Estado atual (sessão 53 — 21/10/2026)

**Implementado nesta sessão (Audiências):** (1) importação por pauta — campo `pauta` (nome do PDF
sem o número de ordem, `_audChavePauta()`); `_audSalvar()` troca só as audiências da mesma origem,
período **e pauta** do ZIP (antigas sem `pauta` casam pela vara), então um ZIP só das varas
criminais não apaga Família/Cível. (2) Nomes quebrados no Projudi: linha que começa com
DE/DA/DO/DOS/DAS/E ou tem uma palavra só continua o nome (`CONTINUA_NOME`). (3) Cabeçalho do SEEU
no formato com "PODER JUDICIÁRIO"/"Edital de"/"Data Inicial" removido. Testado com as pautas reais
de 22/10 e 26/10–01/11: só as 6 correções esperadas em relação ao parser anterior; com Firestore
simulado, Família/SEEU de outro PDF preservados e reimportação idempotente (24 = 16 + 5 + 3).

## Estado atual (sessão 52 — 21/10/2026)

**Implementado nesta sessão:** Audiências passa a importar, pelo mesmo botão/arrastar e vários de
uma vez, (1) o ZIP de **cópias integrais** (`Copia_Integral_<processo>.pdf`, pode vir em partes) e
(2) o **CSV de classificação** (`processo;DPE;observações`, DPE = SIM/NÃO/POSSÍVEL). Cópias vão
para o Storage (`audiencias-copias/{semana}/{processo}.pdf`) e aparecem como botão "📄 Cópia
integral" para todos os logados **só na semana da audiência**; na segunda seguinte são apagadas
pelo site (`_audLimparCopiasAntigas()`, admin) e pelo workflow `limpar-copias-audiencias.yml`
(`limpar-copias-audiencias.py`). Selo DPE com observações, filtro "🟢 Só DPE", coluna "DPE" no
DOCX/XLSX. Bugfix: pauta de um dia só (`…_22-10-2026_a_22-10-2026.zip`) apagava os outros dias da
semana — agora só troca o período do ZIP. Testado no navegador com Firestore/Storage simulados e
os arquivos reais de 22/10 (5 audiências, 5 classificações, 2 cópias de 25/38 MB). Ver
`docs/site/estrutura-html.md` (seção "Audiências") e `docs/firebase.md`.
**Pendente (usuária):** publicar `storage.rules` (`firebase deploy --only storage`) — sem isso o
envio de cópias é recusado. **Não apagar** o secret `FIREBASE_SERVICE_ACCOUNT` (o workflow usa).

## Estado atual (sessão 51 — 20/10/2026)

**Implementado nesta sessão:** Audiências passa a importar também as pautas do **SEEU** (VEP de
Itacoatiara, sempre criminal → 5ª/6ª DP pela paridade do dígito, inclusive processos `.4701`).
Mesmo botão/arrastar ZIP; a origem é detectada por PDF (`_audEhSeeu()`). Cabeçalho repetido das
páginas removido, nomes quebrados juntados (`_juntarPartes`), período tirado do nome do ZIP.
Campo novo `origem` (`projudi`/`seeu`) e `_audSalvar()` passa a mesclar: reimportar uma origem
troca só as audiências dela. Selo "SEEU" na tabela. Testado: 8 audiências do SEEU de 19–25/10
conferidas; 40 do Projudi idênticas ao parser anterior; no navegador com `db.collection` stubado,
Projudi→SEEU→reimportações = 38 + 8 sem perda, inclusive com dados antigos sem `origem`. Ver
`docs/site/estrutura-html.md` (seção "Audiências").

## Estado atual (sessão 50 — 15/10/2026)

**Implementado nesta sessão** (tudo testado no navegador local e enviado ao `main`):

- **Diário Oficial → Meritocracia:** a Resolução nº 40/2026-CSDPEAM (metas e critérios de
  elegibilidade do 4º trimestre, Edição 2742 de 30/09/2026) não entrava: o texto chegava ao
  Claude, mas o prompt só pedia portarias ligadas ao polo. Agora é o 5º ato de interesse geral
  (`TERMOS_RELEVANCIA_GERAL` + item (e) do prompt), categoria `meta_trimestral`, filtro
  "🎯 Meritocracia". Edição 2742 incluída à mão no JSON.
- **Diário Oficial → categorias só da lista:** a IA tinha inventado "estágio" (Portaria
  426/2026, Edição 2658), que virava botão de filtro sem rótulo. `normalizar_categorias()`
  (dentro de `filtrar_portarias_fora_do_polo()`) tira acento e descarta o que não estiver em
  `CATEGORIAS_VALIDAS`. **Categoria nova = atualizar 3 lugares:** `CATEGORIAS_VALIDAS`, lista do
  prompt e `CAT_LABELS` + `.cat-<nome>` no `index.html` (e `docs/diario-oficial-categorias.md`).
- **Diário Oficial → Estágio e Residência Jurídica:** categorias oficiais `estagio`
  ("🎓 Estágio") e `residencia_juridica` ("⚖️ Residência Jurídica"), também garantidas por regex
  no texto (`_RE_CAT_ESTAGIO` — ignora "estágio probatório" e "Presidente"; `_RE_CAT_RESIDENCIA`,
  com prioridade). Histórico migrado: 16 publicações de estágio e 6 de Residência (a da Edição
  2568 só existia como texto legado — criado o registro do Edital 1/2026-ESUDPAM).
- **Diário Oficial → limpeza (conferida pela usuária):** removidas a Portaria 78/2026-ESUDPAM
  (Edição 2711, estágio em Pauini — Polo Purus) e o Edital 5/2026-ESUDPAM (Edição 2576, estágio
  voluntário em Presidente Figueiredo).
- **Site → nome do botão:** "Designações" → "📋 Designações, Férias e Folgas" (header-nav e
  cartão da landing).
- **Site → abas em cartões:** as 5 abas internas de Designações viraram cartões com ícone, título
  e descrição (`.tab-ico`/`.tab-tit`/`.tab-desc`); ativa = gradiente azul. `showTab()` usa
  `event.target.closest('.tab-button')` (o clique pode cair num `<span>`). No celular, cartões de
  largura fixa com rolagem horizontal. Ícones: Lista de Substituições 🔄, Designações diárias 🗓️.
- **Sinos e Projeto 1 removidos** (pendência da sessão 30): saíram os 3 sinos da barra de abas,
  painéis, CSS e funções JS (`carregarNotificacoesAutomacao()` etc.), `verificar-diario-oficial.py`,
  `.github/workflows/verificar-diario.yml` e `criar-tarefa-agendada.ps1`. **Nenhum dado do
  Firestore foi tocado** (`afastamentos_admin`, `remocoes_admin`, `designacoes_cumulativas_admin`,
  `automacao_config/estado_diario` continuam lá; regras do `firestore.rules` mantidas).
  Afastamentos, remoções e designações agora são cadastrados só à mão.

- **Nova seção "🎫 Fichas do Dia"** (`#fichas`, todos os logados): gera em PDF (jsPDF) as 50
  fichas de atendimento — 25 por folha A4, 1–25 "MANHÃ · dd/mm/aa" e 26–50 "TARDE · dd/mm/aa",
  número + logo como no modelo `Fichas_de_atendimento_1a100.docx` (`docs/logo-fichas.png`). Data
  hoje/amanhã; sábado/domingo bloqueiam e sugerem a segunda. PDF conferido página a página. Ver
  `docs/site/estrutura-html.md` (seção "Fichas do Dia").

**Pendente (usuária, opcional):** ~~apagar o secret `FIREBASE_SERVICE_ACCOUNT`~~ — voltou a ser
usado na sessão 52 (limpeza das cópias de audiências). **Não** apagar `ANTHROPIC_API_KEY` (fallback do Projeto 2).

**Observação de ambiente:** nesta máquina o `.cache/ca-bundle.pem` não resolve a inspeção SSL da
rede (gRPC do Firestore falha com "self signed certificate"); para consultar o Firestore foi usado
o backup em `backups/firestore/`.

## Estado atual (sessão 49 — 14/10/2026)

**Implementado nesta sessão:** bugfix — os afastamentos do Pedro Paiva (férias 23/11–02/12, folga
03–04/12, férias 09–11/12) foram gravados com `designacoes_dp: []` e o popup do dia mostrava "—"
nas DPs. Causa: em `titulares_admin` a 6ª e a 8ª DP têm o titular como texto livre "Pedro
Henrique Pereira Paiva", e `getDPsDoDefensor()` (formulário de afastamento) compara pela chave
`pedro`. `loadTitularesFirestore()` agora passa cada `historico_titulares[].defensor` por
`_resolverDefensor()` ao carregar, convertendo em memória nomes livres que batem com o dicionário
(conserta também as outras telas que comparam por chave). Testado no navegador com
`db.collection` stubado: Pedro passa a ter 6ª e 8ª DP no período. **Pendente (usuária):**
reeditar os 3 afastamentos pelo site para escolher os substitutos. Ver `docs/firebase.md`.

## Estado atual (sessão 48 — 13/10/2026)

**Implementado nesta sessão:** no formulário "Editar/Novo Período de Plantão" saíram os 2 campos
"Rótulo (opcional)" (override manual do rótulo da portaria do período e da alteração), a pedido
da usuária. O link na coluna "Portaria" é sempre o "Edição NNNN" extraído da URL
(`_rotuloEdicaoDiario()`), igual a Viagens e Eventos; `salvarPlantaoFirestore()` grava
`portaria_numero`/`alteracao_numero` vazios, então um override antigo some quando o período é
salvo de novo. Verificado no navegador (servidor local, sem login): modal abre sem os campos e
com os links preenchidos. Ver `docs/site/estrutura-html.md` (seção "Plantão").

## Estado atual (sessão 47 — 01/10/2026)

**Implementado nesta sessão (Prestação de Contas → modal de Anexos):** (1) slots de
Justificativa e Atesto aceitam `.docx` além de PDF/imagem (aviso "📝 .docx sem assinatura";
só o último arquivo enviado fica no slot); o painel desenha o .docx com cabeçalho/rodapé.
(2) "✏️ Editar texto": edição só de texto (uma linha = um parágrafo, Enter cria parágrafo) que
regrava o `document.xml` preservando a formatação do Word (`_docxAplicarTexto()`). (3) "🧷 Baixar
anexos em 1 PDF" converte .docx em páginas (docx-preview + html2canvas, com paginação própria
`_docxPaginar()`) e põe **tudo em A4** (PDF fora do padrão/girado é redimensionado, foto é
centralizada). (4) "✨ Gerar com Claude", **só para bandeira.lkp@gmail.com** (`PC_IA_EMAIL`):
Claude lê o Recibo/NF → conferência com o cadastro feita pelo site (sem IA) com perguntas para
divergências/alertas → Claude reescreve o modelo .docx do serviço e pergunta o que faltar em vez
de inventar → .docx gravado no slot. Cadastro da despesa ganhou "CNPJ do Fornecedor" e "Modelo de
documentos" (visíveis só para ela). Chave da API em `config_privada/anthropic`, com regra própria
no `firestore.rules` (só o e-mail dela lê/grava) — **regra ainda precisa ser publicada**
(`firebase deploy --only firestore:rules`, login da usuária). Testado em Chromium headless com
Firebase e API simulados (fixtures .docx com cabeçalho/logo, NF 1340 real, declaração em
página grande, PDF girado, foto, documento de 2 páginas). Ver `docs/site/estrutura-html.md`
(Prestação de Contas) e `docs/firebase.md`.
**Bugfix no 1º uso real (mesmo dia):** a API devolveu 400 "tool_choice: type "tool" and "any" are
not supported for this model" — o Claude Sonnet 5.5 não aceita `tool_choice` forçado nem
`temperature`. `_pcIaChamar()` passou a usar `tool_choice: {type: 'auto'}` + instrução no system,
sem `temperature`, com `output_config.effort: 'medium'`, `max_tokens: 16000` (thinking adaptativo é
padrão nesse modelo) e leitura de JSON do texto como reserva. Regras do Firestore publicadas pela
usuária e confirmadas (a chave foi lida).
**Ajuste (mesmo dia):** os modelos da usuária têm grifo amarelo no que muda por despesa. O
documento gerado sai sem grifo (`_docxRemoverDestaques()`, opção `removerDestaques` de
`_docxAplicarTexto()`), e o prompt manda esses trechos entre ⟦ ⟧ para o Claude saber o que conferir.
**Ajuste (mesmo dia):** a geração também lê a Pesquisa de mercado anexada (na Justificativa) e a
Justificativa já anexada/conferida (no Atesto), para não perguntar o que já consta nelas
(`_pcIaFontesExtras()`/`_pcIaBlocosFontes()`).
**Regra (mesmo dia):** o tomador do pronto pagamento não deve assinar o atesto. Antes de gerar o
Atesto, o site exige escolher quem assina; se for o próprio tomador, a justificativa é obrigatória e
vira parágrafo no atesto (`_pcIaHtmlSignatario()`, `_pcMesmaPessoa()`, `ia_atesto_signatario`).
Signatários salvos em `config_privada/signatarios` (lista inicial: Luma, Larice Bruce Pereira, Fábio
Bastos de Souza, Emilly — `PC_IA_SIGNATARIOS_PADRAO`), escolhidos num select; "Outro" pode ser salvo na lista.

## Estado atual (sessão 46 — 30/09/2026)

**Implementado nesta sessão:** a faixa verde do modal de Anexos por despesa (`abrirModalAnexos()`)
passou a mostrar todos os dados do cadastro da despesa. O título ficou só "📎 Anexos — {tipo} nº
{número}" e, abaixo dele, `#modal-anexos-dados` (grid `.anexos-header-dados`) lista data de
emissão, fornecedor, descrição, quantidade, valor unitário, desconto (— se zero) e valor total.
Abaixo de 600px vira 2 colunas. Ajuste: padding vertical da faixa verde reduzido de 22px para 8px
só nesse modal (`#modal-anexos-overlay .form-af-header`). Testado no navegador com despesa simulada, em desktop e 375px.
Ver `docs/site/estrutura-html.md` (seção "Prestação de Contas").
Também: no PDF do Mapa Demonstrativo (`baixarMapaPDF()`), coluna "Nº" do comprovante alargada de
10mm para 15mm (cabe até 7 dígitos sem quebrar; a coluna Descrição, de largura calculada, perde 5mm).
Testado gerando o PDF com despesas simuladas (nº 32435, 137574 e 1234567 numa linha só).

## Estado atual (sessão 45 — 29/09/2026)

**Implementado nesta sessão:** em Prestação de Contas → "📚 Modelos de Documentos", o botão
"Abrir" deixou de baixar o arquivo e passou a abrir um modal (`#modal-modelo-overlay`,
`pcAbrirModelo(ref)`) que mostra o conteúdo na tela — `.docx` via docx-preview, `.xlsx`/`.xls`
via SheetJS (carregados sob demanda do jsDelivr), `.pdf` em iframe — com botões "⬇️ Baixar"
(`pcBaixarModelo()`) e "🔄 Substituir" (`pcSubstituirModelo()`, reusa o input de upload do
slot). Testado no navegador (servidor estático, `_pcModelos` simulado com .docx/.xlsx locais):
renderização dos dois formatos, download com o nome original e Substituir disparando o input
certo, sem erro no console. Ver `docs/site/estrutura-html.md` (seção "Modelos de Documentos").
Ajustes no mesmo dia: cabeçalho e rodapé do Word ocultos na visualização; e **bugfix** — o modelo
de Pesquisa de Mercado aparecia em branco porque todo o conteúdo está numa caixa de texto
(quadro do LibreOffice), que o docx-preview não desenha. `_pcDesembrulharCaixasDeTexto()` move o
conteúdo das caixas para o corpo só na visualização (arquivo baixado inalterado). Testado em
Chromium headless com docx-preview 0.3.5 e o arquivo real: antes vazio, depois formulário completo.
Também: botão ✏️ para renomear um serviço já cadastrado nos Modelos de Documentos
(`pcRenomearServicoModelo()`), mantendo os anexos. Testado no navegador com Firestore simulado.

## Estado atual (sessão 44 — 28/09/2026)

**Implementado nesta sessão:** (1) link da Edição 2736 do Diário Oficial corrigido em
`docs/diario-oficial-completo-2026.json` — a DPE trocou o arquivo e o link com sufixo `-1.pdf`
passou a dar 404 (Firestore já tinha o link certo). (2) **Bugfix:** o popup do dia no Calendário
de afastamentos (`openModal()`) só mostrava os substitutos que cobriam **aquele dia** (vinha de
`detalhesAfastamentos`, indexado por dia), enquanto a Lista de Substituições mostra todos os
substitutos/períodos do afastamento — ex.: férias do Miguel 05–16/10 com a 3ª DP dividida entre
Eliaquim (05–09) e Pedro Henrique (10–16): clicando em 05/10, o Pedro sumia. A montagem das
linhas da Lista virou o helper `_linhasSubstituicaoAfastamento(origem, reg)`, usado pelas duas
telas; o popup continua descobrindo **quais** afastamentos existem no dia pelo
`detalhesAfastamentos`, mas troca as linhas de cada um pelas do registro inteiro
(`afastamentosFirestoreMap`/`jsonEventosMap`). Itens sem ID de registro seguem como antes.
Testado no navegador com o registro simulado (dias 05 e 12/10 mostram as mesmas 4 linhas da
Lista, botões de admin preservados, sem erro no console). (3) **Ajuste visual** no modal de
editar titulares de uma DP (`_renderEntradas()`, aberto pelo ✏️ da aba Defensorias): cada card de
titular ganhou uma faixa lateral à esquerda com o nome da DP na vertical (`.tit-entry-lateral`,
`writing-mode: vertical-rl` + `rotate(180deg)`, lido de baixo para cima, fonte `0.85em`), e o conteúdo foi para
`.tit-entry-corpo`. Aproveitado para corrigir campos vazando do card em tela estreita
(`min-width: 0` em `.tit-field`, `input[type=url]` com `width: 100%`) e, abaixo de 600px, o grid
dos campos passa para 1 coluna. Testado no navegador em desktop e 375px. (4) **Bugfix na
automação do Diário Oficial:** a remoção de Pedro Henrique Pereira Paiva para a 6ª DP do Polo
(Edição 2734, 18/09, tabela do Anexo I da Portaria 1708) não foi filtrada porque o texto extraído
do PDF embaralhava as colunas das tabelas. `extract_pdf_text()` dos dois scripts agora acrescenta
as tabelas linha a linha (`_tabelas_da_pagina()`); registro da Portaria 1708 corrigido à mão no
JSON (Pedro incluído, direção do Miguel corrigida: 6ª → 3ª). Varredura de todas as edições de
2026 achou o mesmo problema na Edição 2636 (Portaria 602 — remoção de Emilly para a 5ª e de Ênio
para a 1ª DP), também corrigida à mão. Ver `docs/automacao.md`. (5) **Escala de plantão → CSV:**
a automação (Projeto 2) lê a tabela da escala de plantão do PDF sem IA
(`extrair_escala_plantao_polo()`) e grava as semanas do Polo em `plantao_polo` da edição; no
Diário Oficial do site, a edição ganha o bloco "🗓️ Escala de plantão do Polo" com o CSV
(`DD/MM/AAAA;DD/MM/AAAA;defensor;assessoria`) e o botão "📋 Copiar CSV"
(`_diarioEscalaPlantaoHtml()`/`_diarioCopiarEscala()`), pronto para Plantão → Importar CSV.
Backfill feito nas edições 2644, 2660, 2686, 2714, 2731 e 2739 (4º trimestre, 12 semanas — PDF
com colunas estreitas que partem palavras no meio, remendadas por `_texto_celula()`). Acima do CSV
aparece a portaria da escala (número + 1º inciso, `plantao_polo_portaria`, de
`extrair_portaria_escala_plantao()`); na 2739 a IA tinha inventado o número "1747" — corrigido
para 1011. As linhas passam em
`_plantaoParseCSV()` e a 2686 bate 100% com `PLANTAO_SEED_2026`. Detalhes das armadilhas do PDF
em `docs/automacao.md`. (6) **Bugfix no filtro do Diário Oficial (Projeto 2):** portarias de
deslocamento/transporte/diárias de integrante do polo trabalhando **em outro polo** entravam só
por causa do nome (caso: Edição 2739, Portarias 1744/1746 — Thays em Manacapuru/Novo Airão,
ainda com a categoria `comarca` errada). Prompt ajustado + filtro determinístico
`filtrar_portarias_fora_do_polo()` aplicado à resposta do Claude; histórico do JSON limpo com a
mesma regra (11 portarias removidas, `comarca` retirada onde não havia cidade do polo). Ver
`docs/automacao.md`. (7) **Filtro do DO (continuação):** titulares atualizados em
`designacoes-2026.json` (Ícaro inativo; Portaria 1708: Miguel 6ª → 3ª e Pedro Henrique na 6ª a partir de
01/10/2026); nomes aceitam com e sem acento; portaria só entra se o texto citar polo/cidade/integrante
(inclusive quem era titular na data), salvo atos de interesse geral definidos pela usuária
(`TERMOS_RELEVANCIA_GERAL`: DPG/Subdefensor, Ordenador de Despesas, ciclos do Adote uma Comarca,
Expandir Presença, escala de substituição entre polos). Histórico limpo: 52 portarias removidas após
conferência em lotes. (7) **Outros polos:** a Portaria 1733 (Edição 2737) entrou como "Polo
Médio" por confusão com o Polo do Médio Solimões (PDF embaralhado); prompt agora lista os outros
polos, e mais 23 portarias só de outros polos saíram do JSON (lista conferida pela usuária).
(8) **Projeto 1:** trazido para o `main` um bugfix de 19/05 esquecido no branch
`claude/practical-hamilton-ea51c1` (designação cumulativa com período definido sem o ausente
nomeado era descartada; agora infere o titular da DP). Branch e worktree antigos apagados.

## Estado atual (sessão 43 — 25/09/2026)

**Implementado nesta sessão:** 8 ajustes pontuais em Prestação de Contas, todos testados no
navegador (servidor estático, sem login real, `userRole='admin'` simulado + `db` stubado/dados
simulados, PDFs reais abertos no visualizador nativo do Chrome via `doc.output('bloburl')`).
(1) **Alinhamento dos 3 campos de data** no formulário "Novo/Editar Pronto Pagamento" — "Data Final
para Aplicação" e "Prazo de Prestação de Contas" quebravam em 2 linhas (rótulo em `text-transform:
uppercase` mais largo que a coluna do `.form-grid`), desalinhando os 3 campos em relação a "Data do
Recebimento". Classe nova `.fp-label-nowrap` (`white-space: nowrap` + fonte `0.74em`) nos 3
`.form-group` desses campos. (2) **Bugfix real: campos vazando do modal "Nova Despesa"** —
Descrição do Material/Serviço e Valor Total (campos que ocupam a linha inteira do `.form-grid`)
vazavam para fora do modal. Causa: o `<select>` "Tipo de Comprovante" tem uma opção longa ("Cupom
de máquina registradora"), e no Chrome a largura mínima de um `<select>` é baseada na opção **mais
longa da lista**, não na selecionada — como itens de CSS Grid têm `min-width: auto` por padrão
(não encolhem abaixo do conteúdo mínimo), isso forçava a coluna inteira do grid a crescer além do
modal. Corrigido com `min-width: 0` em `.form-group` (index.html:3027) — vale para **todos** os
modais de formulário do site, não só este; detalhado em `docs/site/padroes-codigo.md`. (3) **Cores
do PDF do Mapa Demonstrativo no modelo da planilha**: a usuária enviou a planilha
`MAPA_DEMONSTRATIVO (7) (5).xlsx` como referência de cores — bloco de cabeçalho (`infoRows`) e
tabela de despesas do `baixarMapaPDF()` ganharam a paleta aproximada da planilha (amarelo/Tomador,
verde/Data do Recebimento, pêssego/datas de aplicação, lilás/números de PRAZO, azul
claro/Valor Concedido do cadastro e Saldo Remanescente, verde claro/Valor Concedido do rodapé) e
`alternateRowStyles` para linhas brancas/cinzas alternadas na tabela de despesas (ajustado no item 7
abaixo, depois de um bug real). (4) **Bugfix: espaço em branco no cabeçalho da tabela do PDF** — a
barra "COMPROVANTE DE DESPESA" era desenhada só sobre Tipo/Nº/Data, deixando espaço em branco ao
lado e repetindo todos os 9 títulos de coluna na linha de baixo; reescrito como cabeçalho manual de
2 linhas (Fornecedor…Valor Total na mesma linha de "COMPROVANTE DE DESPESA", sem repetir embaixo —
como na planilha), ainda sem `colSpan`/`rowSpan` do AutoTable (bug conhecido, ver sessão 42).
(5) **Ajuste, a pedido da usuária:** as células mescladas de Fornecedor…Valor Total (item 4) ainda
tinham fundo branco e uma linha divisória visível entre a linha de cima (com o título) e a célula
em branco de baixo, parecendo 2 células separadas — a usuária pediu fundo cinza (igual a
"COMPROVANTE DE DESPESA") e a mesclagem visual de verdade. Ajustado desenhando só 3 bordas na célula
manual de cima (sem a de baixo) e usando `didParseCell` para zerar a borda do topo das mesmas 6
colunas na linha de baixo do AutoTable (`lineWidth: { top: 0, right: 0.1, bottom: 0.1, left: 0.1 }`)
— não dá pra usar `columnStyles[i].fillColor`/`lineWidth` pra isso porque afeta o corpo da coluna
também. (6) **Ajuste:** o texto desses 6 títulos (Fornecedor…Valor Total) ficava colado no topo da
célula mesclada, em vez de centralizado no espaço todo (linha de cima + linha de baixo em branco).
Corrigido escrevendo o texto só depois, no hook `didDrawCell` do AutoTable, quando já se sabe a
altura real da linha de baixo — só assim dá pra calcular o centro vertical certo.
(7) **Bugfix real:** a usuária comparou com a planilha de referência e notou que a 1ª despesa do
PDF vinha com fundo cinza, não branco (a planilha começa em branco). Causa: o `alternateRowStyles`
do jsPDF-AutoTable 3.8.4 pinta as linhas de índice **par** (0, 2, 4…), o oposto do que se esperaria
do nome. Trocado por zebrado manual num `didParseCell` (`data.row.index % 2 === 1`, só pintando as
linhas ímpares — 2ª, 4ª, 6ª despesa —, e ignorando as 3 linhas de totais no fim do `body` via
`data.row.index < despesas.length`). (8) **Ajuste:** a pedido da usuária, o cinza do zebrado ficou
mais claro (`COR_CINZA_LINHA` de `[232,232,232]` para `[242,242,242]`), mais leve que o cinza do
cabeçalho das colunas (`[217,217,217]`). (9) **Ajuste:** rodapé da tabela do PDF — Saldo
Remanescente com fundo branco; Valor Concedido com rótulo em texto verde escuro (`COR_VERDE_ESCURO`) e célula do valor com fundo
verde (`COR_VERDE`, mesmo tom da Data do Recebimento) e texto branco. (10) **Ajuste:** título do modal de Anexos por despesa (`abrirModalAnexos()`)
mostra "Descrição do Material/Serviço - Data de Emissão" entre parênteses em vez do fornecedor
(sem data, só a descrição). Ver `docs/site/estrutura-html.md` (seção "Prestação de
Contas") e `docs/site/padroes-codigo.md`.

## Estado atual (sessão 42 — 24/09/2026)

**Implementado nesta sessão:** Mapa Demonstrativo de Despesa (Prestação de Contas) atualizado para
o novo modelo de planilha da administração (`MAPA_DEMONSTRATIVO (7) (5).xlsx`). (1) Formulário do
pronto pagamento: removido o campo "Data Inicial de Aplicação" — ela é sempre igual à Data do
Recebimento (agora obrigatória); `salvarPrestacao()` grava `data_inicio_aplicacao =
data_recebimento`. Registros antigos sem `data_recebimento` caem em `data_inicio_aplicacao` via
`_pcDataRecebimento(p)`. Validação: data final ≥ recebimento e prazo de prest. de contas ≥ data
final. (2) Os 2 números da coluna "PRAZO" do Mapa são calculados (`_pcDiasInclusivos()`/
`_pcPrazos(p)`, contando o dia inicial **e** o final, a pedido da usuária): dias de aplicação
(recebimento → data final) e dias de prestação de contas (data final → prazo de prest. de
contas). Aparecem ao vivo abaixo das datas no formulário (`_pcAtualizarPrazosForm()`), no Detalhe
e no PDF. **Ajuste na mesma sessão:** o 2º prazo passou a ser só a subtração das datas
(`_pcDiasEntre()`, sem +1), igual à planilha (`D6 = D5 + C6`) — decisão da usuária depois de ser
avisada da diferença (14/11 → 24/11 = 10 dias). O 1º prazo continua inclusivo (65 dias no exemplo,
igual à planilha `D5 = D4 + (C5 − 1)`). Também na mesma sessão: "Tipo de Comprovante" da despesa
ganhou as 4 opções da planilha (Recibo, Cupom Fiscal, Nota Fiscal, Cupom de máquina registradora). (3) Nova coluna
"Desconto (se houver)" (`despesas[].desconto`, opcional, 0 em registros antigos): formulário de
despesa, tabela do Detalhe e PDF. Valor total = (valor unit. × quant.) − desconto, igual à
fórmula da planilha. (4) PDF: cabeçalho volta a ter "DATA DO RECEBIMENTO" e ganha a coluna
"PRAZO" no layout da planilha; título passa a "MAPA DEMONSTRATIVO DE DESPESAS" (plural, como na
planilha); coluna "DESCONTO (SE HOUVER)" entre Valor Unit. e Valor Total. Coluna de instruções da
planilha não foi replicada (pedido da usuária). Testado no navegador com `db.collection` stubado:
prazos 65/10 no exemplo 11/09→14/11→24/11, validação de datas, desconto recalculando o total e
gravando no payload, e PDF real gerado e conferido. Ver `docs/site/estrutura-html.md` (seção
"Prestação de Contas") e `docs/firebase.md`.

## Estado atual (sessão 41 — 23/09/2026)

**Implementado nesta sessão:** filtro de cidade na Lista de "Viagens Trimestrais" (tabela 2 de
Viagens e Eventos) — linha de botões "📍 Todas as cidades" + Itapiranga, São Sebastião do Uatumã,
Silves, Urucará e Urucurituba (`VIAGENS_CIDADES`), abaixo do filtro de ano/mês e cumulativo com
ele. Estado em `_viagensListaCidade`, trocado por `_viagensFiltrarCidade(idx)`. Não afeta o
Calendário nem a tabela 1. Testado no navegador com eventos simulados (contagem por cidade, botão
ativo, mensagem de lista vazia com o nome da cidade). Ver `docs/site/estrutura-html.md` (seção
"Viagens e Eventos").

## Estado atual (sessão 38 — 18/09/2026)

**Implementado nesta sessão:** reordenar despesas no "Mapa Demonstrativo de Despesa" (Detalhe de
Prestação de Contas) sem precisar excluir e recadastrar. Botões ⬆️/⬇️ em cada linha
(`moverDespesa(prestacaoId, idx, direcao)`, perto de `excluirDespesa()`) trocam a posição de duas
despesas no array `despesas[]` e regravam o array inteiro no Firestore, mesmo padrão já usado por
`salvarDespesa()`/`excluirDespesa()`. Não precisou de campo de ordem novo nem migração — a posição
no array já era (e continua sendo) a ordem exibida na tabela e no PDF exportado. ⬆️ desabilitado na
primeira linha, ⬇️ na última; sem `confirm()` por ser ação reversível de baixo risco. Testado no
navegador (servidor estático, `userRole='admin'` simulado + `db.collection` stubado pra não gravar
de verdade): swap de linhas reflete na tabela e no payload enviado ao Firestore, clique fora dos
limites (subir na 1ª linha / descer na última) não dispara gravação, e os botões desabilitados
recalculam certo depois de cada swap. Ver `docs/site/estrutura-html.md` (seção "Prestação de
Contas").

**Ajuste ainda nesta sessão:** reordenada a ordem fixa de exibição dos 4 slots do modal "Anexos"
por despesa (`_renderCorpoModalAnexos()`) a pedido da usuária — de Recibo/Comprovação de
mercado/Justificativa/Atesto para **Justificativa/Comprovação de mercado/Recibo/Atesto**. Só
reordenação dos blocos no template (Fotos e Outros documentos continuam depois, inalterados) —
os 4 continuam os mesmos campos (`recibo_url`, `comprovacao_mercado`, `justificativa_url`,
`atesto_url`), sem mudança de schema. Testado no navegador confirmando a nova ordem dos rótulos
no DOM do modal.

**Ajuste ainda nesta sessão:** rótulo do slot de justificativa encurtado de "Justificativa da
despesa" para só "Justificativa", com um texto explicativo menor logo abaixo do título ("Para
cada aquisição/contratação de serviços por adiantamento, contendo o registro da verificação da
existência do bem em estoque ou de contrato vigente."). Novo parâmetro opcional `descricao` em
`_slotAnexoSimples(campo, label, url, descricao)` — renderiza um `<span class="pc-anexo-slot-desc">`
dentro de um novo wrapper `<div class="pc-anexo-slot-titulo">` (flex-column) junto do rótulo, sem
afetar os outros 3 slots (chamados sem o 4º argumento). CSS novo junto de `.pc-anexo-slot-label`
(`index.html:1169`). Testado no navegador — texto aparece menor e acinzentado abaixo do título,
layout do slot continua alinhado com os demais.

**Ajuste ainda nesta sessão:** removido o `<select id="pc-mercado-tipo">` (Pesquisa de mercado /
Justificativa de ausência) do slot "Comprovação de mercado" — a usuária considerou desnecessário
ter uma seleção pra isso. Virou o mesmo padrão de título + texto pequeno do slot de Justificativa
("ou, na impossibilidade, justificativa da ausência de pesquisa."), usando a mesma estrutura
`pc-anexo-slot-titulo`/`pc-anexo-slot-desc` (só que escrita manualmente aqui, não via
`_slotAnexoSimples()`, porque esse slot tem upload próprio — `_uploadComprovacaoMercado()`, campo
`comprovacao_mercado: {tipo, url}` em vez de `{campo: url}`). O campo `tipo` nunca era lido em
nenhum outro lugar (nem no PDF, nem em `_contarAnexosPreenchidos()`) — removido de
`_uploadComprovacaoMercado()`, que agora grava só `comprovacao_mercado: { url }`. Registros antigos
que já tinham `tipo` gravado continuam com o campo no Firestore (não foi feita limpeza), só deixa
de ser gravado em novos uploads. Testado no navegador: slot renderiza sem o select, e um upload
simulado (Storage stubado) grava `comprovacao_mercado: { url }` sem erro.

**Ajuste ainda nesta sessão:** rótulo do slot renomeado de "Comprovação de mercado" para "Pesquisa
de mercado" (só o texto exibido — campo `comprovacao_mercado`, nomes de função
`_uploadComprovacaoMercado()`/`comprovacao-mercado-` do caminho no Storage continuam iguais).

**Ajuste ainda nesta sessão:** texto explicativo menor adicionado no slot "Recibo / Nota Fiscal"
("Sem rasuras e em nome da Unidade Gestora que fora concedido." — texto ajustado pela usuária
depois de uma 1ª versão mais longa, removendo a parte sobre atesto por servidor), mesmo padrão do
slot de Justificativa (4º argumento `descricao` de `_slotAnexoSimples()`). A parte removida
("por servidor que não o tomador") virou o texto explicativo do slot "Atesto" em vez de ficar no
Recibo/NF — mesmo mecanismo.

**Ajuste ainda nesta sessão:** nova biblioteca de "📚 Modelos de Documentos" (título encurtado
depois, sem o sufixo "(Justificativa/Atesto)") na página inicial de Prestação de Contas
(`#pc-lista-view`, card logo abaixo da lista de Prontos
Pagamentos) — a usuária queria manter modelos .docx de referência por categoria/serviço (ex: PJ →
lavagem de carro, passagem de lancha; Consumo → água mineral; PF → roçagem), com um modelo de
Justificativa **e** um de Atesto por serviço, sem precisar excluir/recriar pra mudar a lista. Doc
único `secoes/prestacao_contas_modelos` com 3 arrays (uma por categoria, mesmas chaves de
`PC_CATEGORIA_LABELS`) — mesmo padrão de config de seção única já usado em `secoes/plantao_info`
(`_plantaoCarregarInfo()`/`_plantaoSalvarInfo()`), carregado em `_pcCarregarModelos()` (chamado
dentro de `renderPrestacoesContas()`) e renderizado em `_renderModelosPrestacaoContas()`. Cada
serviço é `{servico, justificativa_url, justificativa_nome, atesto_url, atesto_nome}` — os dois
slots de arquivo são independentes (subir um não afeta o outro). Funções novas:
`pcAdicionarServicoModelo(categoria)` (prompt pro nome, mesmo padrão de `adicionarOutroDocumento()`),
`pcRemoverServicoModelo(categoria, idx)` (confirm + splice, mesmo padrão de `excluirDespesa()` —
não apaga arquivo já enviado do Storage) e `pcUploadModeloArquivo(categoria, idx, tipo, file)`
(reusa `_uploadParaStorage()`). Arquivos vão para
`prestacoes-contas/_modelos/{categoria}/{idx}-{tipo}-{timestamp}.ext` — cai dentro do path
`prestacoes-contas/{allPaths=**}` já admin-only em `storage.rules`, e o doc fica em `secoes/{id}`
(escrita admin-only, leitura de qualquer autenticado — mesmo nível de `plantao_info`/`adote_info`,
que também não são dados sensíveis) — nenhuma regra do Firestore/Storage precisou de redeploy.
Não mexe nos slots de Anexos por despesa já existentes (Justificativa/Atesto de cada despesa
continuam independentes da biblioteca de modelos — é só consulta/download de referência). Testado
no navegador com `db`/Storage stubados: card renderiza as 3 categorias vazias, "+ Novo serviço"
adiciona, upload marca só o slot certo como "✅ Anexado" (o outro continua "⚠️ Pendente"), e
remover serviço funciona com confirmação. Ver `docs/site/estrutura-html.md` (seção "Prestação de
Contas").

**Ajuste ainda nesta sessão:** dois modelos gerais adicionados no topo do card "Modelos de
Documentos", **fora** das categorias/serviços — "📝 Modelo de Memorando" e "📑 Modelo de Pesquisa
de Mercado" (aceita `.docx` **ou** `.xlsx`, diferente dos demais slots que só aceitam Word).
Decisão tomada via pergunta direta à usuária: Memorando não varia por serviço (é documento do
processo como um todo, igual ao "Memorando de encaminhamento" de `_renderDocumentosProcesso()`),
e Pesquisa de mercado também foi pedida como modelo único geral, não por serviço. Campos novos no
mesmo doc `secoes/prestacao_contas_modelos`: `memorando_url`/`memorando_nome`/
`pesquisa_mercado_url`/`pesquisa_mercado_nome` (irmãos dos 3 arrays de categoria, não dentro
deles). Nova função `pcUploadModeloGeral(campo, file)` (`campo` é `'memorando'` ou
`'pesquisa_mercado'`) e `_pcModeloGeralSlotHtml()` (reaproveita o CSS `.pc-anexo-slot` do modal de
Anexos por despesa, em vez do `.pc-modelo-slot` novo dos slots por serviço). Arquivos em
`prestacoes-contas/_modelos/_gerais/{campo}-{timestamp}.ext` — mesmo path-prefix admin-only, sem
redeploy. Testado no navegador: upload de Memorando marca só aquele slot como "✅ Anexado",
Pesquisa de Mercado continua "⚠️ Pendente" independente, e o `accept` do input inclui os 4 tipos
MIME de Excel além dos 2 de Word.

**Ajuste ainda nesta sessão:** modelo de Recibo adicionado, um por categoria (Consumo, Pessoa
Jurídica, Pessoa Física) — diferente de Memorando/Pesquisa de Mercado (gerais, um só no total) e
diferente de Justificativa/Atesto (por serviço individual dentro da categoria): o Recibo é
**por categoria**, aparece uma vez no topo de cada bloco (`_pcModeloReciboSlotHtml(categoria)`,
antes da lista de serviços daquela categoria). Dados em `_pcModelos.recibo` — objeto
`{pessoa_juridica: {url, nome}, consumo: {...}, pessoa_fisica: {...}}`, campo `recibo` no mesmo
doc `secoes/prestacao_contas_modelos`. Nova função `pcUploadModeloRecibo(categoria, file)` — sobe
o arquivo (só `.docx`, mesmo `PC_ACCEPT_DOCX`), clona `_pcModelos.recibo` inteiro (as 3
categorias) antes de mutar a chave da categoria alvo e salva o objeto `recibo` inteiro de volta
(mesmo cuidado de clonar-antes-de-mutar já usado em `despesas`/arrays de serviço). Path no Storage:
`prestacoes-contas/_modelos/{categoria}/recibo-{timestamp}.ext`. Testado no navegador: upload do
recibo de "Consumo" marca só aquela categoria como "✅ Anexado", "Pessoa Jurídica" continua
"⚠️ Pendente" — confirma que as 3 categorias são independentes.

## Estado atual (sessão 40 — 22/09/2026)

**Implementado nesta sessão:** visualização inline dos anexos no modal "Anexos" por despesa da
Prestação de Contas — a usuária queria ver o conteúdo do arquivo sem abrir nova guia, parecido com
anexo de e-mail. Modal alargado (`#modal-anexos-overlay` até 1200px) em duas colunas: lista de
anexos à esquerda, painel de visualização fixo à direita (`.pc-anexos-preview`). Clicar em "👁️
Visualizar" num slot (Justificativa/Pesquisa de mercado/Recibo/Atesto), numa foto da grade ou num
"outro documento" mostra o arquivo no painel (PDF em `<iframe>`, imagem em `<img>`, detectado pela
extensão da URL) com botão "⬇️ Baixar" (`fetch`+`blob`+`<a download>`, força download de verdade
mesmo em URL de outra origem) e "Abrir em nova guia" como *fallback*. O que fica selecionado é uma
chave (`_anexoPreviewCampo`, ex. `'recibo_url'`/`'foto:2'`), nunca a URL/nome literal — o painel
resolve o valor atual do Firestore a cada render, então continua certo depois de um upload
re-renderizar o modal (`_visualizarAnexoCampo()`/`_resolverPreviewAnexo()`/`_painelPreviewHtml()`
em `index.html`). Escopo combinado com a usuária: só esse modal — "Documentos do Processo" e
"Modelos de Documentos" continuam com "Abrir" (nova guia). Testado no navegador (servidor
estático, `userRole='admin'` + `db`/`storage` stubados): preview de PDF e imagem, download
disparando com nome sanitizado, painel atualizando sozinho após substituir um anexo que estava
sendo visualizado, reset do preview ao remover foto/documento com índice deslocado, e layout
empilhado em coluna única no celular (375px). Ver `docs/site/estrutura-html.md` (seção "Prestação
de Contas").

**Ajuste ainda nesta sessão:** proporção das duas colunas do modal de Anexos alterada a pedido da
usuária — lista de anexos reduzida para ~75% da largura original (`.pc-anexos-lista { flex: 3 }`),
dando mais espaço ao painel de visualização (`.pc-anexos-preview { flex: 5 }`), que era 50/50.

**Implementado ainda nesta sessão:** botão "🧷 Baixar anexos em 1 PDF" no modal de Anexos —
junta Justificativa + Pesquisa de mercado + Recibo/NF + Atesto num único PDF, nessa ordem fixa,
pulando qualquer um que não tenha anexo (`_baixarAnexosMerge()`, `_ANEXOS_ORDEM_MERGE` em
`index.html`). Precisou de uma biblioteca nova, **pdf-lib** (CDN, junto dos scripts de jsPDF) —
diferente do jsPDF já usado no site (só cria PDF novo a partir de texto/tabela), o pdf-lib copia
as páginas de um PDF já existente mantendo o conteúdo original e embute imagem como página nova,
o que permite juntar de verdade os arquivos que a usuária já anexou (não gera um PDF novo com o
conteúdo reescrito). Reaproveita `_resolverPreviewAnexo()` (já existente do preview inline) pra
resolver cada um dos 4 campos na ordem certa. Falha em 1 anexo (rede, arquivo corrompido) não
aborta o merge inteiro — só avisa em toast qual ficou de fora; só cancela de vez se nenhum dos 4
entrar no PDF final. Testado no navegador com PDFs/imagem reais gerados na hora (jsPDF + canvas
pra simular arquivo real, sem depender de rede): merge de 3 dos 4 anexos (sem Pesquisa de
mercado, replicando o caso mostrado pela usuária) gerando PDF de 4 páginas na ordem certa, caso
sem nenhum anexo (toast, sem gerar arquivo) e caso de 1 URL inválida (PDF sai só com os outros 2,
toast nomeia o que faltou). Ver `docs/site/estrutura-html.md` (seção "Prestação de Contas").

**Bug real encontrado e corrigido ainda nesta sessão:** a usuária testou o botão "Baixar anexos em
1 PDF" em produção e deu erro pros 3 anexos de uma vez ("Não foi possível juntar nenhum dos
anexos"), mesmo com a pré-visualização funcionando normalmente. Causa: o bucket do Storage
(`polo-medio-as.firebasestorage.app`) não tinha **CORS** configurado — `<img>`/`<iframe>`
carregam a URL de download normalmente (navegação de recurso, sem checagem de CORS), mas
`fetch()` em JS (usado tanto no "Baixar" individual quanto no merge) precisa que o bucket libere
explicitamente a origem do site pra JS conseguir ler a resposta. Confirmado lendo a config do
bucket (`bucket.cors` vinha `[]`) via `google-cloud-storage` com o
`firebase-service-account.json` já usado nos scripts de automação do repo. Corrigido aplicando
CORS pro bucket autorizando `https://lumabandeira.github.io` (produção) + `localhost:8123`/
`localhost:8765` (testes locais), método `GET`. Não é uma mudança de código — é config do bucket
no Google Cloud, não fica em nenhum arquivo do repositório (ao contrário de `storage.rules`).
Validado com um `fetch()` real no navegador contra um PDF de produção já existente (retornou
200 com o PDF de ~144KB, sem erro de CORS). Ver `docs/firebase.md` (seção "CORS do bucket").

**Implementado ainda nesta sessão:** arrastar e soltar arquivo (drag & drop) em todos os pontos de
upload do modal de Anexos (Justificativa/Pesquisa de mercado/Recibo/Atesto/Fotos/Outros
documentos), além do botão "Enviar" de sempre. 3 funções genéricas
(`_anexoDragOver`/`_anexoDragLeave`/`_anexoDrop(event, tipo, ref)` em `index.html`) que só
disparam a função de upload já existente certa conforme `tipo` — nenhuma função de upload mudou.
Texto "📥 ou arraste o arquivo aqui" em cada ponto pra avisar que dá pra soltar ali. Bug pego e
corrigido ainda durante o teste: o aviso de "só o 1º arquivo foi usado" (quando se solta mais de 1
arquivo num slot de arquivo único) inicialmente era sobrescrito na hora pelo toast "Enviando
arquivo..." da própria função de upload, porque os dois `mostrarToast()` rodavam no mesmo trecho
síncrono antes do 1º `await` — corrigido adiando esse aviso pra depois que a promise do upload
resolve. Rede de segurança contra `drop` fora de qualquer dropzone (que faria o navegador abrir o
arquivo numa aba, perdendo o modal): `preventDefault()` no container do modal, sem afetar as
dropzones específicas (que usam `stopPropagation()`). Testado no navegador com eventos
`drop`/`dragover`/`dragleave` sintéticos (`DataTransfer`/`File`, já que automação de navegador não
arrasta arquivo real do SO). Ver `docs/site/estrutura-html.md` (seção "Prestação de Contas").

**Ajuste estético ainda nesta sessão:** o bloco "Pendente"/"Enviar" (ou "Anexado"/"Visualizar"/
"Substituir") de cada slot de Anexos aparecia ora ao lado do título, ora embaixo dele, dependendo
do tamanho do texto do título — inconsistente entre os 4 slots. Causa: `.pc-anexo-slot-titulo`
([index.html:1169](polo-medio-amazonas/index.html:1169)) não tinha `flex-basis` definido dentro do
`.pc-anexo-slot` (flex com `wrap`), então o navegador só quebrava linha quando o título "sobrava"
espaço suficiente — dependia da largura real do texto. Corrigido com `flex: 1 0 100%` no título
(força ele a sempre ocupar a linha inteira sozinho, empurrando status+botões pra linha de baixo,
sempre juntos por causa do `justify-content: space-between` já existente no `.pc-anexo-slot`).
`.pc-anexo-slot-acoes` ganhou `flex-wrap: wrap; justify-content: flex-end` de segurança pros casos
com 2 botões (Visualizar + Substituir) em telas bem estreitas. Testado visualmente em duas larguras
diferentes de coluna — layout consistente nos 4 slots em ambas.

**Removido ainda nesta sessão:** bloco "📁 Documentos do Processo" (Memorando de encaminhamento,
Termo de Devolução, Comprovante de Devolução) do Detalhe de Prestação de Contas — a usuária disse
que nunca vai usar. Removidos `_renderDocumentosProcesso()`, `uploadDocumentoProcesso()` e o
container estático `#pc-detalhe-processo`; `_renderDetalhePrestacao()` não chama mais nada disso.
Só a UI saiu — os campos `memorando_url`/`termo_devolucao_url`/`comprovante_devolucao_url` de
`prestacoes_contas/{id}` continuam existindo no schema (zerados ao criar prestação nova em
`salvarPrestacao()`) e registros antigos que já tinham algum preenchido não foram limpos, só
deixaram de ser exibidos/editáveis — mesmo padrão de "só oculta, não migra" já usado antes (sessão
39, Recibo por categoria). Cuidado pra não confundir com `_pcModelos.memorando_url`/
`pesquisa_mercado_url` (campos de mesmo nome só na parte, mas de outra seção — biblioteca "Modelos
de Documentos" — que não foi tocada). Testado no navegador: Detalhe renderiza sem erro e sem
nenhum rastro de "Documentos do Processo" (confirmado via busca por texto na página, não só no
código). Ver `docs/site/estrutura-html.md` (seção "Prestação de Contas").

## Estado atual (sessão 39 — 21/09/2026)

**Implementado nesta sessão:** ajuste na biblioteca de "📚 Modelos de Documentos" (sessão 38) — o
slot "🧾 Modelo de Recibo" por categoria (adicionado na sessão anterior em Consumo, Pessoa
Jurídica **e** Pessoa Física) passou a aparecer **só em Pessoa Física**, a pedido da usuária.
Mudança de uma linha em `_renderModelosPrestacaoContas()`: a chamada de
`_pcModeloReciboSlotHtml(categoria)` agora é condicional a `categoria === 'pessoa_fisica'`. Os
campos `recibo.consumo`/`recibo.pessoa_juridica` continuam existindo no doc
`secoes/prestacao_contas_modelos` caso já tivessem sido preenchidos (nenhuma limpeza de dados foi
necessária — nenhum arquivo real havia sido enviado ainda nessas duas categorias), só deixaram de
ser exibidos/editáveis pela UI. Testado no navegador: card renderiza só 1 "Modelo de Recibo" na
página inteira, dentro do bloco de Pessoa Física. Ver `docs/site/estrutura-html.md` (seção
"Prestação de Contas").

## Estado atual (sessão 37 — 09/09/2026)

**Implementado nesta sessão:** destaque em vermelho da linha "Aplicação" nos cards e no Detalhe
de Prestação de Contas quando o prazo final de aplicação já venceu. Novo helper
`_pcAplicacaoVencida(p)` — `true` quando `p.data_fim_aplicacao` (`YYYY-MM-DD`) < hoje **e**
`p.status !== 'concluido'` (num pronto pagamento concluído o vencimento é esperado, não é alerta).
Quando `true`, a linha ganha a classe `.pc-aplic-vencida` (label + valor em `#ef4444`) e o sufixo
`⚠ prazo encerrado`, tanto em `_renderListaPrestacoesCards()` quanto no `.pc-info-grid` de
`_renderDetalhePrestacao()`. CSS novo junto de `.pc-card-linha` (perto de `index.html:1141`). Só
exibição — não entra no PDF nem no Firestore. Testado no navegador (servidor estático) montando o
markup exato dos dois pontos: classe aplicada, as 3 cores viram vermelho e a tag aparece só no
caso vencido-e-aberto; helper confere `true` só para vencido+aberto (não concluído, não futuro,
não sem data). Ver `docs/site/estrutura-html.md` (seção "Prestação de Contas").

## Estado atual (sessão 36 — 24/08/2026)

**Implementado nesta sessão:** 4 campos opcionais de "Unidade Gestora Concedente" (Órgão/CNPJ,
Banco, Agência, Conta) no modal "Novo/Editar Pronto Pagamento" (`prestacoes_contas/{id}`),
pré-preenchidos com os dados fixos da DPE/AM (constante `PC_UG_CONCEDENTE_PADRAO`) mas editáveis.
Também exibidos (somente leitura) no bloco de informações gerais do Detalhe — ajuste pedido
ainda na mesma sessão, depois de inicialmente restringir ao formulário. Ainda não entram no PDF.

Também removido o campo redundante "Valor Recebido" do formulário — tudo padronizado para
`valor_concedido` único (form, cards, Detalhe, PDF, cálculo de saldo), com fallback
`_pcValorConcedido(p)` para os registros antigos que só têm `valor_recebido` gravado. Os dados bancários (Banco/Agência/Conta) da Unidade Gestora Concedente saíram da exibição do
Detalhe (só "Órgão/CNPJ" continua ali) mas seguem no cadastro. E tirada a linha "Data do
Recebimento" do cabeçalho do PDF exportado (segue no formulário e no Detalhe). Ver
`docs/historico-sessoes.md` (sessão 36) e `docs/site/estrutura-html.md`/`docs/firebase.md` para
o detalhamento completo.

## Estado atual (sessão 35 — 21/08/2026)

**Implementado nesta sessão:** correção de um typo de longa data ("Karolayne" → "Karolyne",
nome da servidora Luma Karolyne Pantoja Bandeira) que só existia no seed `PLANTAO_SEED_2026`
de `index.html` — corrigido no código e nos 2 documentos já gravados em `plantao_admin` que
tinham herdado o erro (script Python pontual com `firebase-service-account.json`, sem alterar
`firestore.rules`). Também investigado por que a coleção `plantao_admin` apareceu vazia no
site (ver `docs/historico-sessoes.md` sessão 35 para o diagnóstico — conclusão: exclusão manual
fora do repositório, sem processo automático capaz disso).

Principal: cada linha da tabela de Plantão ganhou uma coluna "Portaria" com link para o
diário oficial que definiu aquele período — antes só havia um link geral fixo no topo da
página (`plantao_info`), sem diferenciar períodos alterados por portaria pontual posterior
(caso já ocorrido antes, ver histórico de substituições no Diário Oficial). 5 campos novos e
opcionais em `plantao_admin/{id}`: `portaria_numero`/`portaria_url` (portaria própria do
período, raro) e `alteracao_numero`/`alteracao_url`/`alteracao_obs` (quando a escala foi
alterada por portaria pontual — vira badge laranja "🔄" em destaque, sem mostrar a portaria
original ao lado, decisão explícita da usuária). Linhas sem portaria própria caem no link geral
(`plantaoInfoAtual`, cache síncrono de `secoes/plantao_info` — decisão para funcionar em toda
linha sem repetir leitura do Firestore). Só editável pelo formulário de 1 período — CSV/seed
continuam com os 4 campos base. `_plantaoLinkPortariaHtml()`/`_plantaoAtualizarColunaPortaria()`
em `index.html`. Testado no navegador local (servidor estático `.claude/launch.json`, sem login
real, `userRole='admin'` simulado via console) — 4 casos (sem portaria própria, com portaria
própria, com alteração, e um payload de XSS no `alteracao_obs`). O teste revelou e corrigiu um
bug real: o `title` do badge usa `esc(...).replace(/"/g, '&quot;')` (não só `esc()`), porque o
helper `esc()` do site só escapa `&`/`<`/`>` (seguro em texto de nó HTML, mas não dentro de um
atributo) — mesmo padrão já usado em `_viagensEscAttr()`.

**Ajuste ainda nesta sessão:** a usuária pediu pra adotar, no rótulo do link de portaria do
Plantão, o mesmo estilo já usado na coluna "Diário Oficial" das tabelas de Afastamentos —
ícone 📄, azul, negrito, e texto "Edição NNNN" **extraído automaticamente da URL**
(`Edicao_NNNN` no nome do arquivo), em vez de depender de o admin digitar um rótulo. Nova
função `_plantaoRotuloEdicao(url)`; os campos `portaria_numero`/`alteracao_numero` do
formulário viraram *override* opcional (só necessário se o link não seguir esse padrão de
nome — cai em "Abrir PDF"). Testado no navegador com 5 casos (extração automática nos 3
níveis de prioridade, override manual, e link sem padrão reconhecível). Ver
`docs/site/estrutura-html.md` (seção "Plantão") e `docs/firebase.md` para o detalhamento
completo.

**Bug real encontrado e corrigido ainda nesta sessão:** a usuária notou várias semanas
duplicadas na tabela de Plantão. Causa: `_plantaoImportarSeed()` só checava
`plantaoRegistros.length` (memória do navegador) antes de gravar — se o admin clicasse
"Importar dados iniciais" antes do 1º `loadPlantaoFirestore()` terminar, o array local
ainda estava vazio mesmo com períodos já existindo no Firestore, e o seed inteiro era
regravado por cima (foi exatamente o que aconteceu na reimportação desta sessão, criando
8 pares duplicados sobre os 10 períodos que já existiam). Corrigido em duas camadas: (1)
`renderPlantao()` só oferece o botão de seed depois que `plantaoCarregouUmaVez` confirma
uma leitura real do Firestore — antes mostra "carregando" em vez do estado vazio; (2)
`_plantaoImportarSeed()` revalida direto no Firestore (`.limit(1).get()`) imediatamente
antes de gravar, com trava contra duplo-clique. Dados corrigidos em produção (script
pontual com a service account, após confirmação explícita da usuária): 8 documentos
duplicados deletados (mantido sempre o original de 05/08 — dados idênticos em cada par,
conferido campo a campo antes de apagar), voltando a 13 períodos únicos. Também gravado
o link definitivo da Portaria 764/2026 em `secoes/plantao_info.url`
(https://defensoria.am.def.br/wp-content/uploads/2026/08/Portaria-no-0764-2026-GSPG-26.0.000010208-2.pdf),
que agora aparece em toda linha sem portaria própria (rótulo "Abrir PDF", já que essa URL
não segue o padrão `Edicao_NNNN`). Ver `docs/site/estrutura-html.md` (seção "Plantão").
Também preenchido `portaria_url` nos 13 períodos com a Edição 2696/2026 (quem publicou a
maioria da escala, informado pela usuária) via script pontual — ação de dado, sem mudança
de código.

**Ajuste:** usuária ficou preocupada que o "Importar CSV" (única via prevista
pra adicionar escalas futuras) não tinha como registrar o link do Diário Oficial — ficaria
sempre dependendo do link geral da seção, que fica desatualizado a cada nova edição. Adicionado
campo opcional "Link do Diário Oficial" no topo do modal de CSV, aplicado a todos os períodos
daquele lote (`_plantaoConfirmarImportacaoCsv()`) — cenário comum é uma edição publicar várias
semanas de uma vez, então um campo por lote (não por linha do CSV) evita ter que editar o texto
manualmente pra incluir a URL em cada linha. Ver `docs/site/estrutura-html.md` (seção "Plantão").

**Agrupamento por lote:** usuária vai empilhar mais escalas na mesma coleção com o tempo (4º
Trimestre 2026, depois 1º Semestre **ou** 1º Trimestre de 2027 — a administração decide o
formato a cada vez) e queria poder nomear/separar cada leva na tabela, em vez de uma lista única
achatada. Novo campo opcional `lote_nome` (texto livre) em cada período, preenchido pelo
formulário de 1 período (pré-preenche com o lote do período mais recente já cadastrado) e pelo
CSV (campo único por lote, mesmo padrão do link). `renderPlantao()` agrupa por `lote_nome`
(`_plantaoAgruparPorLote()`): um bloco por lote, ordenados pelo maior `data_inicio` de cada
grupo decrescente (lote mais recente no topo — decisão da usuária), badge "🔵 atual" no grupo
que contém a data de hoje, botão "✏️ renomear" (admin) que atualiza `lote_nome` em todos os
períodos daquele grupo de uma vez (mesmo padrão de edição inline de `_plantaoEditarInfo()`) —
também decisão da usuária, pra não precisar corrigir um nome período a período. `PLANTAO_SEED_2026`
passou a gravar `lote_nome: '3º Trimestre 2026'` em cada item (constante `PLANTAO_SEED_2026_LOTE`).
Testado no navegador com 2 lotes + 1 sem lote + 1 com payload de XSS/aspas no nome: ordem dos
grupos, contagem, badge "atual", pré-preenchimento do formulário, reset do campo do CSV, e o
`renomear` monta corretamente a lista de IDs a atualizar sem gravar de verdade. Backfill dos 13
períodos já existentes com `lote_nome: "3º Trimestre 2026"` já executado (script pontual). Ver
`docs/site/estrutura-html.md` (seção "Plantão") e `docs/firebase.md`.

**Bug de segurança real encontrado e corrigido ainda nesta sessão:** ao explorar Viagens e
Eventos pra estender o mesmo padrão de link (ver próximo item), percebi que os 3
`href="${esc(url)}"` de `_plantaoLinkPortariaHtml()` (Plantão) usavam só `esc()` — que só escapa
`&`/`<`/`>`, não aspas. Testado e confirmado explorável: uma URL com aspas + `onmouseover=...`
quebrava o atributo `href` e o handler disparava ao passar o mouse. Os testes anteriores desta
sessão só tinham coberto o `title` do badge de alteração (`alteracao_obs`), não os próprios
`portaria_url`/`alteracao_url`. Corrigido com um novo helper genérico `_escAttr(s)` (=
`esc(s).replace(/"/g,'&quot;')`) nos 3 pontos, e `_plantaoRotuloEdicao()` renomeada pra
`_rotuloEdicaoDiario()` (sem prefixo de seção, já que passou a ser usada por Viagens e Eventos
também). Testado de novo com o mesmo payload — não dispara mais.

**Extensão pra Viagens e Eventos:** usuária mostrou a tela de "Importar Períodos via CSV" do
Plantão (chip de referência) e o modal "Editar Afastamento" (mostrando os campos "Processo"
SEI/SGI + número, e "Número da Portaria"/"Link do Diário Oficial" por substituto) como
inspiração, e pediu os mesmos 3 campos em Viagens e Eventos: seletor SEI/SGI + número de
processo, link do Diário Oficial, e número da portaria. Adicionados 4 campos opcionais nas duas
coleções (`viagens_tabela1_admin`/`viagens_tabela2_admin`): `processo_tipo`/`processo_numero`
(mesmo padrão do campo "Processo" de Afastamentos, `index.html:3958`) e
`portaria_numero`/`portaria_url` (mesma convenção de Plantão/Afastamentos/Remoções — reaproveita
`_rotuloEdicaoDiario()` recém-renomeada). Novo bloco no formulário
(`#viagens-form-overlay`), populado/lido em `_viagensAbrirForm()`/`_viagensSalvarEvento()`.
Renderização: `_viagensProcessoHtml(ev)`/`_viagensPortariaHtml(ev)`, novas colunas "Processo" e
"Portaria" na Lista (`_viagensRenderLista()`, colspan do estado vazio ajustado) e uma linha extra
compacta no modal de detalhe do dia do Calendário (`_viagensAbrirDiaModal()`) — não adicionado ao
`title` do hover da barra do calendário (`_viagensDetalheEvento()`), julgado baixo valor pra um
tooltip curto. Testado no navegador: 3 eventos simulados (sem processo/portaria, com dados
normais, e com payloads de XSS/aspas em `processo_numero`/`portaria_numero`/`portaria_url`) —
nenhum disparo mesmo simulando hover em todos os elementos da linha, campos do formulário
populam/resetam corretamente, e a linha extra aparece certo no modal do dia. Ver
`docs/site/estrutura-html.md` (seção "Viagens e Eventos") e `docs/firebase.md` para o
detalhamento completo.

**Ajuste (mesmo dia):** usuária pediu pra tirar o campo "Número da Portaria" do formulário de
Viagens, deixando só o link — a tabela deve sempre mostrar o rótulo extraído automaticamente da
URL. Removido `portaria_numero` de Viagens (HTML do form, `_viagensAbrirForm()`,
`_viagensSalvarEvento()`); `_viagensPortariaHtml(ev)` simplificada pra sempre usar
`_rotuloEdicaoDiario(ev.portaria_url)`, sem override manual — diferente de Plantão, que manteve
o campo de override por decisão anterior da usuária. Testado: campo some do form, tabela mostra
"📄 Edição NNNN" corretamente.

## Estado atual (sessão 34 — 19/08/2026)

**Implementado nesta sessão:** reformulação de "🧳 Viagens e Eventos" (sessão 33) em duas
sub-abas — 📅 Calendário e 📋 Lista, lendo a mesma fonte de dados. Trocado o modelo de dados
da v1 (doc único `secoes/viagens_tabela{1,2}` com array de linhas em texto livre) por
coleções (`viagens_tabela1_admin/{id}`, `viagens_tabela2_admin/{id}`, um doc por evento) com
`data_inicio`/`data_fim` reais — só assim o Calendário consegue posicionar cada evento nos
dias certos. O Calendário mostra as duas tabelas juntas num único grid mensal, cada evento
como uma **barra colorida contínua** ao longo de todo o intervalo de datas (não precisa clicar
pra ver do que se trata — rótulo no primeiro dia, hover mostra o detalhe completo), com
empilhamento automático (algoritmo de "lanes") quando dois eventos se sobrepõem no tempo.
Clicar em qualquer dia abre modal com os eventos daquele dia + botões de adicionar (um por
tabela) com data pré-preenchida. A Lista passou a ordenar automaticamente por data (decisão da
usuária: trocou o inserir/excluir-linha-em-qualquer-posição da v1 por isso, já que agora tem
datas reais) e ganhou filtro por mês + "Ano todo". Cor da seção trocada de roxo → rosa/coral →
cinza-grafite (paleta final, a pedido da usuária, aplicada em botão/cabeçalhos/bordas de forma
consistente). `firestore.rules` recebeu `viagens_tabela1_admin`/`viagens_tabela2_admin`
(admin-only write) — **publicado em produção** via `firebase deploy --only firestore:rules`
(login interativo da usuária, `bandeira.lkp@gmail.com`; a service account do repo não tinha
permissão pra isso). Testado no navegador via console (sem login real): renderização do calendário com
lanes/barras contínuas, modal de dia, formulário com pré-preenchimento e alternância de campos
por tabela, validação de datas, filtro de lista, troca de sub-abas, e escaping seguro (inclusive
em atributos `title`). Ver `docs/site/estrutura-html.md` (seção "Viagens e Eventos") e
`docs/firebase.md` para o detalhamento completo.

**Implementado sessão 33 (19/08/2026):** primeira versão de "🧳 Viagens e Eventos" (nav + landing, logo após
Adote, botão visível a todos os usuários logados — só a edição é admin-only). Duas tabelas
independentes (`VIAGENS_TABELAS[1]`/`[2]` em `index.html`): "Eventos e Próximas Viagens
Previstas" (Data/Membro/Motivo) e "Viagens Trimestrais" (Local/Data/Motivo/Membro), seed
inicial extraído do PDF fornecido pela usuária. Padrão novo no site: linhas guardadas como
array ordenado `linhas:[{id,celulas:[...]}]` (não o mapa `ROW_COL` de Atribuições/Adote,
porque é preciso inserir/excluir linha em **qualquer posição, exceto o cabeçalho**) e célula em
modo edição é `<textarea>` puro (sem RTE) em vez de `contentEditable` — decisão explícita da
usuária por "texto pré-formatado" simples. Cada linha ganha ➕ inserir-acima / 🗑️ excluir no
modo edição; `_viagensColetar()` sincroniza os `<textarea>` visíveis antes de qualquer
inserir/excluir, então editar uma linha e depois inserir/excluir outra não perde o que já foi
digitado. Testado no navegador (sem login real — verificação via console simulando
`userRole='admin'`): renderização das duas tabelas, entrar/sair modo edição, inserir acima,
excluir com confirmação, cancelar restaura snapshot original, e escaping contra
HTML/script injection na célula. `firestore.rules` não precisou de alteração — `secoes/{id}`
já cobre escrita admin-only genericamente. Ver `docs/site/estrutura-html.md` (seção "Viagens e
Eventos") e `docs/firebase.md` para o detalhamento completo.

**Implementado sessão 32 (09/08/2026):** bugfix real de duplicação de afastamentos no popup de
detalhe do dia (`_afastamentosAplicarCache()` não limpava as entradas do Firestore em
`detalhesAfastamentos` antes de remesclar — corrigido); filtro por mês em Lista de
Substituições (mesmo padrão visual de Designações Diárias/Escala Semanal, escopado pra não
interferir nos outros); ajustes de estética/nomenclatura na navegação a pedido da usuária
(Plantão laranja, Escala Semanal com o vermelho que era do Plantão, "Designações semanais"
→ "Designações diárias" e "Calendário" → "Calendários de afastamentos", reordenação de
abas, nova descrição do card Designações, removido contador "Total de Defensores"); botão
"Prestação de Contas" agora também no header-nav (antes só na landing). Ver
`docs/site/estrutura-html.md` e `docs/historico-sessoes.md` (sessão 32) para o
detalhamento completo.

**Implementado sessão 31 (09/08/2026):** nova seção "📋 Escala Semanal" (nav + landing, logo após
Atribuições) — tabela somente leitura de Atendimento/Audiência de Família, Cível e Criminal,
Plantão e as duas UDIS, uma linha por semana. **100% derivada de fontes já existentes** (mesma
lógica de `DPS_CONFIG`/`getWeekGroup()` de Designações Semanais + `getResponsibleForDPOnDay()` +
`plantao_admin`) — sem Firestore próprio, sem edição direta na tabela. Segmenta dia a dia dentro
da semana quando o responsável muda no meio dela. Ver `docs/site/estrutura-html.md` (seção
"Escala Semanal") e `docs/historico-sessoes.md` (sessão 31) para o detalhamento completo.

Também nesta sessão: nova linha "Audiências" na tabela de Atribuições (texto do Anexo I da
Resolução 013/2023, depois resumido); dois bugfixes de titularidade — `_atrResolverDefensor()`
mostrava titulares livres (nomes fora do dicionário `defensores`) como vaga por engano, e
`getTitularForDPOnDay()` reexibia ex-defensores como titulares atuais quando havia lacuna no
`historico_titulares` sem entrada de vaga explícita (afeta Designações Semanais e Escala
Semanal). Ver `docs/firebase.md`.

**Implementado sessão 30 (04/08/2026):** nova seção "🚨 Plantão" (nav + landing) com a escala de plantão
do Polo do Médio Amazonas, extraída da Portaria nº 764/2026-GSPG/DPE/AM. Lista dinâmica em
`plantao_admin/{id}` (não tabela fixa) — cadastro via formulário de 1 período ou colando texto
CSV em lote (parsing 100% local), **sem IA e sem automação de PDF** por decisão explícita da
usuária, já que os sinos de notificação existentes não têm se mostrado confiáveis. Campo de
descrição/link da portaria editável (`secoes/plantao_info`). Descoberta importante: commitar
`firestore.rules` não publica a regra — precisa `firebase deploy --only firestore:rules`. Ver
`docs/historico-sessoes.md` (sessão 30) para o detalhamento completo.

**Implementado sessão 29 (04/08/2026):** novo tipo "💻 Trabalho em Trânsito" no formulário "Novo Afastamento" da
aba Calendário (`abrirFormAfastamento`/`salvarAfastamentoFirestore`, mesma coleção
`afastamentos_admin/{id}`, campo `tipo: 'trabalho_remoto'` — é um tipo de trabalho remoto, o valor
interno não mudou, só o rótulo exibido). Diferente dos demais tipos, **não é
tratado como ausência**: não exige/mostra substituto (seção "Defensorias Afetadas" fica oculta),
não entra em `afastamentos[ano][mes][dia]` (o que faz "Designações semanais" tratar o titular como
ausente) e é filtrado fora de "Lista de Substituições" e "Resumo de Afastamentos". Só afeta a aba
Calendário: badge transparente com contorno tracejado (nova estrutura `trabalhoRemoto[ano][mes][dia]`
+ mapa `defensorColors`), em vez do badge sólido normal, e aparece no popup de detalhe do dia (onde
pode ser editado/excluído normalmente). Ver detalhamento completo em
`docs/site/estrutura-html.md` (seção "Trabalho em Trânsito"). Ainda não testado em produção com
Firebase real — só verificado que o `index.html` carrega sem erro de sintaxe/console.

**Implementado sessão 28 (31/07/2026):** correção do nome completo do Defensor Eliaquim, que estava sem o
sobrenome "Santos" ("Eliaquim Antunes de Souza" → "Eliaquim Antunes de Souza Santos") em
`index.html`, `docs/designacoes-2026.json`, `docs/escalas/ferias-folgas-2026.md` e
`docs/regras/ausencias.md`. Commit `7340fb9`. As transcrições do Diário Oficial
(`docs/diario-oficial-completo-2026.json`/`.md`) não foram alteradas por serem citação literal do
texto oficial publicado.

Ao corrigir também os titulares da 3ª/4ª/9ª DP pelo site, o campo "Nome do defensor" do modal
"Titulares por DP" não reconheceu o texto digitado como a chave `eliaquim` (JSON ainda em cache no
navegador no momento do salvamento) e gravou como texto livre no Firestore — o card do Eliaquim em
"👥 Defensores Públicos" ficou com o nome certo mas sem o seletor 🟢 Membro / ⚪ Ex-membro. Mecanismo
documentado em `docs/firebase.md` (`_resolverDefensor()`). **Resolvido:** usuária regravou o nome
nas 3 DPs com o cache já atualizado — seletor voltou a aparecer normalmente.

**Implementado sessão 27 (30/07/2026):** controle de admin para marcar/reativar um defensor como ex-membro
diretamente pelo site (seção "👥 Defensores Públicos"). Antes, só existia edição de titularidade
por DP (`titulares_admin`); o status geral do defensor (ativo/ex-membro, usado para separar as
listas) só vinha do campo `ativo` do JSON estático `docs/designacoes-2026.json`, sem forma de
alterar pela interface. Agora há override em `defensores_admin/{defKey}` (Firestore), carregado
por `loadDefensoresAdminFirestore()` e gravado por `alterarStatusDefensor()`. Só se aplica a
defensores com chave no dicionário `defensores` — titulares "livres" continuam com o comportamento
automático já existente. Na UI é um `<select>` de status (🟢 Membro / ⚪ Ex-membro, função
`statusDefensorSelectHtml()`) — trocado do desenho inicial em botão porque um botão "Ex-membro"
num card de membro ativo dava a impressão de que ele já era ex-membro. `firestore.rules` (regra de
`defensores_admin`) já publicada no Console e testada em produção com o Ícaro (marcado como
ex-membro pela Luma com sucesso). Ver `docs/firebase.md` e `docs/site/estrutura-html.md`.

**Também nesta sessão:** sincronizada a documentação com a saída real do Ícaro do polo (último dia
01/06/2026, 3ª DP) — `docs/defensores/icaro.md` (agora ex-membro), `docs/defensores/eliaquim.md`
(cobertura cumulativa da 3ª DP desde 02/06/2026, além da 9ª DP que já cobria) e
`docs/defensorias/lista-completa.md`. **Pendente:** número de portaria/memorando da designação
cumulativa do Eliaquim na 3ª DP, e a titularidade da 3ª DP em `titulares_admin` no Firestore ainda
precisa ser corrigida pelo site (o status 🟢/⚪ não mexe em DP — isso é editado separadamente em
"Titulares por DP").

**Implementado sessão 26 (06/07/2026):** seção "💰 Prestação de Contas" (admin-only) — prontos
pagamentos por tomador (máx. 2 abertos simultâneos, categorias `consumo`/`pessoa_juridica`/`pessoa_fisica`
distintas entre si), Mapa Demonstrativo de Despesa com totais automáticos, anexos por despesa
(Recibo/NF, comprovação de mercado, justificativa, atesto, fotos, outros documentos) com upload
para Firebase Storage, e exportação do Mapa Demonstrativo em PDF A4 paisagem (jsPDF + AutoTable).
Storage ativado (upgrade pra plano Blaze) e `storage.rules`/`firestore.rules` publicadas no
Console. Tudo testado e validado com dados reais.

**O que falta implementar:**
- Cadastrar os outros 36 usuários restantes no Firebase (1 admin + 35 viewers)
- Dados privados da equipe (WhatsApp, contatos internos)
- **Bugfix pendente:** o mesmo bug de duplicação por clique-prematuro no seed do Plantão (corrigido
  na sessão 35 — ver `plantaoCarregouUmaVez` / revalidação direta no Firestore em
  `_plantaoImportarSeed()`) também existe em Viagens e Eventos: `_viagensImportarSeed(n)`
  (`index.html:9911-9932`) e o botão de seed em `renderViagensEventos()` só checam
  `_viagensEventos[n].length` (estado em memória), sem confirmar com uma leitura real do
  Firestore antes de gravar — mesma janela de corrida que causou a duplicação real no Plantão.
  Ainda não corrigido.

Para o histórico completo do que foi implementado → `docs/historico-sessoes.md`

---

## Regras Críticas

- **Arquivo único:** existe apenas um `index.html` na raiz. Nunca duplicar.
- **Alternância semanal:** Grupo A e Grupo B alternam toda semana sem exceção.
- **Destaques apenas em dias úteis:** nunca aplicar classes `itacoatiara` ou `silves` em sábados/domingos.
- **Máximo 2 defensores ausentes** ao mesmo tempo; mínimo 3 ativos.
- **Nunca editar seções do Firestore diretamente no HTML** — o conteúdo vem do Firestore e sobrescreve o HTML padrão ao carregar.
- **Fonte de verdade para afastamentos:** Firestore (`afastamentos_admin`). JSONs são a base; Firestore tem prioridade.

---

## Encerramento de sessão (ordem obrigatória)

1. Atualizar arquivos `docs/` afetados pela sessão
2. Atualizar este CLAUDE.md (seção "Estado atual" + número/data da sessão)
3. Commitar tudo junto
