# Revisão de design — Liber 1.0

Status: **P1-1, P1-2, P1-3, P1-4 e P2-5 aprovados e aplicados na 1.0** (capturas do resultado em [`design-review/final/`](design-review/final/)). Os demais itens (P2-6 a P3-11) seguem como proposta para a 1.1.

## Como foi feita

- Capturas da janela do próprio app (Qt, plataforma `offscreen`, `QWidget.grab()`), em 1280×800 e 780×800. Não foi usado navegador.
- Dados de exemplo: um PDF de 6 páginas com 3 capítulos, 14 páginas de HQ sintéticas e 3 EPUBs recentes com capas lisas. As capturas ficam em [`design-review/capturas/`](design-review/capturas/).
- O `?` no lugar do travessão em "Capítulo 1 ? A biblioteca" vem da fonte do PDF de exemplo, não do app.
- Limites: não testei Windows/macOS nem telas HiDPI; a estante inicial é animada e só vi quadros estáticos (ver item 9).
- Mockups em [`design-review/`](design-review/) são desenhos com as fontes e a paleta do app, não telas funcionais.

## Telas capturadas

| Estado | Arquivo |
| --- | --- |
| Primeira abertura (estante de exemplo) | `01-primeira-abertura.png`, `14-primeira-abertura-en.png` |
| Início com EPUBs recentes | `02-inicio-com-estante.png` |
| Livro vazio / Mangá vazio | `03-livro-vazio.png`, `04-manga-vazio.png` |
| Carregamento | `05-carregamento-pdf.png` |
| Erro / aviso | `06-erro-pdf.png`, `07-aviso-manga.png` |
| Livro carregado, com editor, janela estreita | `08-…`, `09-livro-bloco-editor.png`, `10-livro-janela-estreita.png` |
| Mangá carregado, janela estreita | `11-manga-carregado.png`, `12-manga-janela-estreita.png` |
| Diálogo de URLs | `13-dialogo-urls.png` |

## O que funciona (manter)

- Identidade coerente: papel quente, tinta escura, selo vermelho `#b8432b`, Fraunces nos títulos e Inter na interface.
- A tela de abertura (escura, título grande, estante) tem personalidade; o espaço de trabalho claro é calmo e legível.
- O espaço de trabalho do livro tem boa estrutura em três colunas (dados → estrutura → prévia), e o editor aberto sob o bloco selecionado é uma boa ideia.

## Melhorias priorizadas

Escala: **P1** corrige confusão ou acessibilidade e é barato; **P2** ganho claro, esforço médio; **P3** acabamento.

### P1-1. Estados vazios pequenos e duplicados

**Observado** (`03`, `04`): título de 28 px, texto de 12 px e um botão flutuam no meio de 800 px de tela vazia. O mesmo botão aparece duas vezes ("Importar PDF" no cabeçalho e no centro; no mangá, as quatro fontes também aparecem duas vezes). A descrição quebra deixando "EPUB." sozinho numa linha.

**Proposta** (`design-review/A-estado-vazio.png`): transformar o centro numa área de soltar arquivo (cartão em papel claro com borda tracejada, ícone, "Solte um PDF aqui", botão primário), com os três passos (Importar → Revisar → Gerar) abaixo. Com o estado vazio assumindo a ação, o botão do cabeçalho só aparece quando já existe conteúdo. Mangá: o mesmo cartão com as quatro fontes como blocos iguais.

![antes/depois](design-review/A-estado-vazio.png)

### P1-2. Contraste do texto secundário

**Medido** a partir das cores do tema (`liber/appearance.py`): `TEXT_3 #9a8b76` sobre `PAPER` dá **2,8:1**, abaixo dos 4,5:1 do WCAG AA. É usado em rótulos de campo ("Autor", "Idioma"), contadores ("15 blocos"), filtros inativos, "EN" inativo e números de página das miniaturas. `#7c6f5c` na legenda da estante sobre o fundo escuro dá cerca de 3,5:1.

**Proposta** (`design-review/E-contraste.png`): `TEXT_3` → `#74654f` (4,8:1) e a legenda da estante → `#a89a84` (6,3:1). Mudança de uma linha em cada constante, sem alteração de layout.

![contraste](design-review/E-contraste.png)

### P1-3. Carregamento sem contexto

**Observado** (`05`): durante a análise só há uma linha vermelha de ~2 px sob o cabeçalho e o texto "Analisando PDF..." em itálico de 12 px no rodapé. O corpo continua mostrando o estado vazio com o botão desabilitado. "Cancelar" surge no cabeçalho e **empurra** o seletor PT/EN para a esquerda (deslocamento de layout).

**Proposta** (`design-review/B-carregamento.png`): cartão no corpo com o nome do arquivo, a etapa atual, barra de progresso (determinada quando o motor informa páginas, indeterminada nos demais casos) e **Cancelar** dentro do cartão. O cabeçalho reserva o espaço do botão para não mover os controles. Depende de o motor de análise expor etapa/progresso; sem isso, usar só a barra indeterminada e o nome do arquivo.

![carregamento](design-review/B-carregamento.png)

