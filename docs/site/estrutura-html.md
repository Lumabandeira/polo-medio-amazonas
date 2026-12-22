# Estrutura do Site (index.html)

> Atualizado em 09/08/2026 — reflete sessões 1–32

## Arquivo Único

Existe apenas **um** `index.html` na raiz do projeto. Para publicar no GitHub Pages, usar este mesmo arquivo.

## Autenticação (Firebase Auth)

Ao carregar, um overlay cobre toda a tela até o login. Após autenticar:
- **Admin:** vê badge `ADMIN` + botões ✏️ Editar nas seções editáveis
- **Viewer:** vê o site normalmente, sem botões de edição

## Seções Principais (navegação via landing page)

| Botão na Landing | ID da seção | Função JS |
|-----------------|-------------|----------|
| ⚖️ Atribuições | `#atribuicoes` | `showSection('atribuicoes')` |
| 📋 Escala Semanal | `#escala-semanal` | `showSection('escala-semanal')` → `renderEscalaSemanal()` |
| 📋 Designações, Férias e Folgas (nome desde a sessão 50) | `#designacoes` | `showSection('designacoes')` |
| ⛱️ Férias Equipe | `#equipe` | `showSection('equipe')` |
| 🏘️ Adote | `#adote` | `showSection('adote')` |
| 🧳 Viagens e Eventos | `#viagens-eventos` | `showSection('viagens-eventos')` → `renderViagensEventos()` |
| 🚨 Plantão | `#plantao` | `showSection('plantao')` → `renderPlantao()` |
| 📰 Diário Oficial | `#diario` | `showSection('diario')` |
| 🎫 Fichas do Dia | `#fichas` | `showSection('fichas')` → `renderFichas()` (sessão 50) |
| 💰 Prestação de Contas | `#prestacao-contas` | `showSection('prestacao-contas')` — **admin-only**. Tem botão tanto na landing (`#btn-prestacao-contas`) quanto no header-nav (`#header-btn-prestacao-contas`, ao lado de Diário Oficial, largura reduzida com texto em 2 linhas pra caber na barra); ambos ficam `display:none` para viewers e são mostrados/ocultados juntos na mesma checagem de admin. |

## Abas dentro da seção Designações (`#designacoes`)

Ordem na barra (sessão 32): Defensorias · Calendários de afastamentos · Lista de Substituições · Resumo de Afastamentos · Designações diárias.

| ID da aba | Nome | Função de render |
|-----------|------|-----------------|
| `defensorias` | 📋 Defensorias — "Titulares e designações de cada DP" | `renderDefensorias()` |
| `calendario` | 📅 Calendários de afastamentos — "Férias, folgas e licenças no mês" | `renderCalendar()` |
| `lista-substituicoes` | 🔄 Lista de Substituições — "Quem substitui quem" | `renderListaSubstituicoes()` — tem filtro por mês próprio (ver abaixo) |
| `detalhes` | 📊 Resumo de Afastamentos — "Totais por defensor" | `renderDetalhesAfastamentos()` |
| `designacoes-periodo` | 🗓️ Designações diárias — "Quem atende cada DP, dia a dia" | `renderDesignacoes()` — nome do id no código não mudou (só o rótulo visível), continua `designacoes-periodo` |

> ⚠️ A aba "Tabela Completa" foi **removida** em sessão anterior. O Calendário Visual é a aba principal de ausências.

### Filtro por mês em Lista de Substituições (sessão 32)

Antes a lista só criava uma seção por mês para os que tinham registro, tudo em rolagem
contínua. Agora `renderListaSubstituicoes()` sempre gera as 12 seções (`.month-section`,
id `ls-month-{mês}`), com botões de filtro (`#ls-filter-container`, mesma classe visual
`.month-filter-btn` das outras duas grades de mês do site) que mostram só o mês
selecionado — meses sem registro exibem uma mensagem em vez de sumir da navegação.

- `filterListaSubstituicoesByMonth(mes)` busca apenas dentro de `#lista-substituicoes-container`
  e `#ls-filter-container` — não interfere no filtro de Designações Diárias
  (`filterByMonth`, global) nem no da Escala Semanal (`filterEscalaByMonth`, escopado a
  `#escala-content`). Os três reaproveitam as mesmas classes CSS mas nunca se enxergam.
- `filtroListaMes` (variável global, padrão = mês atual) guarda a seleção e **persiste**
  quando o filtro "Filtrar por DP" muda (o dropdown já existente, `filtroListaDP`) —
  trocar de DP não volta pro mês padrão.

## Abas de "Designações, Férias e Folgas"

Desde a sessão 50 cada aba é um cartão `.tab-button` com três `<span>`: `.tab-ico` (emoji),
`.tab-tit` (nome) e `.tab-desc` (descrição curta, tabela acima). Inativa = fundo branco e borda
azul-clara; ativa = gradiente azul (mesmo do botão do topo); hover sobe 2px. No celular
(≤768px) os cartões têm largura fixa (132px / 118px) e a barra rola na horizontal.

- `showTab()` marca a aba com `event.target.closest('.tab-button')` — o clique pode cair num
  `<span>` interno, e `event.target` sozinho não pintaria o cartão.
- `showSection()` reativa a aba pelo `onclick` do botão, sem depender do texto.
- O botão `#tab-btn-diario` (📰 Diário Oficial) continua no HTML, mas fica oculto nessa barra.
- Os 3 sinos de notificação que ficavam entre os cartões foram removidos na sessão 50 (ver
  `docs/automacao.md`).

**Ano de referência (sessão 66, 10/12/2026):** barra `#desig-ano-bar` logo abaixo das abas, só
nesta seção (`showSection()`/`showLanding()` escondem nas outras). Um único ano (`desigAno`,
guardado em `sessionStorage['pma-desig-ano']`) vale para todas as abas, menos Defensorias; anos oferecidos de 2026 até
o ano seguinte ao atual (`_desigAnosDisponiveis()`). `setDesigAno(ano)` redesenha tudo. Mês aberto
por padrão: o mês atual no ano corrente, janeiro nos demais (`_desigMesPadrao()`).
- **Defensorias não usa o ano:** a barra fica oculta nessa aba (`_mostrarDesigAnoBar()`), e a
  tabela "Designações Atuais ({ano de hoje})" mostra só o titular vigente hoje (+ "A partir de…"
  quando há designação futura). A usuária pediu assim em 10/12/2026, depois de ver a versão por ano.
- **Calendário:** os botões 2026/2027 próprios saíram; "Próximo mês" em dezembro troca o ano da seção.
- **Lista de Substituições / Resumo de Afastamentos:** só registros que tocam o ano
  (`_recorteNoAno()`); o que começou no ano anterior entra em janeiro com "continua de {ano}".
  Botões de mês mostram a quantidade. Resumo ganhou chips com o total de dias por tipo no ano.
- **Designações diárias:** semanas de `_semanasDoAno(ano)` — 1ª semana começa no dia seguinte ao
  recesso de janeiro; grupo A/B pela segunda-feira (`getWeekGroup`, contínuo desde 05/01/2026).
- **Grupos A/B por período:** destaque e pares da Escala usam `_grupoDaDP(dp, data)` (nunca
  `dp.group` direto) — em 2027+ Grupo A = ímpares (1ª, 3ª, 5ª, 11ª) e B = pares (2ª, 4ª, 6ª, 12ª) (`GRUPOS_A_PARTIR`).

**Recesso forense** (mesma constante `RECESSOS_FORENSES` da Escala Semanal, `_recessoDoDia()`):
- Designações diárias (`generateWeekTableHTML()`): o dia do recesso tem cabeçalho "⚖️ Recesso" e
  todas as DPs mostram "⚖️ Recesso" (`.recesso-cell`, cinza, sem destaque de alternância); a
  semana que toca o recesso ganha aviso abaixo do título (`.recesso-aviso-semana`).
- Calendários de afastamentos (`renderCalendar()`): dia do recesso com fundo cinza
  (`.dia-recesso`) e etiqueta "⚖️ Recesso" (`.recesso-badge`), sem tirar os badges de afastamento.
  Só exibição — não entra em `afastamentos[]` nem muda o clique do dia.

## Diário Oficial — ano

Barra "📆 Ano" (`#diario-ano-btns`, `diarioAno`/`setDiarioAno()`, `sessionStorage['pma-diario-ano']`)
desde 11/12/2026. O JSON continua **um arquivo só** — `docs/diario-oficial-completo-2026.json`,
apesar do nome — e a automação (`verificar-diario-completo.py`) acrescenta nele as edições de 2027
(a numeração das edições é contínua, não recomeça no ano). A tela guarda o JSON inteiro em
`_diarioDados` e mostra só as edições cujo `data` começa com o ano escolhido; título
(`#diario-titulo`) e os 3 contadores também são do ano. Ao trocar de ano, busca e categoria
continuam (a categoria volta para "Todos" se não existir no ano). Ano sem edições: mensagem.

## Diário Oficial — filtros por categoria

Os botões de filtro são montados a partir das categorias presentes no JSON; rótulo em
`CAT_LABELS` e cor em `.cat-<categoria>`. Categoria sem rótulo apareceria com o nome cru — por
isso a automação só aceita as da lista (`CATEGORIAS_VALIDAS`, ver `docs/automacao.md`). Rótulos
adicionados na sessão 50: `meta_trimestral` → 🎯 Meritocracia, `estagio` → 🎓 Estágio,
`residencia_juridica` → ⚖️ Residência Jurídica. Definições em `docs/diario-oficial-categorias.md`.

## Fontes de Dados no JavaScript

| Variável global | Origem | Uso |
|----------------|--------|-----|
| `jsonDesignacoes` | `docs/designacoes-2026.json` | defensores, DPs, historico_titulares |
| `jsonAfastamentos` | `docs/afastamentos-2026.json` | eventos base de afastamentos |
| `afastamentos[ano][mes][dia]` | JSON + Firestore mesclados | badges no calendário |
| `detalhesAfastamentos[ano][mes][dia]` | JSON + Firestore mesclados | modal de detalhes — `_afastamentosAplicarCache()` (sessão 32) limpa as entradas de origem Firestore (`item.firestoreId`) antes de remesclar, pra função ser segura mesmo se rodar mais de uma vez na sessão (antes duplicava linhas no popup do dia) |
| `afastamentosFirestoreMap` | `afastamentos_admin` | registros criados via admin |
| `trabalhoRemoto[ano][mes][dia]` | `afastamentos_admin` (`tipo:'trabalho_remoto'`) | badge transparente no calendário — não é ausência |
| `equipeAfastamentos[ano][mes][dia]` | `afastamentos_equipe` | calendário Férias Equipe |
| `defensorNames` | construído de `jsonDesignacoes.defensores` | labels de badge |
| `defensorColors` | construído de `jsonDesignacoes.defensores` em `buildDefensorNames()` | cor hex por defensor, usada no contorno do badge de trabalho remoto |

## Nomes/Chaves dos Defensores Ativos

| Nome completo | Chave JSON | Badge cor |
|---------------|-----------|----------|
| Ênio Jorge Lima Barbalho Junior | `enio` | paleta dinâmica |
| Thays Lidianne Campos de Azevedo Pereira | `thays` | paleta dinâmica |
| Ícaro Oliveira Avelar Costa | `icaro` | `#3b82f6` (azul) |
| Eliaquim Antunes de Souza Santos | `eliaquim` | `#f97316` (laranja) |
| Emilly Bianca Ferreira dos Santos | `emilly` | `#f43f5e` (vermelho-rosa) |
| Miguel Eduardo de Azevedo Martins Filho | `miguel` | `#10b981` (verde-esmeralda) |
| Pedro Henrique Pereira Paiva | `pedro` | `#a7f3d0` (verde-claro, texto `#065f46`) |

> A paleta dinâmica começa sempre no índice 8 (`BADGE_PALETTE_INICIO`), mesmo com mais defensores
> em `BADGE_CSS_KNOWN` — assim fixar a cor de alguém não troca a cor de quem usa a paleta (Thays, Ênio…).
> `BADGE_COR_CONTORNO` dá uma cor mais escura para o badge tracejado de Trabalho em Trânsito quando
> o fundo do badge normal é claro demais para servir de texto.

## Seções Editáveis pelo Admin (Firestore)

| Seção | doc Firestore | Mecanismo |
|-------|--------------|----------|
| Férias/Folgas/Licenças dos Membros | `secoes/ferias_folgas` | contentEditable + RTE |
| Atribuições — células da tabela | `secoes/atribuicoes_celulas` | contentEditable por TD + RTE |
| Atribuições — link da resolução | `secoes/atribuicoes_resolucao` | form inline |
| Adote — cabeçalho | `secoes/adote_info` | contentEditable |
| Adote — células da tabela | `secoes/adote_celulas` | contentEditable por TD + RTE |
| Adote — bloco Expandir | `secoes/adote_expandir` | contentEditable + RTE |
| Titulares por DP | `titulares_admin/{dpKey}` | modal de edição |
| Status Ativo/Ex-membro do Defensor | `defensores_admin/{defKey}` | dropdown 🟢 Membro / ⚪ Ex-membro no card, em `renderDefensorias()` |
| Afastamentos | `afastamentos_admin/{id}` | formulário modal completo |
| Férias Equipe | `afastamentos_equipe/{id}` | formulário modal |
| Plantão (período/defensor/assessoria) | `plantao_admin/{id}` | formulário modal (1 período) **ou** colar CSV em lote — ver seção própria abaixo |

## Coordenação do Polo (órgão não numerado em `defensorias`)

Desde a sessão 55, `docs/designacoes-2026.json` tem em `defensorias` a chave **`coord`**
("Coordenação do Polo Médio Amazonas", área "Coordenação administrativa do Polo"; titulares:
`emilly` de 01/05 a 31/10/2026 — Portaria nº 426/2026-GSPG; `miguel` desde 01/11/2026 — Portaria nº 1203/2026-GSPG; `enio` de 07/01 a 31/03/2027 — Portaria nº 1288/2026-GSPG; `miguel` de novo a partir de 01/04/2027). Ela usa todo o mecanismo das DPs:
linha da tabela "Designações Atuais" (sempre depois da 12ª), ✏️ (`titulares_admin/coord`),
card do defensor em "Defensores Públicos", bloco de substitutos no formulário de afastamento
(`getDPsDoDefensor()` → `designacoes_dp[].dp = 'coord'`), popup do Calendário e Lista de
Substituições (rótulo "Coordenação do Polo" via `dpDisplayLabel()`).
- **Ordenação:** chave não numérica — use `_dpCmp`/`_dpOrdem()` (coord = 99) em vez de
  `parseInt(a) - parseInt(b)` ao ordenar chaves de `defensorias`. Constante `DP_COORD`.
- **Fica de fora** (listas fixas de DPs): Escala Semanal, Audiências, Atribuições, alternância A/B.
- **Cobertura livre (desde 10/12/2026):** só na Coordenação, o período do substituto pode começar
  antes ou terminar depois do afastamento do titular (ex.: Portaria 620/2026 — Ênio de 17 a 30/08
  com a Emilly afastada até 28/08: o substituto fica até o fim de semana). `salvarAfastamentoFirestore()`
  pula as duas checagens de limite quando `desig.dp === DP_COORD` (fim ≥ início e sobreposição entre
  substitutos continuam valendo). Aviso azul `.dp-coord-aviso` no bloco da Coordenação do formulário.
  Lista de Substituições/popup mostram o período da portaria; o Calendário marca só os dias do afastamento.
- **Próprio afastado como substituto (desde 15/12/2026):** só na Coordenação, o seletor de
  substituto inclui o próprio defensor afastado — ele pode seguir na coordenação durante
  férias/folga, embora não ocupe as DPs. `_criarSubstitutoRow()` passa `null` (em vez do ausente)
  para `_opcoesSubstituto()` quando `dpKey === DP_COORD`; nas DPs o afastado continua fora da lista.
- Afastamentos gravados antes da sessão 55 não têm a coordenação em `designacoes_dp`; é preciso
  reeditá-los para registrar quem assumiu.

**📒 Coordenação (histórico automático, sessão 70):** o cartão abaixo da tabela de Designações deixou
de ser texto livre (`secoes/regra_alternancia`, agora legado) e é montado por `renderCoordenacao()` /
`_coordRegistros()`, somente leitura, de 3 fontes: (1) titulares de `coord`; (2) substitutos da
coordenação em `afastamentos_admin`; (3) `coordenacao_historico` em `docs/designacoes-2026.json`
(atos de jan–mai/2026 que não estão nos cadastros). Ordem: futuras → atual → anteriores, por data de
início decrescente; 5 visíveis (`COORD_MAX_VISIVEIS`) e o resto no botão "Ver designações anteriores".
Durante uma substituição, o substituto é "Atual" e o titular "Titular (afastado)". Substituto que é o
próprio titular não vira linha. O número da portaria é o link do Diário Oficial.
**Duas vistas (mesmos registros):** botões "📋 Lista" (padrão) e "📈 Linha do tempo" (`_coordVista`).
A linha do tempo (`_coordTempoHtml()`) tem uma faixa de titulares e outra de substitutos, marca "Hoje",
borda tracejada nas futuras e, ao clicar numa barra (`_coordSelecionar()`), mostra a mesma linha da lista
com o link da portaria. Abre nos últimos 12 meses + futuras; "Ver desde o início" mostra o resto (só
aparece quando há designação mais antiga). Em tela estreita rola para o lado e abre em "Hoje".
**Para corrigir uma linha:** editar o titular (✏️ da Coordenação) ou o afastamento de origem.

## Trabalho em Trânsito (tipo especial dentro de Afastamentos)

Exibido na interface como "💻 Trabalho em Trânsito" (é um tipo de trabalho remoto — o valor
interno do campo `tipo` continua `trabalho_remoto`, só o rótulo exibido mudou). Criado no mesmo
modal "Novo Afastamento" da aba Calendário (`abrirFormAfastamento`), selecionando
`tipo: 'trabalho_remoto'` no `<select id="form-af-tipo">`. Mesma coleção Firestore
(`afastamentos_admin/{id}`), mas **tratado à parte** em `mergeAfastamentoFirestoreRecord()` — ver
`_mergeTrabalhoRemotoRecord()` em `index.html`:

- **Não** entra em `afastamentos[ano][mes][dia]` (isso é o que faz "Designações semanais" tratar o
  titular como ausente) — vai para `trabalhoRemoto[ano][mes][dia]` à parte.
- A seção "Defensorias Afetadas" do formulário fica oculta (`popularDPsAfetadas()` retorna cedo
  quando o tipo é `trabalho_remoto`) — não há substituto, o defensor responde normalmente por suas DPs.
- Aparece no calendário como badge **transparente com contorno tracejado** (cor do próprio defensor,
  via `defensorColors`), em vez do badge sólido normal — diferencia visualmente de uma ausência real.
- O popup de detalhe do dia (clique na célula, dentro do próprio Calendário) mostra o registro
  normalmente (`detalhesAfastamentos`), inclusive editar/excluir — mas os registros com
  `tipo === 'trabalho_remoto'` são **filtrados fora** de "Lista de Substituições"
  (`renderListaSubstituicoes`) e "Resumo de Afastamentos" (`renderDetalhesAfastamentos`).
- Resultado: trabalho em trânsito só aparece no Calendário — não altera Designações semanais, Lista de
  Substituições nem Resumo de Afastamentos.

## Férias Equipe (`#equipe`)

Calendário anual (12 meses) de `afastamentos_equipe`, com botões de ano gerados por
`_equipeSincronizarAno()` a partir de `_desigAnosDisponiveis()` (2026 até o ano seguinte ao atual;
`id` `btn-equipe-ano-{ano}` — o de 2027 tem cor amarela própria no CSS). Abre no ano atual
(`equipeCurrentYear`); título "Férias e Afastamentos da Equipe {ano}" sempre acompanha o ano
exibido (antes era fixo "2026" no HTML). Afastamento que atravessa a virada aparece nos dois anos.

## Plantão (`#plantao`)

Lista dinâmica (não mais tabela de tamanho fixo) na coleção `plantao_admin/{id}`
— schema: `data_inicio`, `data_fim` (YYYY-MM-DD), `defensor`, `assessoria`
(texto livre — plantonistas nem sempre são os 6 titulares do polo), `criado_por`,
`criado_em`. Renderizada por `renderPlantao()`, ordenada por `data_inicio`.

**Ano (desde 11/12/2026):** barra "📆 Ano" (mesmo componente `.desig-ano-btn`) abaixo do título,
estado `plantaoAno`/`setPlantaoAno()` (`sessionStorage['pma-plantao-ano']`). A tela mostra só os
períodos que tocam o ano (`_plantaoRegistrosDoAno()`); um período que atravessa a virada aparece
nos dois anos. Ano sem períodos: mensagem "Nenhum período de plantão cadastrado para {ano} ainda".
"➕ Novo período" sugere o lote do último período **do ano exibido**. "✏️ renomear" vale para todos
os períodos com aquele `lote_nome`, de qualquer ano. A Escala Semanal continua lendo todos os
`plantaoRegistros` (não depende do ano do Plantão).

**Agrupamento por lote (`lote_nome`):** cada período tem um campo opcional
`lote_nome` (texto livre, ex. "3º Trimestre 2026") identificando a leva de
períodos publicada de uma vez — a administração decide o formato a cada vez
(trimestre, semestre, etc.), então não há enum fixo. `renderPlantao()` agrupa
`plantaoRegistros` por `lote_nome` via `_plantaoAgruparPorLote()`: um bloco
(cabeçalho `<h3>` + tabela própria) por lote, ordenados pelo maior `data_inicio`
de cada grupo, **decrescente** (lote mais recente no topo); períodos sem
`lote_nome` caem no grupo "Sem lote definido", sempre por último independente de
data. Cabeçalho mostra a contagem de períodos e um badge "🔵 atual"
(`_plantaoLoteContemHoje()`) quando a data de hoje cai dentro do intervalo do
grupo. Preenchido pelo formulário de 1 período (pré-preenchido com o lote do
período mais recente já cadastrado, pra não redigitar o mesmo nome dentro da
mesma leva) e pelo "Importar CSV" (campo único "Nome do lote", aplicado a todos
os períodos do lote colado — mesmo padrão do campo de portaria, ver abaixo).

**Renomear lote inteiro (admin):** botão "✏️ renomear" no cabeçalho de cada
grupo — mesmo padrão de edição inline de `_plantaoEditarInfo()`/`_plantaoSalvarInfo()`.
`_plantaoRenomearLoteIniciar(idx)` troca o `<h3>` por um `<input>` + Salvar/Cancelar;
`_plantaoRenomearLoteSalvar(idx)` roda `Promise.all` atualizando `lote_nome` em
todos os documentos daquele grupo (`_plantaoGruposAtuais[idx].registros`, cache do
último `renderPlantao()` — evita embutir o nome do lote, texto livre com aspas/
caracteres arbitrários, dentro de um atributo `onclick`).

**Proteção contra seed duplicado (bug real de 21/08/2026):** `_plantaoImportarSeed()`
antigamente só checava `plantaoRegistros.length` (estado em memória) antes de gravar
os 13 períodos do seed — se o admin clicasse "Importar dados iniciais" antes do
1º `loadPlantaoFirestore()` terminar (aba aberta rápido demais), o array local
ainda estava `[]` mesmo com períodos já existindo no Firestore, e o seed inteiro
era regravado por cima, duplicando registros. Corrigido em duas camadas:
1. `renderPlantao()` só oferece o botão de importar quando `plantaoCarregouUmaVez`
   é `true` (setado ao final da 1ª leitura real do Firestore em
   `loadPlantaoFirestore()`) — antes disso mostra "⏳ Carregando períodos..." em
   vez do estado vazio.
2. `_plantaoImportarSeed()` revalida direto no Firestore (`.limit(1).get()`)
   imediatamente antes de gravar, além de uma trava `_plantaoImportandoSeed`
   contra duplo-clique — defesa em profundidade, independe da UI ter mostrado o
   botão certo ou não.

**Link de portaria por período:** cada linha da tabela tem uma coluna "Portaria"
(`_plantaoLinkPortariaHtml()`), resolvida nesta ordem de prioridade:
1. `alteracao_url`/`alteracao_numero` — preenchidos só quando esse período específico
   foi alterado por uma portaria pontual publicada depois da portaria geral (ex.:
   substituição de um plantonista numa semana). Renderiza como badge laranja "🔄".
   É o único caso em que a linha mostra sua própria portaria em destaque — não
   mostra a original ao lado (decisão explícita: só a que vale hoje).
2. `portaria_url`/`portaria_numero` — portaria própria do período (comum: é o que o
   formulário de 1 período e o "Importar CSV" gravam por padrão — ver abaixo).
3. Fallback: link geral da seção (`plantaoInfoAtual`), cache síncrono de
   `secoes/plantao_info`, atualizado por `_plantaoCarregarInfo()` e replicado nas
   células via `_plantaoAtualizarColunaPortaria()` (evita recursão entre
   `renderPlantao()` ↔ `_plantaoCarregarInfo()`, já que ambos se chamam).

**Rótulo do link — mesmo padrão das tabelas de Afastamentos** (ex.
`index.html:4862`, coluna "Diário Oficial"): `_rotuloEdicaoDiario(url)` (função
genérica, sem prefixo de seção — também usada por Viagens e Eventos, ver abaixo)
extrai o número da edição do link (`.../Edicao_NNNN...`) e mostra "Edição NNNN"; sem
padrão reconhecível, cai em "Abrir PDF". Os campos de override manual
(`portaria_numero`/`alteracao_numero`, "Rótulo (opcional)") saíram do formulário em
13/10/2026 a pedido da usuária — `salvarPlantaoFirestore()` grava os dois vazios, então o
rótulo é sempre o extraído da URL (igual Viagens e Eventos).
`alteracao_obs` (texto livre) vira `title` (tooltip) do badge de alteração.

**Nota de segurança:** todos os campos de texto livre desses 5 campos passam por
`esc()` — mas `esc()` sozinho só escapa `&`/`<`/`>` (seguro em texto de nó HTML,
**não** dentro de um atributo). Todo valor que entra num atributo (`href`, `title`)
usa `_escAttr(s)` (= `esc(s).replace(/"/g, '&quot;')`, novo helper genérico — mesmo
padrão de `_viagensEscAttr()`, já existente em Viagens e Eventos). Um bug real foi
encontrado e corrigido nesta sessão: os 3 `href="${esc(url)}"` de
`_plantaoLinkPortariaHtml()` usavam só `esc()`, permitindo quebrar o atributo com uma
URL contendo aspas + `onmouseover=...` (testado e confirmado explorável antes da
correção, sem disparar só por sorte de nenhum teste anterior ter colocado aspas no
próprio `portaria_url`/`alteracao_url` — os testes anteriores só cobriam
`alteracao_obs`). Trocados para `_escAttr(url)`.

`lote_nome`/`portaria_numero`/`portaria_url` são editáveis também pelo "Importar CSV"
(campos únicos "Nome do lote" e "Link do Diário Oficial" no topo do modal, aplicados a
todos os períodos do lote colado — ver abaixo). Já `alteracao_*` só é editável pelo
formulário de 1 período — é exceção pontual, não vale complicar o parser de CSV para
isso. O seed inicial (`PLANTAO_SEED_2026`) grava `data_inicio`/`data_fim`/`defensor`/
`assessoria`/`lote_nome` (todos os 13 itens com `lote_nome: '3º Trimestre 2026'`, via
`.map()` sobre a constante `PLANTAO_SEED_2026_LOTE`).