### P1-4. Erro só no rodapé (e num diálogo genérico)

**Observado** (`06`): a falha aparece como uma linha de 12 px no rodapé, mais um `QMessageBox` do sistema; a tela atrás não muda e não oferece caminho de saída.

**Proposta** (`design-review/C-erro.png`): cartão de erro no corpo (título em linguagem simples, causa, "O que fazer", ações **Escolher outro PDF** e **Detalhes** para a mensagem técnica). O diálogo modal deixa de ser necessário. O rodapé mantém a linha curta em tom de falha.

![erro](design-review/C-erro.png)

### P2-5. Diálogo de URLs

**Observado** (`13`): os links aparecem em Fraunces (serifa), ruim para URLs; botões padrão Fusion sem hierarquia (Importar e Cancelar iguais); "2 pronto**s**" sem dizer quais linhas foram descartadas.

**Proposta** (`design-review/D-dialogo-urls.png`): título em serifa, campo em fonte da interface (ou monoespaçada), marca ✓/× por linha, contagem "2 links prontos · 1 linha ignorada" e botões no estilo do app (primário escuro com a contagem: "Importar 2").

![diálogo](design-review/D-dialogo-urls.png)

### P2-6. Janela estreita (≈780 px)

**Observado** (`10`, `12`): as abas viram só ícones e o painel do livro vai para o topo, comprimindo o título ("O Jardim de Pape"). O botão **Aplicar correção** do editor fica cortado dentro da lista de estrutura (`10`). Ícones sem rótulo exigem tooltip para serem entendidos.

**Proposta:** abaixo de 920 px manter o rótulo curto nas abas ("PDF", "HQ") em vez de só ícones; dar ao painel de dados do livro uma única coluna para o título; garantir altura mínima ao editor ou rolar a lista para mantê-lo inteiro à vista.

### P2-7. Hierarquia do cabeçalho

**Observado:** em `09`/`11` há cinco níveis de ênfase no mesmo cabeçalho (aba ativa preta, aba inativa, botão de importação, PT/EN, "Gerar EPUB" vermelho). O "Gerar EPUB" desabilitado vira um bloco rosa pálido (`03`) sem explicar o motivo na própria tela (o motivo está só no tooltip).

**Proposta:** manter o selo vermelho só para a ação principal; quando desabilitada, usar contorno cinza em vez de rosa lavado e mostrar o motivo curto ao lado ("Importe um PDF para exportar"). Mover PT/EN para a margem direita do rodapé ou um menu, reduzindo ruído.

### P2-8. Tipografia: escala e tamanhos mínimos

**Observado** em `liber/appearance.py`: há tamanhos de 10, 11, 12, 13, 15, 17, 21, 28 px sem escala definida; o texto de apoio é 10–12 px (eyebrow de 10 px, contadores de 11 px) e a maior parte em itálico claro.

**Proposta:** escala curta (11 / 13 / 15 / 20 / 28 / 56) com 12 px como mínimo para texto informativo; itálico só em títulos e citações, não em mensagens de status.

### P3-9. Estante inicial

**Observado** (`01`, `02`): a estante de exemplo (Frankenstein, Dracula, Kaze…) pode ser confundida com a biblioteca do usuário; a legenda "Sua estante começa aqui" é pequena. Com poucos EPUBs recentes (`02`, 3 livros), os livros ficam muito espaçados e o terceiro quase some na borda da curva. Não consegui confirmar se esse quadro é o estado final da animação.

**Proposta:** rotular os exemplos como amostra (legenda "Exemplos" em vez de "Sua estante") e, com poucos livros, agrupar no centro em vez de distribuir pela largura toda.

### P3-10. Estado de primeira abertura

**Observado** (`01`): é a melhor tela do app, mas não diz o que acontece depois (revisão antes de gerar). O texto de 15 px abaixo do título é a única explicação.

**Proposta:** uma linha com os três passos, igual à do cartão vazio (P1-1), e o aviso de privacidade ("Seus arquivos não saem do computador") em destaque, que é o principal argumento do produto.

### P3-11. Miniaturas do mangá

**Observado** (`11`): os números de página abaixo das miniaturas têm baixo contraste (ver P1-2); a marca de capa (★) e a fita de capítulo ficam pequenas e não há legenda do que significam.

**Proposta:** ★ e fita um pouco maiores, números em `TEXT_2`, e uma legenda de uma linha no rodapé da lista.

## Ordem sugerida de implementação

1. P1-2 (constantes de cor): sem risco de layout.
2. P1-1, P1-3 e P1-4 (cartões de estado), com testes de GUI existentes cobrindo `activity`/`_error`.
3. P2-5 a P2-8.
4. P3.

## O que preciso do OK do Kevin

- Aprovar ou ajustar a direção dos cartões de estado (P1-1/P1-3/P1-4), que mudam a estrutura das telas vazias e substituem o diálogo de erro.
- Confirmar `TEXT_3 = #74654f` (escurece levemente rótulos e contadores).
- Dizer se quer isso ainda na 1.0 ou numa 1.1. Recomendação: P1-2 na 1.0; o restante na 1.1.