**Decisão da sessão 26:** sem IA e sem automação de PDF. As automações
existentes (sinos de notificação de afastamentos/remoções/designações
cumulativas) não têm se mostrado confiáveis na prática, então o cadastro de
Plantão é 100% manual, com duas vias:

- **Um período por vez** — botão "➕ Novo período" → modal (`abrirFormPlantao`,
  `salvarPlantaoFirestore`) idêntico em espírito ao modal de Férias Equipe.
- **Vários de uma vez** — botão "📋 Importar CSV" → campos opcionais "Nome do lote"
  (ex. "4º Trimestre 2026" — agrupa esses períodos na tabela) e "Link do Diário
  Oficial" (aplica a todos os períodos deste lote — cenário comum: uma edição
  publica várias semanas de uma vez, ex. Edição 2696/2026 publicou as 13 semanas da
  Portaria 764/2026) + cola texto (uma linha por período,
  `data_inicio;data_fim;defensor;assessoria`, aceita `;`, Tab ou `,` como separador)
  → `_plantaoParseCSV()` faz o parsing 100% local (sem rede, sem IA) →
  pré-visualização com linhas ok/erro → confirma e grava em lote, com o mesmo
  `lote_nome`/`portaria_url` em todos os documentos criados
  (`_plantaoConfirmarImportacaoCsv()`). Dá pra corrigir período a período depois pelo
  formulário, se algum tiver sido publicado numa edição diferente do resto do lote.
  Decisão da sessão 35: sem isso,
  toda importação em lote ficava sem portaria própria, dependendo só do link geral
  da seção — que pode estar desatualizado/incorreto para escalas futuras.
- **Migração inicial**: `PLANTAO_SEED_2026` guarda os 13 períodos extraídos da
  Portaria nº 764/2026-GSPG/DPE/AM; um botão "⬇️ Importar dados iniciais"
  aparece só enquanto `plantao_admin` está vazia e grava esse seed uma única vez.

**Descrição/link da portaria (editável):** logo abaixo do título, campo de texto
+ link opcional, mesmo padrão do link de resolução em Atribuições
(`_atrEditarResolucao`/`_atrSalvarResolucao`) — aqui `_plantaoEditarInfo()` /
`_plantaoSalvarInfo()` / `_plantaoCarregarInfo()`, gravando em `secoes/plantao_info`.
**Um link por ano** (desde 11/12/2026): 2026 continua nos campos de topo `nome`/`url`; os outros
anos em `por_ano.{ano}.{nome,url}` (`_plantaoInfoDoDoc()`); gravação com `set(..., {merge:true})`
para um ano não apagar o outro. Padrão sem cadastro: `PLANTAO_INFO_PADRAO` em 2026 e
"Portaria de {ano} ainda não cadastrada" nos demais (`_plantaoInfoPadrao()`). O fallback da
coluna Portaria de cada linha usa o link do ano do `data_inicio` da linha (`plantaoInfoPorAno`).
`nome`/`url` agora passam por `esc()`/`_escAttr()` (corrige o bug pendente de injeção de HTML).

Cache local: `pma-plantao-fs` (docs brutos de `plantao_admin`, mesmo padrão de
`pma-equipe-fs`).

## Escala Semanal (`#escala-semanal`)

Tabela **somente leitura** com Atendimento/Audiência de Família, Cível e Criminal,
Plantão, as duas UDIS (São Sebastião do Uatumã e Silves) e, **só a partir de 2027** (`ESCALA_PAVS_DESDE`,
`_escalaTemPavs(ano)`; 2026 mantém o modelo antigo, sem essas colunas), os dois **PAVs**
(Postos de Atendimento Virtual: Urucará = 10ª DP, Urucurituba = 9ª DP — sem alternância, mostram
o responsável da própria DP; `pavUrucara`/`pavUrucurituba` em `gerarEscalaSemanaData()`; na semana
toda no recesso viram uma célula mesclada de 2 colunas) — uma linha por semana,
com filtro por mês (mesmo padrão visual de Designações Semanais, mas com filtro
isolado: `filterEscalaByMonth()` só busca dentro de `#escala-content`, não afeta o
filtro de `#designacoes-content`). Não existe nenhum Firestore próprio nem edição —
tudo é calculado em `renderEscalaSemanal()` a partir de outras fontes já existentes:

- **Ano (desde 11/12/2026):** barra "📆 Ano" própria (`#escala-ano-bar`, `escalaAno`/`setEscalaAno()`,
  `sessionStorage['pma-escala-ano']`), independente da barra de Designações; mesmos anos
  (`_desigAnosDisponiveis()`) e mesmo visual (`.desig-ano-btn`). Mês aberto: o atual no ano
  corrente, janeiro nos demais.
- **Semanas**: `_semanasDoAno(ano)`, a mesma grade de `renderDesignacoes()` (1ª semana começa
  depois do recesso, 07/01). Cada semana leva `mon` (segunda-feira): as contas por dia, o aviso
  de recesso e a busca do Plantão partem de `mon`, não do 1º dia exibido — por isso a semana
  "7 a 10 de Janeiro" mostra "⚖️ Recesso forense até 06/01" + quem atua "a partir de 07/01".
- **Grupos**: `_escalaParDaSemana()` usa `_grupoDaDP()` — em 2027 Grupo A = 1ª, 3ª, 5ª, 11ª.
- **Quem faz Atendimento vs. Audiência**: reaproveita `DPS_CONFIG`/`getWeekGroup()` —
  a mesma lógica que já destaca amarelo/azul em Designações Semanais. Dentro de cada
  par (1ª/2ª Família, 3ª/4ª Cível, 5ª/6ª Criminal, 11ª/12ª Silves), a DP do grupo
  ativo na semana = Atendimento; a outra = Audiência. **Cível e Silves mostram só uma
  coluna** (o par "acumula" atendimento+audiência na mesma pessoa, conforme o Anexo I
  da Resolução 013/2023 — ver linha "Audiências" na tabela de Atribuições).
- **Quem é a pessoa em cada dia**: `getResponsibleForDPOnDay()` (mesma função de
  Designações Semanais — já considera titular vigente, afastamento e substituto).
  `segmentarResponsavelSemana()` percorre os 5 dias úteis e agrupa em "segmentos":
  se o responsável muda no meio da semana, a célula mostra as duas partes
  (`"até DD/MM"` / `"a partir de DD/MM"`) separadas por uma linha pontilhada.
- **Plantão**: `_escalaBuscarPlantao()` casa a segunda-feira da semana com
  `data_inicio` em `plantaoRegistros` (mesma coleção `plantao_admin` da seção
  Plantão) — fica em branco nas semanas sem período cadastrado. Se o período termina antes
  do domingo da semana (ex.: escala só até 19/12/2026), a célula mostra "até 19/12" e
  "A partir de 20/12: —"; semanas depois do último `data_fim` cadastrado mostram
  "—" em vez de "—" (`_escalaRenderPlantaoCelula(periodo, week)`).
- **Recesso forense** (`RECESSOS_FORENSES`, datas inclusivas; hoje 20/12/2025–06/01/2026
  e 20/12/2026–06/01/2027): sem demanda do Projudi, então nenhum defensor aparece.
  Semana com os 5 dias úteis no recesso vira uma linha com "⚖️ Recesso forense" mesclado
  nas 5 colunas de Itacoatiara e nas 2 das UDIS (`.escala-recesso-cell`); o **Plantão
  continua** sendo mostrado. Semana com só parte dos dias no recesso: o dia útil do
  recesso vira segmento "Recesso forense" (`até`/`a partir de`). Se o recesso começa no
  sábado/domingo (20/12/2026 é domingo), cada célula mostra o membro "até 19/12" e
  "A partir de 20/12: ⚖️ Recesso forense" (fim de `segmentarResponsavelSemana()`). Qualquer semana que
  toque o recesso (mesmo só no domingo, como 14–20/12/2026) ganha o aviso com o período
  e o total de dias abaixo do título (`.escala-recesso-aviso`). Recesso novo = nova
  entrada no array.

Estética própria (`escala-*` no CSS): cabeçalho em gradiente vermelho (diferente do
azul padrão do site), grade visível em todas as células, e fundo levemente mais
claro nas colunas de Audiência para diferenciar de Atendimento.

## Prestação de Contas (`#prestacao-contas`, admin-only)

Seção inteira restrita a admin: o botão da landing (`#btn-prestacao-contas`) nasce com `display:none`
e só é revelado em `_aplicarModoEdicao()`. `showSection('prestacao-contas')` também expulsa
qualquer usuário não-admin de volta para `atribuicoes` como segunda camada de proteção.

- **Lista** (`#pc-lista-view`): cards agrupados por tomador, um card por "pronto pagamento" (adiantamento).
  Cada tomador pode ter no máximo **2 prontos pagamentos com `status: "aberto"` simultâneos**,
  em categorias diferentes entre si (`consumo` | `pessoa_juridica` | `pessoa_fisica`) — regra
  aplicada em `_validarCategoriaDisponivel()` antes de salvar ou reabrir.
  Cada card mostra, logo abaixo da linha "Aplicação", a linha "Prazo Prestação de Contas:"
  (`p.prazo_prestacao_contas` formatado; "—" se vazio) — sessão 59.
- **Modelos de Documentos**: card abaixo da lista de Prontos Pagamentos, em `#pc-lista-view`, com
  uma biblioteca de modelos de referência (título "📚 Modelos de Documentos" — sem sufixo). Dois
  modelos gerais no topo, fora de qualquer categoria/serviço porque não variam por tipo de
  serviço — "📝 Modelo de Memorando" (só `.docx`) e "📑 Modelo de Pesquisa de Mercado" (`.docx`
  *ou* `.xlsx`) — e, abaixo, uma lista por categoria (`PC_CATEGORIA_LABELS`) e serviço livre (ex:
  PJ → lavagem de carro; Consumo → água mineral; PF → roçagem), cada serviço com 2 slots
  independentes (Modelo de Justificativa, Modelo de Atesto, só `.docx`). A categoria **Pessoa
  Física** também tem um "🧾 Modelo de Recibo" próprio no topo do seu bloco, antes da lista de
  serviços — só nessa categoria (renderização condicional em `_renderModelosPrestacaoContas()`,
  `categoria === 'pessoa_fisica'`; o campo `recibo` no Firestore continua com as 3 chaves de
  categoria, mas só `pessoa_fisica` é exibido/editável pela UI).
  Doc único `secoes/prestacao_contas_modelos`: 3 arrays (uma por categoria, cada item
  `{servico, justificativa_url, justificativa_nome, atesto_url, atesto_nome}`) + 4 campos soltos
  para os modelos gerais (`memorando_url`/`memorando_nome`/`pesquisa_mercado_url`/`pesquisa_mercado_nome`)
  + `recibo` (objeto `{pessoa_juridica: {url, nome}, consumo: {...}, pessoa_fisica: {...}}`) —
  mesmo padrão de config de seção única de `secoes/plantao_info`. Carregado em
  `_pcCarregarModelos()` (chamado dentro de `renderPrestacoesContas()`), renderizado em
  `_renderModelosPrestacaoContas()`. Por serviço: `pcAdicionarServicoModelo(categoria)` adiciona
  (prompt pro nome, mesmo padrão de `adicionarOutroDocumento()`), `pcRemoverServicoModelo(categoria, idx)`
  remove com confirmação (não apaga arquivo do Storage), `pcUploadModeloArquivo(categoria, idx, tipo, file)`
  sobe o arquivo (`tipo` é `'justificativa'` ou `'atesto'`) via `_uploadParaStorage()`, path
  `prestacoes-contas/_modelos/{categoria}/{idx}-{tipo}-{timestamp}.ext`. Geral:
  `pcUploadModeloGeral(campo, file)` (`campo` é `'memorando'` ou `'pesquisa_mercado'`), path
  `prestacoes-contas/_modelos/_gerais/{campo}-{timestamp}.ext`. Por categoria:
  `pcUploadModeloRecibo(categoria, file)` (`_pcModeloReciboSlotHtml(categoria)`), path
  `prestacoes-contas/_modelos/{categoria}/recibo-{timestamp}.ext`. Todos caem dentro do path
  admin-only já existente em `storage.rules`, sem precisar de redeploy. Não interfere nos slots
  de Anexos por despesa — é só uma biblioteca de referência/download.
  **Renomear serviço (sessão 45):** botão ✏️ ao lado da 🗑️ de cada serviço
  (`pcRenomearServicoModelo(categoria, idx)`) abre um `prompt` com o nome atual e regrava o
  array da categoria com o novo `servico` (clona array e item antes de mudar). Os arquivos
  anexados (Justificativa/Atesto) continuam ligados ao serviço — só o nome muda.
  **Visualizar modelo (sessão 45):** o botão "Abrir" de qualquer slot (geral, recibo ou
  serviço) não baixa mais o arquivo — abre o modal `#modal-modelo-overlay` com o conteúdo na
  tela e os botões "⬇️ Baixar" e "🔄 Substituir". `pcAbrirModelo(ref)` recebe uma chave
  (`'geral:{campo}'` | `'recibo:{categoria}'` | `'servico:{categoria}:{idx}:{tipo}'`), resolvida
  em `_pcResolverModelo()` contra `_pcModelos` (mesma ideia de `_anexoPreviewCampo`: guarda a
  chave, não a URL). `.docx` é renderizado com **docx-preview** (+ JSZip) e `.xlsx`/`.xls` com
  **SheetJS**, ambos carregados sob demanda do jsDelivr (`_pcCarregarScript()`) só na 1ª
  abertura; `.pdf` em `<iframe>`; `.doc` antigo mostra aviso para usar "Baixar". Depende do CORS
  do bucket (o arquivo é lido via `fetch()`). "Baixar" usa `fetch`+blob com o nome original do
  arquivo; "Substituir" fecha o modal e clica o `<input type=file>` escondido do próprio slot,
  reaproveitando as funções de upload já existentes. Cabeçalho e rodapé do Word não são
  desenhados (`renderHeaders: false`, `renderFooters: false`). **Caixas de texto:** o
  docx-preview não desenha caixas de texto/quadros flutuantes (`w:txbxContent`, dentro de
  `mc:AlternateContent`/`w:drawing`/`w:pict`) — o modelo de Pesquisa de Mercado (feito no
  LibreOffice, todo dentro do "Quadro1") aparecia com a página em branco. Antes de renderizar,
  `_pcDesembrulharCaixasDeTexto(buf)` move o conteúdo dessas caixas para o corpo, logo após o
  parágrafo onde estavam ancoradas (usa só um ramo do AlternateContent, para não duplicar).
  Só afeta a visualização; o arquivo baixado continua o original. Se a conversão falhar, renderiza
  o arquivo sem alteração.
- **Detalhe** (`#pc-detalhe-view`): réplica do "Mapa Demonstrativo de Despesa" (planilha em papel
  usada pela Defensoria) — tabela de despesas com totais calculados automaticamente (valor das
  despesas, saldo remanescente).
- **Documentos do Processo removido (sessão 40):** bloco "📁 Documentos do Processo" (Memorando de
  encaminhamento, Termo de Devolução, Comprovante de Devolução), que ficava logo abaixo do Mapa
  Demonstrativo no Detalhe, foi removido a pedido da usuária ("nunca vou usar"). Removidos:
  `_renderDocumentosProcesso()`, `uploadDocumentoProcesso()` e o container estático
  `#pc-detalhe-processo` — sem esses 3, nada mais lê/exibe os campos `memorando_url`/
  `termo_devolucao_url`/`comprovante_devolucao_url` do documento `prestacoes_contas/{id}`. Só a UI
  foi removida — os 3 campos continuam sendo zerados (`null`) ao criar uma prestação nova em
  `salvarPrestacao()` ([index.html:11794](polo-medio-amazonas/index.html:11794), inofensivo, só
  não é mais lido em nenhum lugar) e registros antigos que já tinham algum desses campos
  preenchido não foram limpos no Firestore, só deixaram de ser exibidos/editáveis (mesmo padrão já
  usado quando um slot de outra seção foi só ocultado, não migrado — ver sessão 39, remoção do
  slot de Recibo por categoria). Não confundir com `_pcModelos.memorando_url`/
  `pesquisa_mercado_url` — campos homônimos, mas de outra seção (biblioteca "Modelos de
  Documentos", modelo geral de referência), que não foram tocados.
- **Anexos por despesa**: modal com 4 slots fixos, nesta ordem de exibição — Justificativa,
  Pesquisa de mercado (rótulo exibido; campo/nomes internos continuam `comprovacao_mercado`),
  Recibo/NF, Fotos — + lista livre de "Outros documentos" (`_renderCorpoModalAnexos()`).
  **Sessão 59:** o slot de Atesto saiu do modal (o atesto passou a ser feito no próprio recibo, por
  ordem recebida pela usuária). `PC_TOTAL_SLOTS` = 4, `_contarAnexosPreenchidos()` não conta mais
  `atesto_url` e `_ANEXOS_ORDEM_MERGE` não inclui mais o Atesto. `atesto_url` já gravado fica no
  Firestore como legado (sem limpeza). As menções a Atesto abaixo são históricas; o código do
  "Gerar com Claude" para Atesto e o Modelo de Atesto da biblioteca de modelos continuam no arquivo.
  A ordem dos 4 primeiros é só de exibição (template fixo, sem campo de ordem) — os campos
  continuam `recibo_url`/`comprovacao_mercado`/`justificativa_url`/`atesto_url`.
  Todos os slots exceto Fotos têm um texto explicativo menor abaixo do título — Justificativa,
  Recibo/NF e Atesto via parâmetro opcional `descricao` de
  `_slotAnexoSimples(campo, label, url, descricao)` (`.pc-anexo-slot-desc`); Pesquisa de mercado
  escrito manualmente (não usa `_slotAnexoSimples` porque tem upload próprio,
  `_uploadComprovacaoMercado()`, gravando `comprovacao_mercado: { url }` em vez de `{campo: url}`).
  Não existe mais seletor de "tipo" (pesquisa de mercado *vs* justificativa de ausência) nesse
  slot — removido a pedido da usuária; o texto pequeno já cobre a alternativa ("ou, na
  impossibilidade, justificativa da ausência de pesquisa."). Upload vai para Firebase Storage em
  `prestacoes-contas/{prestacaoId}/...`; a URL de download fica salva no array `despesas[]` do
  documento Firestore.
- **Cabeçalho do modal de Anexos com os dados da despesa:** o título (`#modal-anexos-titulo`)
  mostra só "📎 Anexos — {tipo} nº {número}"; logo abaixo, dentro da faixa verde,
  `#modal-anexos-dados` (`.anexos-header-dados`, grid) lista os mesmos campos do modal "Editar
  Despesa": data de emissão, fornecedor, descrição, quantidade, valor unitário, desconto e valor
  total. Preenchido em `abrirModalAnexos()`; abaixo de 600px vira 2 colunas. Só nesse modal o
  cabeçalho tem padding vertical de 8px (os demais `.form-af-header` seguem com 22px).
- **Visualização inline dos anexos (painel dividido):** o modal de Anexos por despesa
  (`#modal-anexos-overlay`, alargado para `max-width: 1200px` só nesse modal) mostra a lista de
  anexos à esquerda (`.pc-anexos-lista`) e um painel de visualização fixo à direita
  (`.pc-anexos-preview`, `#pc-anexo-preview-painel`) — em telas ≤720px empilha em coluna única.
  Cada slot (Justificativa/Pesquisa de mercado/Recibo/Atesto), cada foto da grade e cada "outro
  documento" tem um botão/clique "👁️ Visualizar" que chama `_visualizarAnexoCampo(campo)` — o
  `campo` é só uma **chave** (`'justificativa_url'`, `'comprovacao_mercado'`, `'recibo_url'`,
  `'atesto_url'`, `'foto:<i>'`, `'outro:<i>'`), guardada em `_anexoPreviewCampo`, nunca a URL/nome
  em si — o painel resolve o valor atual em `_resolverPreviewAnexo(d, campo)` toda vez que
  renderiza, então continua correto depois de um upload/substituição re-renderizar o modal (evita
  reproduzir o tipo de bug de escaping em atributo já visto no projeto, ver sessão 35 no
  `CLAUDE.md`). `_painelPreviewHtml(d)` decide PDF (`<iframe>`) vs imagem (`<img>`) pela extensão
  no fim da URL (todo upload já passa por `_extensaoArquivo()`, então a URL sempre tem extensão).
  Cabeçalho do painel tem "⬇️ Baixar" (`_baixarAnexo()` — `fetch` + `blob` + `<a download>`
  temporário, força download de verdade mesmo sendo URL de outra origem do Storage; se o `fetch`
  falhar cai para `window.open` + toast) e um link pequeno "Abrir em nova guia" como *fallback*.
  `_anexoPreviewCampo` reseta pra `null` ao abrir/fechar o modal e ao remover uma foto/outro
  documento (índices podem deslocar) — não reseta em upload/substituição de slot simples, pra
  manter o mesmo anexo selecionado e já mostrar o arquivo novo. Escopo desta sessão: só o modal de
  Anexos por despesa — "Documentos do Processo" e a biblioteca "Modelos de Documentos" continuam
  com o link "Abrir" (nova guia) de antes. Proporção das colunas ajustada depois a pedido da
  usuária: `.pc-anexos-lista { flex: 3 ... }` / `.pc-anexos-preview { flex: 5 ... }` (lista a
  ~37,5% da largura, preview a ~62,5% — a lista ficou em 75% da largura original, que era 50/50).
- **Baixar os anexos mesclados em 1 PDF** (sessão 61: além de Justificativa → Pesquisa de mercado →
  Recibo/NF, entram depois todas as **Fotos** (`foto:i`) e os **Outros documentos** (`outro:i`), na
  ordem do modal; foto em formato que o pdf-lib não lê, como WEBP, é convertida para PNG via canvas):
  botão "🧷 Baixar anexos em 1 PDF" no topo de
  `.pc-anexos-lista`, `_baixarAnexosMerge()` (ao lado de `_baixarAnexo()`). Ordem fixa e sempre a
  mesma, `_ANEXOS_ORDEM_MERGE = ['justificativa_url', 'comprovacao_mercado', 'recibo_url',
  'atesto_url']` — resolve cada chave com `_resolverPreviewAnexo(d, campo)` (mesma função do
  painel de preview) e pula silenciosamente qualquer uma que volte `null` (sem lógica condicional
  por slot: "sem Pesquisa de mercado" e "sem Atesto" tratados igual). Usa **pdf-lib**
  (`https://cdn.jsdelivr.net/npm/pdf-lib@1.17.1/dist/pdf-lib.min.js`, carregado junto dos scripts
  de jsPDF) — diferente do jsPDF já usado em `baixarMapaPDF()` (que só gera PDF novo a partir de
  texto/tabela), o pdf-lib consegue copiar as páginas de um PDF já existente
  (`PDFDocument.load()` + `copyPages()`) mantendo o conteúdo original, e embutir imagem como
  página nova (`embedPng`/`embedJpg` pela extensão da URL, mesma checagem já usada no preview).
  Cada anexo é baixado com `fetch()` isoladamente; se um falhar (rede, arquivo corrompido), o erro
  é capturado por item — o merge continua com os demais e avisa em toast quais falharam, só aborta
  de vez se **nenhum** dos 4 entrar no PDF final. Nome do arquivo:
  `Anexos-{tipo}-{numero}-{fornecedor}.pdf` (mesmo sanitizador de `_baixarAnexo()`). Testado no
  navegador com PDFs/imagem reais gerados na hora (jsPDF + canvas): merge de 3 dos 4 anexos (sem
  Pesquisa de mercado) gerando PDF de 4 páginas na ordem certa, caso sem nenhum anexo (toast, sem
  gerar arquivo) e caso de 1 anexo com URL inválida (PDF final sai só com os outros 2, toast avisa
  qual anexo faltou).
- **Aviso de assinatura gov.br (sessão 58):** o `copyPages()` do pdf-lib cria um PDF novo, então a
  assinatura digital de um anexo já assinado **não passa** para o PDF juntado. Só um texto fixo
  `.pc-merge-dica` abaixo do botão de juntar ("Junte primeiro e assine depois…", com link para
  assinador.iti.br). Na mesma sessão chegou a existir um slot "PDF final assinado" com detecção de
  assinatura e aviso pós-merge, mas a usuária pediu para retirar e deixar só o texto — não há
  campo `pdf_final_assinado` em uso.
- **Arrastar e soltar arquivo (drag & drop):** todos os pontos de upload do modal de Anexos
  (Justificativa/Pesquisa de mercado/Recibo/Atesto, Fotos e Outros documentos) aceitam soltar o
  arquivo direto, além do botão de sempre. 3 funções genéricas perto das funções de upload
  (`_anexoDragOver`/`_anexoDragLeave`/`_anexoDrop(event, tipo, ref)`) — `_anexoDrop` só decide qual
  função de upload **já existente** chamar de acordo com `tipo` (`'slot'`/`'mercado'`/`'fotos'`/
  `'outro'`), nenhuma delas foi alterada. Os 4 slots simples e o de Pesquisa de mercado viraram
  dropzone no próprio `<div class="pc-anexo-slot">`; Fotos e Outros documentos (que eram só um
  botão solto) ganharam um wrapper `.pc-anexo-dropzone` (borda tracejada) em volta do botão. Texto
  pequeno "📥 ou arraste o arquivo aqui" em cada um pra avisar que dá pra soltar ali — nada nisso é
  descobrível só pelo botão. Se mais de 1 arquivo for solto num slot de arquivo único, só o
  primeiro é usado; o aviso ("Apenas o 1º arquivo foi usado...") só é disparado **depois** que a
  promise do upload resolve (`promessa.then(...)`), porque um `mostrarToast()` chamado antes, no
  mesmo trecho síncrono, seria imediatamente sobrescrito pelo "⏳ Enviando arquivo..." da própria
  função de upload (roda antes do 1º `await` dela, no mesmo tick). Rede de segurança:
  `ondragover`/`ondrop` com `event.preventDefault()` no `.form-af-content` do próprio
  `#modal-anexos-overlay` (markup estático do modal), pra um drop fora de qualquer dropzone
  específica não fazer o navegador abrir o arquivo numa aba nova por cima do modal — as dropzones
  específicas chamam `stopPropagation()`, então continuam funcionando normalmente por cima dessa
  rede. Testado no navegador disparando eventos `drop`/`dragover`/`dragleave` sintéticos
  (`DataTransfer`/`File` construídos em JS, já que automação de navegador não simula um drag real
  do SO): upload por drop em slot vazio, 2 arquivos soltos num slot único (só o 1º é usado, aviso
  aparece na ordem certa), 2 fotos soltas de uma vez na dropzone de Fotos, destaque visual
  aparecendo/sumindo em `dragover`/`dragleave`, e um `drop` fora de qualquer dropzone confirmando
  `event.defaultPrevented === true`.
- **Valor Concedido (campo único)**: o formulário tinha "Valor Recebido" e "Valor Concedido"
  redundantes — removido "Valor Recebido", único campo `valor_concedido` (obrigatório) usado em
  cards, Detalhe, tabela de despesas e PDF, e no cálculo de saldo. Registros antigos gravados só
  com `valor_recebido` continuam exibindo o valor certo via `_pcValorConcedido(p)` (fallback
  `valor_concedido ?? valor_recebido`), inclusive ao abrir para edição — `valor_recebido` nunca é
  regravado depois disso.
- **Unidade Gestora Concedente**: só o campo "Órgão / CNPJ" no formulário (largura total),
  pré-preenchido com o dado fixo da DPE/AM (`PC_UG_CONCEDENTE_PADRAO.cnpj`) mas editável, e
  exibido no Detalhe e nos cards. Banco/Agência/Conta foram retirados do formulário na sessão 59 a
  pedido da usuária — não são mais gravados; documentos antigos mantêm
  `unidade_gestora_banco/agencia/conta` como dado legado (sem limpeza). Não entra no PDF.
- **Reordenar despesas**: cada linha da tabela ganhou botões ⬆️/⬇️ (`moverDespesa(prestacaoId, idx, direcao)`,
  perto de `excluirDespesa()`) que trocam de posição duas despesas dentro do array `despesas[]` e
  regravam o array inteiro no Firestore — mesmo padrão de `salvarDespesa()`/`excluirDespesa()`. Sem
  campo de ordem separado: a posição no array já é a ordem exibida (e a usada no PDF exportado).
  ⬆️ desabilitado na primeira linha, ⬇️ desabilitado na última. Sem `confirm()` (ação reversível de
  baixo risco, diferente da exclusão). Objetivo: deixar de exigir excluir e recadastrar uma despesa
  só para mudar a ordem (os anexos ficam presos ao índice da despesa, então iam junto na troca de
  posição de qualquer forma).
- **Prazo de aplicação vencido (destaque em vermelho)**: `_pcAplicacaoVencida(p)` retorna `true`
  quando `p.data_fim_aplicacao` (string `YYYY-MM-DD`) é anterior a hoje **e** `p.status !== 'concluido'`
  (num pronto pagamento já concluído o vencimento do prazo é esperado, não é alerta). Quando `true`,
  a linha "Aplicação" ganha a classe `.pc-aplic-vencida` (label + valor em `#ef4444`) mais o sufixo
  `<span class="pc-aplic-tag">⚠ prazo encerrado</span>`, tanto no card da Lista
  (`_renderListaPrestacoesCards()`) quanto no bloco de informações do Detalhe
  (`_renderDetalhePrestacao()`, `<div class="pc-aplic-vencida">` dentro do `.pc-info-grid`). CSS
  junto das regras `.pc-card-linha` (perto de `index.html:1141`). Só afeta a exibição — não entra
  no PDF nem no Firestore. A comparação usa `new Date().toISOString().split('T')[0]` (UTC), mesmo
  padrão dos outros "hoje" do arquivo.
- Ver `docs/firebase.md` para o schema completo de `prestacoes_contas/{id}` e as regras de
  segurança (mais restritas que o padrão do site: leitura **e** escrita admin-only, por causa de
  CPF/dados bancários nos comprovantes de devolução).
- **Exportar em PDF**: botão "📄 Baixar Mapa (PDF)" no cabeçalho do detalhe, função `baixarMapaPDF()`.
  Usa jsPDF + jsPDF-AutoTable (CDN, `jspdf.umd.min.js` + `jspdf.plugin.autotable.min.js`) para gerar
  uma página A4 paisagem replicando o layout em papel: bloco de cabeçalho, cabeçalho de tabela de 2
  linhas desenhado manualmente (em vez de `colSpan`/`rowSpan` no `head` do AutoTable — ver adiante),
  tabela de despesas e rodapé de totais. Validado com PDF real baixado e aberto no Chrome
  (fornecedor com nome longo quebrando em 3 linhas, valores corretos, sem sobreposição).
  Bloco de cabeçalho (`infoRows`) segue o layout da planilha da administração (sessão 42): Tomador,
  Data do Recebimento, Data Inicial de Aplicação (= recebimento), Data Final para Aplicação, Prazo
  de Prest. de Contas e Valor Concedido, com uma coluna "PRAZO" no meio mostrando os dias de
  aplicação e de prestação de contas (`_pcPrazos(p)`). Tabela com coluna "DESCONTO (SE HOUVER)"
  entre Valor Unit. e Valor Total; título "MAPA DEMONSTRATIVO DE DESPESAS".
- **Cores do PDF no modelo da planilha (sessão 43)**: a pedido da usuária, o bloco de cabeçalho
  (`infoRows`) e a tabela de despesas passaram a usar as cores aproximadas da planilha
  `MAPA_DEMONSTRATIVO` da administração, em vez de preto/branco/cinza neutro. Cada linha de
  `infoRows` ganhou um objeto `{ label, prazo, value, bg, valueColor?, valueBold?, prazoBg?,
  prazoColor? }` (antes era um array posicional `[label, prazo, value]`) — `bg` é pintado com
  `doc.rect(...,'F')` atrás do texto da linha inteira antes de escrever (`infoRowH = 5.3`); `prazoBg`
  pinta só a coluna estreita do número de dias (65/10 no exemplo), sobre o `bg` da linha. Paleta
  (constantes `COR_*` logo antes de `infoRows`): amarelo (Tomador), verde + texto branco em negrito
  (Data do Recebimento), pêssego (as 3 linhas de datas/prazo), lilás + texto azul (os 2 números de
  PRAZO), azul claro (Valor Concedido do cadastro). **Rodapé da tabela (ajuste sessão 43, a pedido
  da usuária):** Saldo Remanescente com fundo branco; Valor Concedido com o rótulo em texto verde
  escuro (`COR_VERDE_ESCURO` = `[84,130,53]`) sobre branco e a célula do valor com fundo
  `COR_VERDE` (o mesmo da Data do Recebimento) + texto branco (`concedidoStyle`/`concedidoValorStyle`). Testado gerando um PDF real com dados simulados (sem Firestore) e
  abrindo no visualizador nativo do Chrome via `doc.output('bloburl')` num `<iframe>` — não dá para
  inspecionar cor de PDF pela pré-visualização do jsPDF sem abrir o arquivo de verdade (ver nota da
  sessão 42 duas entradas acima).
- **Zebrado da tabela de despesas, cinza mais claro que o cabeçalho (sessão 43)**: linhas
  brancas/cinzas alternadas, como a planilha — mas **não** via `alternateRowStyles` do AutoTable:
  na versão 3.8.4 (a usada aqui), essa opção pinta as linhas de índice **par** (0, 2, 4…), deixando
  a 1ª despesa cinza em vez de branca (bug real, pego só depois de a usuária comparar com a
  planilha de referência — lá a 1ª despesa é branca). Zebrado feito manualmente no `didParseCell`:
  `data.section === 'body' && data.row.index < despesas.length && data.row.index % 2 === 1` pinta
  só as linhas de índice ímpar com `COR_CINZA_LINHA`; o `data.row.index < despesas.length` exclui
  as 3 linhas de totais no fim do `body` (que têm cor própria via `styles`, sobrepondo qualquer
  zebrado). `COR_CINZA_LINHA` = `[242,242,242]` — mais claro que `COR_CINZA_HEADER` (`[217,217,217]`,
  usado no cabeçalho das colunas) a pedido da usuária.
- **Cabeçalho da tabela mesclado e cinza, sem espaço em branco (sessão 43)**: antes, a barra cinza
  "COMPROVANTE DE DESPESA" era desenhada só sobre as 3 primeiras colunas (Tipo/Nº/Data), deixando um
  espaço em branco à direita na mesma linha, e a linha de baixo (`head` do AutoTable) repetia
  **todos** os 9 títulos de coluna — diferente da planilha de referência, onde Fornecedor…Valor
  Total ficam mesclados verticalmente numa única célula cinza (sem repetir embaixo, sem linha
  divisória, texto centralizado no meio das 2 linhas). Reescrito como um cabeçalho de 2 linhas
  manual: (1) linha de cima desenha "COMPROVANTE DE DESPESA" (cinza, só sobre Tipo/Nº/Data, borda
  nos 4 lados) **e** o preenchimento cinza dos outros 6 títulos, mas só com borda em cima/esquerda/
  direita (`doc.line()`, sem a de baixo — evita linha dupla com a célula de baixo); (2) linha de
  baixo (`head` do AutoTable) só tem texto em Tipo/Nº/Data — as outras 6 células ficam com string
  vazia, `headStyles.fillColor` cinza por padrão e, via `didParseCell`, sem borda no topo
  (`lineWidth: { top: 0, right: 0.1, bottom: 0.1, left: 0.1 }`) só nessas 6 colunas — o resultado
  visual é uma única célula cinza sem linha no meio. O texto de Fornecedor…Valor Total só é escrito
  depois, no hook `didDrawCell` do AutoTable (quando já se sabe a altura real da linha de baixo),
  centralizado no meio das 2 linhas somadas (`headRowATop` até `data.cell.y + data.cell.height`) —
  não dava pra centralizar direito escrevendo antes, porque a altura da linha de baixo só é definida
  pelo AutoTable depois de montar a tabela. Não dá pra usar `columnStyles[i].fillColor`/`lineWidth`
  para pintar só a linha de baixo do cabeçalho, porque essas opções também valem para as células do
  **corpo** da coluna. As larguras de coluna (`colWidths`, incluindo o cálculo da largura "auto" de
  Descrição a partir da largura da página) viraram uma constante única, reaproveitada tanto no
  desenho manual da linha de cima quanto no `columnStyles` do AutoTable, para as duas linhas do
  cabeçalho ficarem exatamente alinhadas. Testado com PDFs reais (2, 4 e 6 despesas), conferindo em
  várias posições de zoom/scroll do visualizador do Chrome que os 6 títulos aparecem uma única vez,
  sem espaço em branco, sem linha divisória e centralizados verticalmente.
- **Datas e prazos (sessão 42)**: o formulário só tem Data do Recebimento (obrigatória), Data Final
  para Aplicação e Prazo de Prestação de Contas — a Data Inicial de Aplicação é sempre igual ao
  recebimento e é gravada automaticamente (`data_inicio_aplicacao = data_recebimento`); leitura
  via `_pcDataRecebimento(p)` (fallback para registros antigos). Prazos em dias, iguais à planilha
  da administração: aplicação = recebimento → data final contando os dois extremos
  (`_pcDiasInclusivos()`); prestação de contas = data final → prazo de prest. de contas, só a
  subtração das datas (`_pcDiasEntre()`, sem +1). Mostrados ao vivo abaixo das datas no
  formulário (`_pcAtualizarPrazosForm()`), no Detalhe (entre parênteses) e no PDF.
- **Tipo de Comprovante (sessão 42)**: Recibo, Cupom Fiscal, Nota Fiscal, Cupom de máquina
  registradora — mesma lista da aba de apoio da planilha da administração.
- **Desconto (sessão 42)**: campo opcional `desconto` em cada despesa; valor total =
  (valor unit. × quant.) − desconto (`_atualizarValorTotalDespesa()`), mesma fórmula da planilha
  da administração. Coluna "Desconto" no Detalhe ("—" quando zero) e no PDF.
  Nota: durante o desenvolvimento, a ferramenta de inspeção de PDF usada para conferir o layout
  mostrou um artefato de renderização que não existe no arquivo real — se for depurar isso de novo,
  confie no PDF baixado de verdade, não na pré-visualização.
- **Alinhamento dos 3 campos de data no formulário (sessão 43)**: os rótulos "Data Final para
  Aplicação" e "Prazo de Prestação de Contas" quebravam em 2 linhas dentro da coluna do
  `.form-grid` (4 colunas), enquanto "Data do Recebimento" ficava em 1 linha só — os 3 campos
  ficavam desalinhados ("escadinha"). Classe nova `.fp-label-nowrap` (`white-space: nowrap` +
  fonte um pouco menor, `0.74em`) nos 3 `.form-group` desses campos, no formulário "Novo/Editar
  Pronto Pagamento" (`#fp-data-recebimento`/`#fp-data-fim`/`#fp-prazo-pc`).
- **Campos vazando do modal "Nova Despesa" (bugfix, sessão 43)**: Descrição do Material/Serviço e
  Valor Total (campos que ocupam a linha inteira do `.form-grid`) vazavam para fora do modal. Causa
  e correção documentadas em `docs/site/padroes-codigo.md` (seção "CSS: `.form-group` como item de
  grid") — resumo: uma opção longa do `<select>` "Tipo de Comprovante" forçava a coluna do grid a
  crescer além do espaço disponível; `min-width: 0` em `.form-group` (aplicado a todos os modais de
  formulário do site, não só a este) resolve na raiz.

- **Justificativa/Atesto em .docx, edição de texto e "✨ Gerar com Claude" (sessão 47)** — código
  no bloco "Justificativa/Atesto em .docx" e "Gerar com Claude" de `index.html` (antes de
  "Upload para Firebase Storage"):
  - **Slots aceitam .docx:** só `justificativa_url`/`atesto_url` (`PC_CAMPOS_DOCX`); os outros
    continuam PDF/imagem (`_uploadSlotSimples()` recusa .docx fora deles e .doc antigo em todos).
    Cada slot guarda só o último arquivo enviado. Um .docx mostra "📝 .docx sem assinatura" no
    status e ganha o botão "✏️ Editar texto". A pré-visualização do painel desenha o .docx com
    docx-preview **com** cabeçalho e rodapé (`_posRenderPainelPreview()` → `_docxRenderizar()`),
    reduzido à largura do painel (`_docxAjustarLargura()`, `zoom`). O CSS global de `header` do
    site (faixa azul do topo) vazava para o `<header>` do Word desenhado — neutralizado em
    `section.docx > header/footer`.
  - **Edição de texto** (`pcEditarTextoAnexo()`/`pcSalvarEdicaoTexto()`): textarea no painel, uma
    linha = um parágrafo do corpo do Word; Enter cria parágrafo novo. Ao salvar,
    `_docxAplicarTexto(buf, linhas)` regrava só o `word/document.xml`: parágrafos iguais ao
    original (casados por LCS) ficam com o XML intacto; parágrafo alterado herda o `pPr` e a
    formatação caractere a caractere do original via diff por palavra (`_docxFormatarTextoNovo()`
    — trecho substituído herda a formatação do que saiu, trecho só acrescentado herda a do
    caractere anterior; pontuação é token separado). Parágrafo novo herda o parágrafo de cima.
    Tabelas/imagens/campos ficam "ancorados" ao parágrafo editável anterior e não são tocados;
    cabeçalho, rodapé, estilos e `sectPr` nunca são alterados. Grava um arquivo novo no Storage
    (`_pcGravarDocxNoSlot()`) e troca a URL do slot. Disponível para qualquer admin.
  - **"Baixar anexos em 1 PDF" sempre em A4:** `_pcAdicionarPdfA4()` copia como está a página que
    já é A4 (retrato ou paisagem, sem rotação — texto continua selecionável) e redimensiona/
    centraliza as demais numa folha A4 na mesma orientação, respeitando `/Rotate`;
    `_pcAdicionarImagemA4()` centraliza foto numa A4 com margem; .docx vira imagem por página
    (`_docxParaImagens()`: docx-preview fora da tela → `_docxPaginar()` divide páginas que
    "transbordam", já que o docx-preview só quebra em quebra explícita, repetindo cabeçalho e
    rodapé sem cortar parágrafo → html2canvas `scale: 2`). Toast avisa quais itens foram em .docx
    (sem assinatura). html2canvas carregado sob demanda (`PC_LIB_HTML2CANVAS`).
  - **"✨ Gerar com Claude"** (só para `PC_IA_EMAIL` = bandeira.lkp@gmail.com, `_pcIaHabilitada()`):
    botão nos slots de Justificativa e Atesto. Pré-requisitos: Recibo/NF anexado (PDF/JPG/PNG),
    campo "Modelo de documentos" preenchido no cadastro da despesa (`modelo_servico` = nome do
    serviço em Modelos de Documentos da mesma categoria, modelo em .docx) e chave da API em
    `config_privada/anthropic` (botão "🔑 Chave da API" no painel; `pcIaConfigurarChave()`).
    Fluxo no painel da direita (`_pcIa`, `_pcIaRender()`):
    (1) **Leitura** — `_pcIaExtrair()` manda o arquivo (bloco `document`/`image`) ao Claude com
    a ferramenta `registrar_dados_comprovante` (`tool_choice: auto` + instrução no system de responder só pela ferramenta — o Claude Sonnet 5.5 devolve 400 para `tool_choice` forçado e para `temperature`; se vier texto, tenta ler JSON dele; `output_config.effort: medium`; instrução de
    devolver `null` e listar em `campos_ilegiveis` o que não ler com certeza). Chamada direta do
    navegador (`anthropic-dangerous-direct-browser-access`), modelo `PC_IA_MODELO_PADRAO` ou o
    `modelo` gravado no doc de config. (2) **Conferência sem IA** — `_pcIaMontarConferencia()`
    compara fornecedor (palavras, ignorando LTDA/EIRELI/acentos), CNPJ, nº, data, quantidade,
    valor unitário, desconto e total com o cadastro, e verifica destinatário = CNPJ da UG,
    data dentro do período de aplicação, CFOP de remessa (5.9xx/6.9xx) e recibo de empresa com
    CNPJ. Divergência ou campo não lido vira pergunta (nota / cadastro / outro); alerta de regra
    exige marcar "Estou ciente". Opção (marcada) de atualizar o cadastro com os valores
    escolhidos. A leitura fica salva em `despesas[].ia_conferencia` e é reaproveitada enquanto o
    `recibo_url` não mudar ("🔄 Ler a nota de novo" força). (3) **Geração** — `_pcIaGerar()` manda
    os parágrafos numerados do modelo + dados confirmados + respostas + instruções opcionais,
    ferramenta `entregar_documento`: devolve `status: "perguntas"` (nunca inventar: data de
    recebimento, quem atesta, fornecedores pesquisados etc.) ou `paragrafos[{modelo, texto}]`;
    perguntas aparecem com sugestões clicáveis e voltam ao Claude (máx. 5 rodadas). **Fontes extras** (`_pcIaFontesExtras()`/`_pcIaBlocosFontes()`): na Justificativa vai junto a Pesquisa de mercado anexada; no Atesto, a Justificativa já anexada (conferida pela usuária) — .docx como texto, PDF/imagem como arquivo; o prompt manda usá-las e não perguntar o que já consta nelas (dados confirmados prevalecem). Lidas uma vez por geração (`ia.fontesCache`) e listadas no painel de conferência. **Quem assina o atesto** (`_pcIaHtmlSignatario()`/`_pcIaLerSignatario()`): só no Atesto, a conferência exige escolher o signatário numa lista salva em `config_privada/signatarios` (`_pcIaCarregarSignatarios()`; criada na 1ª vez com `PC_IA_SIGNATARIOS_PADRAO` — Luma, Larice, Fábio, Emilly, informados pela usuária) ou "Outro servidor" (nome/cargo/matrícula, com opção de salvar na lista — `_pcIaSalvarSignatarioNaLista()`). Se o signatário for o tomador do pronto pagamento (`_pcMesmaPessoa()`, compara nomes sem acento, 1º+último nome ou um contido no outro), a justificativa é obrigatória e o Claude acrescenta um parágrafo registrando a exceção. Pré-seleção: último usado na despesa; senão a usuária (se não for a tomadora); senão o 1º da lista que não é o tomador. Gravado em `despesas[].ia_atesto_signatario` e reaproveitado. (4) **Montagem**
    — `_docxAplicarTexto(modeloBuf, paragrafos)` usa o índice `modelo` de cada parágrafo para
    herdar a formatação do parágrafo do modelo e remove grifo/sombreamento de texto (`removerDestaques` — a usuária grifa de amarelo nos modelos o que muda; no prompt esses trechos vão entre ⟦ ⟧ via `_docxTextoParagrafosMarcados()` para orientar o Claude, e os marcadores são limpos da resposta); confirma antes de substituir arquivo já existente
    no slot. O resultado é .docx (sem assinatura) e pode ser ajustado em "✏️ Editar texto".
  - **Cadastro da despesa:** campos "CNPJ do Fornecedor" (`fd-cnpj` → `fornecedor_cnpj`) e
    "Modelo de documentos" (`fd-modelo-servico` → `modelo_servico`, opções = serviços da
    categoria do pronto pagamento) só aparecem e só são gravados para `PC_IA_EMAIL`
    (`_fdPrepararCamposIa()`); outros admins salvam a despesa sem apagar esses campos.

## Fichas do Dia (`#fichas`)

Gera em PDF as 50 fichas de atendimento do dia, a partir do modelo
`Fichas_de_atendimento_1a100.docx` (número grande + logo da DPE, `docs/logo-fichas.png`).
Aberto a todos os usuários logados; não grava nada no Firestore.

- **Data:** botões "Hoje" e "Amanhã" (`dd/mm/aa`, com o dia da semana). Sábado ou domingo →
  aviso amarelo, botão "📥 Baixar PDF" desativado e botão "Gerar para segunda-feira dd/mm/aa"
  (`_fichasProximaSegunda()`); a segunda escolhida aparece como 3º botão "Escolhida".
  Não considera feriados.
- **PDF** (`baixarFichasPDF()`, jsPDF): A4 retrato, margem 10 mm, grade 5 × 5 (células de
  38 × 55,4 mm). Folha 1 = fichas 1–25 com "MANHÃ · dd/mm/aa" no topo; folha 2 = 26–50 com
  "TARDE · dd/mm/aa". Embaixo da faixa, número em Times (46 pt para 1 dígito, 40 pt para 2) e
  o logo (15 mm). Arquivo `fichas-atendimento-AAAA-MM-DD.pdf`.
- Prévia na tela: uma ficha da manhã (1) e uma da tarde (26), em HTML (`.fichas-ficha`).
- Estado: `_fichasData` (Date escolhida), `_fichasLogoUrl` (logo em dataURL, carregado uma vez).
- Cor do botão: `.btn-fichas` (gradiente roxo), no header-nav e na landing, depois do Diário Oficial.
- **Modelo de origem:** `OneDrive - DEFENSORIA PÚBLICA DO ESTADO DO AMAZONAS\DPE - computador
  profissional\MODELOS\Fichas_de_atendimento_1a100.docx` (24 fichas por folha, 4 × 6, sem data
  nem turno). O logo saiu de `word/media/image1.png` desse .docx, reduzido para 300 px. Para
  trocar o logo, basta substituir `docs/logo-fichas.png` (mantendo a proporção ~300 × 281, usada
  em `LOGO_H`).
- **Decisões da usuária (sessão 50):** 25 por folha (manhã e tarde em folhas separadas); fim de
  semana avisa e sugere a segunda; acesso para todos os logados; turno e data juntos no topo.
- **Como conferir o PDF sem baixar:** no navegador de teste, trocar `window.jspdf.jsPDF` por um
  wrapper cujo `save()` guarda `output('datauristring')`, chamar `baixarFichasPDF()` e mandar o
  texto para um receptor local (`http.server` de uma requisição só) que grava o .pdf; depois
  renderizar as páginas com `pdfplumber`. Foi assim que o PDF de 16/10/26 foi validado.

## Viagens e Eventos (`#viagens-eventos`)

Botão visível a **todos os usuários logados** (viewer e admin), diferente de Prestação de
Contas — só os controles de edição (➕/✏️/🗑️) são admin-only, decididos no próprio
`renderViagensEventos()`/`_viagensAbrirDiaModal()` via `userRole === 'admin'`.

Duas sub-abas próprias da seção (`_viagensSubTab`, não usa o sistema global de abas de
Designações): **📅 Calendário** e **📋 Lista** — ambas leem a mesma fonte de dados, dois
tipos de evento guardados em coleções separadas:

| # | Título | Campos | Coleção Firestore | Cache localStorage |
|---|--------|--------|--------------------|---------------------|
| 1 | 🧳 Eventos e Próximas Viagens Previstas | `data_inicio`, `data_fim`, `membro`, `motivo` + processo/portaria (ver abaixo) | `viagens_tabela1_admin/{id}` | `pma-viagens-tabela1` |
| 2 | 📅 Viagens Trimestrais | `local`, `data_inicio`, `data_fim`, `motivo`, `membro` + processo/portaria (ver abaixo) | `viagens_tabela2_admin/{id}` | `pma-viagens-tabela2` |

**Anos (desde 11/12/2026):** os botões de ano do Calendário e da Lista saem de
`_desigAnosDisponiveis()` (2026 até o ano seguinte ao atual), não mais fixos em 2026/2027. A Lista
mostra o evento se ele **tocar** o ano/mês escolhido (antes era só pela data de início): uma viagem
de 28/12/2026 a 03/01/2027 aparece em 2026/Dezembro e em 2027/Janeiro.

**Sub-abas em cartões (sessão 64):** os 3 botões (📅 Calendário, 📋 Lista, 🚤 Lanchas) são cartões
com ícone, título e descrição (`.vst-ico`/`.vst-tit`/`.vst-desc`), no mesmo formato das abas de
Designações (`.tab-button`), mas com classe própria `.viagens-subtab-btn` (o `.tab-button` é mexido
por `showSection()`/`showTab()`) e na cor grafite da seção. No celular os 3 cabem lado a lado.

**🚤 Lanchas (3ª sub-aba, sessão 64):** um **cartão por prestador** (`.lanchas-bloco`, borda
colorida, faixa `.lanchas-cab` com o nome, corpo `.lanchas-corpo`), cada um com cor própria pelo
campo `cor` → `LANCHAS_CORES` (azul, verde, rosa, laranja, roxo; aplicada via variáveis CSS `--lc` e
`--lc-claro` na faixa, borda, quadro de informações e cabeçalho das tabelas). Ordem e cores: **Expresso Anneth Martins** (Itacoatiara ⇄ Urucurituba, Anneth Martins I e
V, com telefones, Instagram e Wi-Fi a bordo) e **Lancha do Dib** (Itacoatiara ⇄ Urucará, só
telefone) e **Lancha A. Felipe**, também conhecida como Nagibe (seg a sáb, uma tabela por trecho: Urucará →
Itapiranga 6h, São Sebastião do Uatumã → Itapiranga 6h15, Itapiranga → Urucará 11h, Itapiranga →
São Sebastião do Uatumã 11h; tel. (92) 9138-0808; R$ 80,00 por trecho,
mesmo valor para Urucará ou São Sebastião do Uatumã; aviso amarelo do recibo/CNPJ). `telefones: []` esconde a linha 📞.
**Exp. Bianca II Viagens** (Urucurituba ⇄ Itacoatiara, do panfleto: saídas de Urucurituba 7h
seg–sex, 11h sáb, 14h dom; voltas de Itacoatiara 14h seg–sex, 17h sáb e dom; 3 telefones; R$ 45,00 por trecho). Tem
`aviso` — faixa amarela (`.lanchas-aviso`) "⚠️ Sem CNPJ", importante para a prestação de contas de
pronto pagamento de Pessoa Física.
**Expresso BAE Urucurituba** (cartão verde, entre o Anneth Martins e o Bianca II, que é rosa; tel. (92) 9375-1229; Wi-Fi a
bordo; R$ 45,00 por trecho): Urucurituba → Itacoatiara 7h todos os dias; Itacoatiara →
Urucurituba "10h30 ou 11h00 ¹" de seg a sáb (alterna, com nota) e 15h no domingo. Cada bloco tem um quadro do prestador e duas tabelas Horário/Lancha/Dias (uma por
sentido), mais notas opcionais. **Conteúdo fixo, sem Firestore e sem edição pelo site:** tudo vem
do array `LANCHAS_INFO` (um item por prestador; `valor`, `instagram`, `extras` e `notas` opcionais — `valor` aparece
como "💵 Passagem: … (ida ou volta)" no quadro do prestador, usado no Anneth Martins, R$ 45,00;
quando o preço muda conforme o destino, usa-se `trechos[].valor`, selo verde ao lado do título da
tabela — Lancha do Dib: R$ 140,00 Itacoatiara ⇄ São Sebastião do Uatumã e R$ 150,00 Itacoatiara ⇄
Urucará; `rota` mostra o caminho da lancha no quadro do prestador). Na volta, a passagem em São
Sebastião do Uatumã está como "06h15 (aprox.)" (15 min depois da saída de Urucará, decisão da usuária) e é
desenhado por `_viagensLanchasHtml()`/`_viagensLanchasPrestadorHtml()` (CSS `.lanchas-*`).
Prestador novo = novo item no array. Fonte: panfleto do prestador (nov/2026). Para mudar
um horário, editar só `LANCHAS_INFO`. Visível a todos os logados.

**🧾 Cotação de viagem (dentro da sub-aba Lanchas, sessão 64):** botão "🧾 Montar cotação"
(`.cot-barra`) abre o modal `#cotacao-overlay` (`_cotAbrir()`): origem, destino, data da ida, data
da volta (opcional), passageiros (um nome por linha) e observação. Tudo vem de `LANCHAS_INFO` —
**nada é gravado no Firestore** (decisão da usuária). `_cotOpcoes()` achata o array em uma opção
por linha de horário, lendo origem/destino do título "Origem → Destino" e os dias de
`seg/ter/qua/qui/sex/sáb/dom` (`COT_DIAS`); valor numérico de `trechos[].valor` ou `valor` do
prestador (`_cotValorNum()`); CNPJ do campo `cnpj` (ou "Sem CNPJ" com `semCnpj: true`, senão "Não
informado"). `_cotEstado()` filtra pelo dia da semana de cada data e ordena por horário; todas as
lanchas vêm marcadas e a usuária desmarca as que não quer (`_cotDesmarcadas`, chave
"perna|índice"). Saídas: **⬇️ Baixar PDF** (`_cotBaixarPDF()`, jsPDF + AutoTable, A4 retrato, logo
das Fichas do Dia via `_fichasCarregarLogo()`, uma tabela por perna com Horário/Prestador/Lancha/
Valor/Total (valor × nº de passageiros, mínimo 1)/Telefones/CNPJ, quadro amarelo com avisos e notas
dos prestadores escolhidos — o `aviso` entra sempre; uma nota que começa com marcador (¹ ² … `COT_MARCADORES`)
só entra se algum horário marcado daquele prestador tiver o mesmo marcador (`_cotAvisos()`),
 arquivo `cotacao-lancha-<origem>-<destino>-<data>.pdf`) e **📋 Copiar
texto** (`_cotTexto()`, para WhatsApp). No PDF os emojis saem (`_cotSemEmoji()`) porque a fonte do
jsPDF não os tem, e "→" vira "para". Botões secundários usam `.cot-btn-sec`, **não**
`.btn-cancelar` (que é `display:none` por padrão no site).

**Processo e portaria (opcionais, ambas as tabelas):** `processo_tipo` (`"SEI"`/`"SGI"`, select) +
`processo_numero` (texto livre) — mesmo padrão do campo "Processo" do formulário de Afastamentos
([index.html:3958](polo-medio-amazonas/index.html:3958)); e `portaria_url` — **só o link**, sem
campo de número manual (diferente de Plantão: aqui o rótulo é sempre o extraído automaticamente
da URL, decisão explícita da usuária pra manter o formulário mais enxuto). Renderização:
`_viagensProcessoHtml(ev)` (`"SEI: NNNN"` ou `"—"`) e `_viagensPortariaHtml(ev)` — sem
`portaria_url` mostra `"—"`; com `portaria_url`, sempre `_rotuloEdicaoDiario(url)` (a mesma
função genérica do Plantão que extrai "Edição NNNN" da URL, `.../Edicao_NNNN...`, caindo em
"Abrir PDF" sem padrão reconhecível). Aparecem como 2 colunas extras na Lista ("Processo" e
"Portaria") e como uma linha extra compacta no modal de detalhe do dia do Calendário. Todo texto
livre desses campos passa por `_viagensEscHtml()`; os atributos `href` usam `_viagensEscAttr()`
(aspas escapadas) — **nunca** só `_viagensEscHtml()`/`esc()` dentro de um atributo, ver nota de
segurança abaixo.

**Por que coleção (um doc por evento) e não um doc único com array:** o Calendário precisa
posicionar cada evento nos dias certos, o que exige datas reais (`data_inicio`/`data_fim` em
`YYYY-MM-DD`) em vez do texto livre que a v1 desta seção usava (ex: `"21 a 23/05/2026"`). Com
datas reais, a Lista passou a fazer sentido **ordenada automaticamente por `data_inicio`** —
substituiu o mecanismo de inserir/excluir linha em posição arbitrária da v1 (decisão da
usuária: adicionar/remover continua livre, só não há mais reordenação manual fora da ordem
cronológica).

### Calendário

`_viagensRenderCalendario()` desenha uma grade mensal com os eventos das **duas tabelas ao
mesmo tempo**, coloridos por tipo (cinza-grafite = tabela 1, azul = tabela 2) — não há seletor
de tabela no calendário. Navegação: botões de ano fixo (2026/2027, `_viagensCalAno`) + uma
linha de 12 botões de mês (`#viagens-cal-mes-filtro`, mesmo estilo `.viagens-filtro-btn` da
Lista, `_viagensMudarMesDireto(idx)` seta `_viagensCalMes` direto) — substituiu as setas
"Mês anterior/Próximo mês" da v1 a pedido da usuária, pra reaproveitar visualmente o mesmo
seletor que ela já gostava na Lista. Sem botão "Ano todo" aqui (não tem equivalente visual
numa grade de um mês só).

- **Barra contínua ao longo do intervalo, sem precisar clicar:** cada evento aparece como uma
  barra colorida em todos os dias entre `data_inicio` e `data_fim` — cantos arredondados só
  nas pontas reais (`start`/`end`/`solo`), quadrados no meio (`mid`), texto do rótulo
  (`_viagensRotuloEvento`: `membro` na tabela 1, `local` na tabela 2) só no primeiro dia pra
  não repetir a mesma frase em cada célula. Hover mostra o detalhe completo via `title`
  (`_viagensDetalheEvento`, escapado com `_viagensEscAttr` — cuidado extra pra aspas dentro de
  atributo, que `_viagensEscHtml` sozinho não cobre).
- **Motivo distribuído nos dias seguintes (só Tabela 1):** decisão da usuária de restringir só
  à Tabela 1 (Eventos e Próximas Viagens) — a Tabela 2 tem um comportamento próprio, mais
  simples: `local` no offset 0 (1º dia do evento), `membro` fixo no offset 1 (2º dia), vazio
  do offset 2 em diante — não é uma distribuição/empacotamento, é só um segundo campo fixo
  (pedido da usuária depois de ver o Local sozinho na barra). Ambos os offsets usam
  `_viagensDiffDias(data_inicio, diaStr)`, então em evento de 1 dia só o `membro` nunca aparece
  na barra (só no hover/clique — não existe "2º dia"). `_viagensEventosDoMes()` pré-calcula
  `ev.motivoChunks` só para eventos da
  tabela 1 (`_viagensDistribuirMotivo(motivo, nDiasContinuacao)`) — empacota o **máximo de
  palavras inteiras** que cabem em cada dia (nunca corta no meio), até `VIAGENS_MOTIVO_MAX_CHARS`
  (22 caracteres, afinado empiricamente pro font-size/padding de `.viagens-cal-bar` em 1280px —
  testado sem overflow real, via `scrollWidth > clientWidth`, em motivos curtos e longos) — não
  é mais uma divisão balanceada por tamanho médio (v1 dessa feature), é greedy: cada dia pega o
  quanto couber, sobra vai pro(s) dia(s) seguinte(s); se o texto acabar antes dos dias, os dias
  restantes ficam vazios; se os dias acabarem antes do texto, o resto só aparece no hover/clique.
  No render, `_viagensDiffDias(data_inicio, diaStr)` calcula o offset
  real do dia dentro do evento (não relativo à grade visível): offset 0 = Membro/Servidor,
  offset N = `motivoChunks[N-1]`. Evento de 1 dia só não tem "dias seguintes" — o Motivo fica
  só no hover/clique, igual antes. Se o evento atravessa a virada do mês, o texto continua
  fluindo normalmente na página do mês seguinte (o offset é sempre relativo à data real de
  início, não ao 1º dia visível) — o nome do Membro **não** reaparece nessa página nova,
  decisão explícita da usuária.
- **Empilhamento sem sobrepor:** `_viagensEventosDoMes()` faz um algoritmo guloso de "lanes"
  (varre os eventos do mês ordenados por `data_inicio`, cada evento pega a primeira lane cujo
  último evento já terminou) — eventos que se sobrepõem no tempo (ex: dois eventos que passam
  por 15/06) ficam em lanes diferentes e alinhadas verticalmente em todos os dias do mês; dias
  sem evento numa lane recebem um spacer invisível (`.empty-spacer`) só pra manter o
  alinhamento das lanes abaixo.
- **Destaque do dia de hoje:** classe `.hoje` comparando com `_viagensHojeStr()`.
- **Clique em qualquer dia** (mesmo vazio) → `_viagensAbrirDiaModal(ano,mes,dia)` — modal
  lista os eventos das duas tabelas que cobrem aquele dia, com ✏️/🗑️ por admin, e dois botões
  "➕" (um por tabela) que já abrem o formulário com a data pré-preenchida.

### Formulário de evento

Um único modal (`#viagens-form-overlay`) reaproveitado pelas duas tabelas —
`_viagensAbrirForm(tabela, id, ano, mes, dia)` alterna a visibilidade do grupo "Local"
(`#viagens-form-local-group`, só tabela 2) e preenche o formulário se `id` for passado
(edição). Campo Local é um `<select>` fixo com os 6 municípios do Polo (Itacoatiara,
Itapiranga, São Sebastião do Uatumã, Silves, Urucará, Urucurituba) + opção "Outro" que revela
um campo de texto livre — decisão da usuária pra evitar erro de digitação/duplicidade
("Urucara" vs "Urucará"). `_viagensSalvarEvento()` valida datas (fim ≥ início) e campos
obrigatórios antes de gravar.

### Lista

Uma tabela por tipo (mesmo layout visual da v1), lida de `_viagensEventos[n]` — sempre
ordenada por `data_inicio` (nunca reordenada manualmente). Filtro por ano + mês
(`_viagensRenderListaFiltro`, classe própria `.viagens-filtro-btn` — não usa mais a
`.month-filter-btn` genérica do site, pra não puxar o tamanho/cor padrão das outras seções):
dois botões de ano fixo (2026/2027, `_viagensFiltrarAno`) à esquerda, depois "Ano todo"
(remove o filtro de mês dentro do ano selecionado) + os 12 meses (`_viagensFiltrarMes`).
`_viagensListaFiltro[n]` é `{ ano, mes }` — `_viagensAnoMesAtual()` inicializa com o ano
vigente (`new Date().getFullYear()`) e `mes: 'todos'`. Texto das células (`motivo`/`membro`/`local`)
sempre escapado via `_viagensEscHtml()` — nunca interpretado como HTML, mesmo em modo leitura.

**Filtro de cidade (só Viagens Trimestrais, tabela 2 — sessão 41):** linha extra de botões
(`#viagens-lista-cidade`) abaixo do filtro de ano/mês: "📍 Todas as cidades" + as 5 cidades de
`VIAGENS_CIDADES` (Itapiranga, São Sebastião do Uatumã, Silves, Urucará, Urucurituba). Estado em
`_viagensListaCidade` (`'todas'` ou o nome), trocado por `_viagensFiltrarCidade(idx)` (recebe o
índice, não o nome, pra não precisar escapar acento/espaço no `onclick`). Combina com ano/mês
(filtros cumulativos) e compara `ev.local` sem diferenciar maiúscula/minúscula. Não afeta o
Calendário nem a tabela 1.

**Seed inicial:** `VIAGENS_TABELAS[n].seed` — os mesmos registros do PDF "Nova Funcionalidade
no site" (sessão 33), agora com `data_inicio`/`data_fim` reais em vez do texto livre original.
Só aparece um botão "⬇️ Importar dados iniciais" (admin, na Lista) quando a coleção
correspondente está vazia — `_viagensImportarSeed(n)` grava tudo num único `db.batch()`. Nunca
roda sozinho; é sempre uma ação explícita do admin.

**Regra do Firestore:** `viagens_tabela1_admin`/`viagens_tabela2_admin` têm `allow write: if
isAdmin()` em `firestore.rules` (leitura já coberta pela regra genérica de qualquer coleção).
Precisa de `firebase deploy --only firestore:rules` pra valer em produção — mesma pegadinha já
documentada na sessão do Plantão (commitar a regra sozinho não publica).

## Audiências (`#audiencias`)

Pauta semanal de audiências por DP (1ª–6ª de Itacoatiara), importada de um ZIP de PDFs (admin:
botão "📥 Importar Pauta (ZIP)" ou arrastar o ZIP em qualquer lugar do site). O arrastar global
(`_audIniciarDropGlobal()`) é ligado no login (`onAuthStateChanged`), para qualquer papel — os
eventos conferem `userRole === 'admin'` na hora. Até a sessão 63 só ligava ao abrir Audiências já
como admin, então numa aba nova (papel ainda não carregado) ou fora da seção a pasta não era aceita;
quando o papel muda, `#audiencias` é redesenhada se estiver aberta. Visitante que solta arquivo
recebe o toast "Só administradores podem importar audiências". Drop já tratado por outra área
(`e.defaultPrevented` — encaminhamento de Estagiários, modal de Anexos) é ignorado pelo global, que
antes também mandava esse arquivo para a importação de audiências. Texto extraído no
navegador com PDF.js (`_audExtrairTextoPdf()`), blocos lidos por `_audParsearTexto()`.

- **Duas origens, mesmo botão:** ZIP do **Projudi** (varas de Itacoatiara, cabeçalho
  "PODER JUDICIÁRIO" + nome da vara) e ZIP do **SEEU** (execução penal — cabeçalho
  "TJAM - <vara>": "VEP de Itacoatiara - Regime …" ou, desde 09/11/2026, "Corregedoria de
  Presídios e outros Procedimentos da Comarca de" — qualquer linha "TJAM - " vale, sessão 56). A origem é detectada PDF a PDF (`_audEhSeeu()`), não
  pelo nome do arquivo.
- **DP:** área pela vara (`AUD_AREA_KEYWORDS`) + paridade do dígito antes do 1º "-" do processo
  (`AUD_DP_POR_AREA`). O SEEU é sempre `criminal` (par → 5ª DP, ímpar → 6ª DP), qualquer que seja
  o sufixo do processo (`.4700`/`.4701`).
- **Violência doméstica é criminal** (sessão 60): a 2ª Vara de Itacoatiara (Juizado Especializado da
  Violência Doméstica) e qualquer vara com "violência"/"Maria da Penha"/"juizado especializado" →
  `criminal` (5ª/6ª DP). Essa regra vem **antes** de Família, porque o nome completo tem
  "Familiar". O Projudi corta o nome da vara ("…Juizado Especializado da Violência"); se vier só
  "2ª Vara da Comarca de Itacoatiara", também vira criminal. Audiências já salvas com `dp` nulo
  têm a DP recalculada ao carregar a semana (`_audCompletarDps()` em `_audCarregarSemana()`).
- **Particularidades do SEEU** (sessão 51): o cabeçalho de página se repete no meio dos blocos e
  é removido antes do parsing (sessão 53: também o formato com "PODER JUDICIÁRIO", "Edital de" e
  "Data Inicial" entre as linhas, visto na pauta de 26/10/2026) (senão gruda no nome do réu); nomes de réu/autor quebrados em
  várias linhas são juntados numa pessoa só (`_juntarPartes`, execução penal tem uma parte de
  cada lado); sem linha "Data Inicial/Data Final", o período vem do nome do ZIP
  (`…_19-10-2026_a_25-10-2026.zip`).
- **Aviso de problemas (sessão 56):** ao fim da importação, se algo falhou ou entrou incompleto, o
  modal fica aberto com a lista (`_audListaProblemas()`, estilo `warn`/`error` de `_audSetStatus()`)
  até clicar em "Fechar" (`#aud-import-fechar`; clicar fora não fecha, e durante a importação não
  fecha). Itens: arquivo com erro, PDF ilegível ou sem audiência, bloco sem número de processo
  (`descartados` de `_audParsearTexto()`), audiência sem DP ou sem data/hora (`problemas` de
  `_audProcessarPauta()`). Cada arquivo tem try/catch próprio — a falha de um não para os outros.
- **Gravação por origem:** `_audSalvar()` lê o documento da semana e substitui só as audiências
  da mesma origem do ZIP importado, mantendo as da outra (reimportar o Projudi não apaga o SEEU e
  vice-versa). Sem `origem` = Projudi (dados antigos).
- **Um botão para tudo (sessão 52):** "📥 Importar" (ou arrastar) aceita vários arquivos de uma
  vez e reconhece o tipo pelo conteúdo (`_audArquivosSelecionados()`): ZIP com
  `Copia_Integral_<processo>.pdf` → cópias integrais; outro ZIP → pauta; CSV cujo cabeçalho tem
  `processo` e `DPE` → classificação. Ordem de processamento: pautas → CSVs → cópias.
- **Pasta descompactada / PDFs soltos (sessão 57):** dá para arrastar a pasta da semana inteira
  (ex.: `PROJUDI_Pauta_Itacoatiara_16-11-2026_a_22-11-2026/` com `Pautas/`, `Copias_Integrais/`,
  `Resumos/`, `Textos/` e CSVs) ou escolher pelo link "🗂️ selecione uma pasta" (`webkitdirectory`).
  `_audColetarDrop()` entra nas subpastas (`webkitGetAsEntry`) e guarda o caminho em `f._audPath`
  (`_audCaminho()`). PDFs soltos são agrupados pela pasta de topo (o nome dá o período):
  `Copia_Integral_*.pdf` → cópias, demais PDFs → pauta. ZIP e arquivo solto viram o mesmo formato
  de entrada `{path, buf(), blob()}` (`_audEntradasZip()`/`_audEntradaArquivo()`). Num lote com
  vários arquivos, `.txt`, `processos.csv`, `indice_textos.csv` e afins são ignorados sem aviso
  (contados no resumo); `classificacao_previa.csv` só é usada se não vier a classificação revisada.
- **Só cópias DPE (sessão 57):** `_audImportarCopias()` só envia a cópia se a classificação gravada
  na semana for **SIM ou POSSÍVEL** (o CSV do mesmo lote é importado antes). NÃO → fica de fora
  sem aviso (contada no resumo); sem classificação → aviso, e a cópia não sobe. Vale para ZIP e
  para PDFs soltos.
- **Pauta parcial:** o ZIP pode ser de um dia só (`…_22-10-2026_a_22-10-2026.zip`) ou só de
  algumas varas. `_audSalvar()` troca só as audiências da mesma origem, dentro do período do ZIP
  **e da mesma pauta** (campo `pauta` = nome do PDF sem o número de ordem, `_audChavePauta()`,
  sessão 53); audiências antigas sem `pauta` casam pela vara. Um ZIP só das varas criminais não
  apaga Família/Cível; o período da semana vira a união. Arquivos que não são PDF dentro do ZIP
  (`.md`, `.csv`, `Resumos/*.txt`) são ignorados — o CSV de classificação precisa ir separado (ou arraste a pasta inteira).
- **Nomes quebrados (sessão 53):** no Projudi, linha que começa com DE/DA/DO/DOS/DAS/E ou tem
  uma palavra só continua o nome anterior (`CONTINUA_NOME` em `_parsearPartes`). Limitação: um
  corréu de nome com uma palavra só seria juntado ao anterior.
- **Classificação DPE (CSV `processo;DPE;observações`, `;` e aspas, UTF-8 ou Windows-1252):**
  gravada em `classificacao` da semana mais recente cuja pauta tem o processo
  (`_audImportarClassificacao()`). Na tabela, selo `DPE: SIM/NÃO/POSSÍVEL` (`.aud-dpe-*`) que abre
  as observações (`<details>`); botão "🟢 Só DPE" (`audSoDpe`, SIM + POSSÍVEL) filtra a tela e as
  exportações. DOCX/XLSX ganham a coluna "DPE" depois de "Processo".
- **Nº de defensores (sessão 63):** coluna opcional `defensores` no CSV
  (`processo;DPE;defensores;observações`, vazia nos "NÃO"), gravada como `defensores` na
  classificação. Com 1 defensor nada muda; com 2 ou mais (e DPE = SIM/POSSÍVEL) aparece, logo abaixo
  do selo DPE, o selo amarelo "👥 N defensores" (`.aud-dpe-def`, `_audDefensoresExtra()`). Sem coluna
  nova: nas exportações a coluna "DPE" vira "SIM (2 defensores)" (`_audDpeTexto()`). CSV antigo,
  sem a coluna, continua funcionando.
- **Dia da semana (sessão 63):** `_audRenderTabela()` insere, antes de cada grupo de audiências do
  mesmo dia, uma linha mesclada (`tr.aud-dia`, `colspan` = nº de colunas) com "Segunda-feira
  30/11/2026" etc. (`_audDiaSemana()`). Depende de as audiências virem ordenadas por data
  (`_audOrdenar()` ao salvar, `_audSortKey()` no Compatibilizar). Também nas exportações, com o
  texto "Terça-feira — 01/12/2026": no XLSX, linha com `mergeCells` (as linhas de dados deixaram de
  ser `6 + idx` e usam o contador `linhaAtual`); no DOCX, linha com `gridSpan` e `keepNext`.
- **Cópias integrais:** cada PDF vai para o Storage em `audiencias-copias/{semana}/{processo}.pdf`
  (`_audImportarCopias()`, barra de progresso no modal, aviso ao fechar a aba durante o envio,
  `contentDisposition: attachment`). Semana pela data do nome do ZIP; semana já passada é recusada.
  Botão "📄 Cópia integral · NN MB" na linha (`_audBaixarCopia()`, `getDownloadURL()`), para todos
  os logados, só enquanto a semana da audiência não terminou. Na segunda seguinte os PDFs são
  apagados (site + GitHub Actions — ver `docs/firebase.md`).
- **Tela:** selo "SEEU" (`.aud-badge-seeu`) ao lado do processo; coluna Vara mostra
  "VEP de Itacoatiara - Regime Aberto" etc. As audiências do SEEU entram nos filtros por DP e no
  preset "Criminal", e nas exportações DOCX/XLSX, em ordem de data/hora (`_audOrdenar()`).

## Estagiários e Residentes (`#estagiarios`)

Sessão 62 (23/11/2026). Primeiro dia de cada estagiário e residente do Polo, por área.

- **Acesso:** todos os logados veem a lista; só admin vê ➕ Novo cadastro, ✏️, 🗑️ e 📄 (PDF).
- **Layout:** 4 cartões (`EST_AREAS`: familia, civel, registro, criminal), cada um com as
  subtabelas Estagiários e Residentes (ordem pelo primeiro dia). Colunas: Nome · Primeiro dia (com
  tempo no Polo, `_estTempo()`). Botão também no header-nav e na landing (`.btn-estagiarios`, verde).
- **Tipos** (`EST_TIPOS`): `estagiario` (graduação), `estagiario_medio` (nível médio — subtabela só aparece
  na área se houver alguém, `soSeHouver`) e `residente`. Nível médio criado a pedido da usuária: o CEA
  às vezes manda o encaminhamento como "graduação" (caso Heloisa); o tipo é corrigido no formulário.
- **Amarelo:** 3 meses antes do prazo máximo do contrato (`_estSituacao()`): estagiário (graduação ou
  nível médio) 2 anos → amarelo a partir do 1º dia + 21 meses; residente 3 anos → a partir de + 33 meses.
  Mostra "⏳ Completa N anos em dd/mm/aaaa" (depois, "⚠️ Completou N anos em …").
- **Formulário** (`#est-form-overlay`, `abrirFormEstagiario(id?)`/`salvarEstagiario()`): arrastar ou
  escolher o PDF do encaminhamento → `_estArquivoEscolhido()` extrai o texto com PDF.js
  (`_audCarregarPdfJs()`) e `_estLerEncaminhamento()` preenche nome ("encaminho … GRADUAÇÃO NOME EM
  MAIÚSCULAS", ou o nome do arquivo depois do último "-"), tipo (ASSUNTO com "residen"/"estagi") e
  primeiro dia ("a partir de 13 de Janeiro de 2025" ou "a partir de 26/03/2026" — procurado no texto **sem espaços**, porque o
  PDF.js parte palavras: "d e 202 5"). Área sempre escolhida à mão.
- **Dados:** `secoes/estagiarios_residentes` `{ pessoas: [{id, nome, tipo, area, data_inicio, pdf_path,
  pdf_nome}], atualizado_por, atualizado_em }` — sempre regravado inteiro (`_estSalvarLista()`).
- **PDF:** Storage `prestacoes-contas/_estagiarios/{id}-{timestamp}.pdf` (aproveita a regra admin-only
  de `prestacoes-contas/**`). Grava-se só `pdf_path` — **nunca a URL de download**, porque o doc em
  `secoes` é legível por qualquer logado e a URL com token abriria o arquivo para todos.
  `abrirEncaminhamentoEstagiario()` pede `getDownloadURL()` no clique (abre a aba antes, contra
  bloqueio de pop-up). Substituir o PDF ou excluir o cadastro apaga o arquivo antigo.

## Cache localStorage (elimina flash de dados)

| Chave | Conteúdo |
|-------|---------|
| `pma-ferias-folgas` | HTML da seção Férias/Folgas/Licenças |
| `pma-atr-celulas` | células JSON de Atribuições |
| `pma-adote-celulas` | células JSON de Adote |
| `pma-adote-expandir` | HTML do bloco Expandir |
| `pma-plantao-fs` | docs brutos de `plantao_admin` |
| `pma-viagens-tabela1` | linhas da tabela "Eventos e Próximas Viagens Previstas" |
| `pma-viagens-tabela2` | linhas da tabela "Viagens Trimestrais" |
| `pma-afastamentos-fs` | docs brutos de `afastamentos_admin` |
| `pma-equipe-fs` | docs brutos de `afastamentos_equipe` |
| `pma-secao` | última seção visitada (restaura na recarga) |
