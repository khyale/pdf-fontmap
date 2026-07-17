# pdf-fontmap — Documentação Técnica Completa

**Versão:** 2.0.1  
**Arquivo principal:** `pdf-fontmap.py`  
**Python testado:** 3.12.10  
**Compatibilidade:** Windows e Linux  

**Novidades v2.0.1 (2026-07):**
- Correção da atribuição de subset quando dicionários Type0 distintos compartilham o mesmo DescendantFont (padrão do iText em edições). O pdfminer reportava o `/BaseFont` do descendant, atribuindo todos os caracteres a um único subset; agora o nome por caractere é o `/BaseFont` do próprio dicionário Type0 do content stream (`_PmResourceManager`).
- Nova coluna `descendant_xref` em `inventario_fontes.csv` e aviso `[ATENCAO]` quando dicionários Type0 compartilham DescendantFont.
- Numeração de páginas do pdfminer pelo índice real do documento.

**Novidades v2.0.0 (2026-07):**
- Atribuição de subset **por span** via pdfminer.six. O PyMuPDF remove o prefixo de subset em `get_text()` (ex: `GCVRER+ArialMT` → `ArialMT`), colapsando subsets da mesma família e mascarando o principal indicador de edição textual.
- Contagem de fontes embutidas **por xref** (dicionário de fonte), não mais por família.
- Novas colunas em `analise_spans.csv`: `subset_origem`, `subset_conflito`, `subset_divergente`.
- Novo arquivo `inventario_fontes.csv`: uma linha por xref, com alfabeto ToUnicode.
- Alerta forense no terminal para spans com subset divergente do dominante da família.
- Caso de validação: certidão com código de controle substituído — o subset novo continha exatamente o alfabeto da string adulterada.

---

## Índice

1. [Visão Geral](#1-visão-geral)
2. [Instalação e Dependências](#2-instalação-e-dependências)
3. [Como Executar](#3-como-executar)
4. [Conceitos Fundamentais](#4-conceitos-fundamentais)
   - 4.1 Span tipográfico
   - 4.2 style_id
   - 4.3 Classes de frequência
   - 4.4 Isolamento
   - 4.5 Fontes embutidas e subsets
   - 4.6 Divergência de subset (indicador forense)
5. [Níveis de Análise](#5-níveis-de-análise)
   - 5.1 L=0 — por font_name
   - 5.2 L=1 — por style_id
6. [Parâmetros de Entrada](#6-parâmetros-de-entrada)
7. [Estrutura de Saída](#7-estrutura-de-saída)
8. [Arquivos CSV](#8-arquivos-csv)
   - 8.1 analise_spans.csv
   - 8.2 fontes_extraidas.csv (L=0)
   - 8.3 estilos_extraidos.csv (L=1)
   - 8.4 inventario_fontes.csv
9. [Imagens PNG](#9-imagens-png)
   - 9.1 overlay_spans_fontes/estilos.png
   - 9.2 overlay_spans_fontes/estilos_classe.png
   - 9.3 hist_fontes/estilos_classe.png
   - 9.4 cobertura_fontes/estilos_classe.png
10. [Relatório PDF](#10-relatório-pdf)
    - 10.1 Página 1 — Tabela
    - 10.2 Página 2 — Overlay spans
    - 10.3 Página 3 — Overlay classe
11. [Comportamento de Smart Skip](#11-comportamento-de-smart-skip)
12. [Terminal — Saída de Texto](#12-terminal--saída-de-texto)
13. [Referência Rápida para Uso como Prompt](#13-referência-rápida-para-uso-como-prompt)

---

## 1. Visão Geral

`pdf-fontmap` é uma ferramenta de linha de comando para análise tipográfica quantitativa de documentos PDF. Ela extrai todos os spans de texto do documento, classifica cada tipo de fonte/estilo pela sua frequência de uso e gera visualizações sobrepostas sobre as páginas originais, histogramas e relatórios PDF consolidados.

**Casos de uso:**
- Análise de consistência tipográfica em documentos
- Detecção de fontes anômalas (raras, únicas, outliers) em meio ao texto principal
- Auditoria de documentos compostos ou remontados
- Verificação de fontes embutidas vs externas
- Detecção de subsets divergentes na mesma família de fonte (artefato típico de edição textual posterior)
- Correlação do alfabeto ToUnicode de um subset com o texto suspeito
- Mapeamento visual da distribuição tipográfica por página

**Fluxo geral de execução:**

```
PDF de entrada
    │
    ▼
Extração de spans (ExtratorFontesPDF)
    │  → analise_spans.csv
    │  → inventario_fontes.csv
    │  (subset por span via pdfminer.six, quando disponível)
    ▼
Análise e classificação (AnalisadorFontes)
    │  → fontes_extraidas.csv  (L=0)
    │  → estilos_extraidos.csv (L=1)
    │  → saída no terminal
    ▼
Geração de imagens e relatório (MapaCalorFontes)
    │  → pasta_saida/pag-N/
    │      overlay_spans_*.png
    │      overlay_spans_*_classe.png
    │      hist_*_classe.png
    │      cobertura_*_classe.png
    │      relatorio_*.pdf
```

---

## 2. Instalação e Dependências

### Python

Versão mínima recomendada: **Python 3.10**.  
Versão usada nos testes: **Python 3.12.10**.

### Dependências

```bash
pip install pymupdf pdfminer.six pandas numpy matplotlib pillow
```

| Pacote | Uso |
|---|---|
| `pymupdf` (fitz) | Leitura de PDF, extração de spans, geração do relatório PDF |
| `pdfminer.six` | Preserva o nome completo de fonte por caractere (`LTChar.fontname`), permitindo atribuição de subset **por span**. Tecnicamente opcional, mas **necessário para uso forense**: sem ele, a atribuição cai no mapa legado (first-wins por família), com aviso no terminal e risco de falso negativo na detecção de edição |
| `pandas` | Manipulação dos dados de spans em DataFrame |
| `numpy` | Cálculos auxiliares |
| `matplotlib` | Geração dos histogramas PNG |
| `pillow` | Composição dos overlays PNG com legendas |

### Fontes do sistema (para legendas)

O programa tenta carregar fontes do sistema para renderizar as legendas dos overlays PNG. Caminhos tentados em ordem:

**Windows:**
- `C:/Windows/Fonts/arialbd.ttf` (negrito)
- `C:/Windows/Fonts/arial.ttf` (regular)

**Linux:**
- `/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`
- `/usr/share/fonts/truetype/liberation/LiberationSans-Bold.ttf`

Se nenhuma for encontrada, usa a fonte padrão embutida do Pillow (menor qualidade visual, mas funcional).

---

## 3. Como Executar

### Sintaxe

```bash
python pdf-fontmap.py arquivo.pdf [pasta_saida] [opções]
```

### Exemplos

```bash
# Análise básica, nível 0 (por fonte), todas as páginas, saída em ./output
python pdf-fontmap.py contrato.pdf

# Especificar pasta de saída
python pdf-fontmap.py contrato.pdf resultados/

# Processar apenas páginas 1, 3, 4, 5 e 9
python pdf-fontmap.py contrato.pdf resultados/ --paginas 1,3-5,9

# Nível 1 (por estilo completo)
python pdf-fontmap.py contrato.pdf resultados/ -L 1

# Overlay mostra apenas fontes com frequência <= 10% (raras/outliers)
python pdf-fontmap.py contrato.pdf resultados/ --overlay-spans 10

# DPI alto para documentos grandes
python pdf-fontmap.py contrato.pdf resultados/ --dpi 200

# Combinando opções
python pdf-fontmap.py relatorio.pdf analise/ -L 1 --paginas 1-5 --overlay-spans 5 --dpi 150
```

---

## 4. Conceitos Fundamentais

### 4.1 Span tipográfico

Um **span** é a unidade mínima de texto extraída do PDF. Dentro de cada página, o PyMuPDF organiza o conteúdo em blocos → linhas → spans. Um span é uma sequência contígua de caracteres com as mesmas propriedades tipográficas (mesma fonte, tamanho, cor, estilo).

Cada vez que o texto muda de fonte, tamanho, cor ou estilo, um novo span começa. Portanto, uma única linha visual de texto pode conter múltiplos spans se houver variações tipográficas.

Cada span registra:
- Texto (até 120 caracteres)
- Nome da fonte
- Tamanho em pontos
- Estilo (regular, bold, italic, bold-italic, monospace)
- Cor em hexadecimal
- Bounding box (x0, y0, x1, y1) — coordenadas em pontos PDF
- Se a fonte está embutida
- Prefixo de subset (se houver)
- Índice de isolamento

O **total de spans** de uma página é a soma de todos os spans extraídos nela. É a unidade de medida para os percentuais de frequência.

### 4.2 style_id

O `style_id` é o identificador único de um tipo tipográfico completo. É construído concatenando 5 atributos:

```
font_name @ subset_prefix @ estilo @ tamanho_pt @ cor_hex
```

Exemplos:
```
Helvetica@nosub@regular@12.0pt@#000000
Arial-Bold@ABCDEF@bold@10.0pt@#FF0000
TimesNewRoman@nosub@italic@11.5pt@#333333
```

- `nosub` indica que a fonte não tem prefixo de subset (não está subsetada)
- Se a fonte tiver um subset (ex: `ABCDEF+Arial`), o prefixo `ABCDEF` aparece no lugar de `nosub`
- Dois spans com o mesmo `font_name` mas tamanhos diferentes têm `style_id` distintos
- Dois spans com o mesmo `font_name` e tamanho mas cores diferentes têm `style_id` distintos

O `style_id` é o nível mais granular de análise (L=1). O `font_name` é o nível agregado (L=0).

**Desde a v2.0.0**, o componente de subset do `style_id` é resolvido por span (via pdfminer.six, ver 4.5). Consequência prática: dois trechos de `ArialMT` renderizados por subsets distintos (`ZEIBDN+ArialMT` e `GCVRER+ArialMT`) geram `style_id` diferentes e aparecem como estilos distintos em L=1 — antes da v2.0.0 eram indistinguíveis.

### 4.3 Classes de frequência

Cada `font_name` (L=0) ou `style_id` (L=1) recebe uma **classe** com base na sua frequência relativa de spans na página:

| Classe | Critério | Cor no overlay | Cor no histograma |
|---|---|---|---|
| **dominante** | freq > 40% dos spans | Azul escuro `#2176AE` | Azul escuro |
| **secundaria** | 5% ≤ freq ≤ 40% | Azul claro `#57B8FF` | Azul claro |
| **rara** | 1% ≤ freq < 5% | Âmbar `#FBB13C` | Âmbar |
| **outlier** | freq < 1% e n > 1 span | Vermelho `#D62246` | Vermelho |
| **unica** | exatamente 1 span | Roxo `#7B2D8B` | Roxo |

A frequência é calculada **por página** — um mesmo `font_name` pode ter classes diferentes em páginas diferentes.

**Regra de precedência:** a condição `n == 1` (unica) é verificada antes do percentual. Portanto, se um estilo aparece apenas uma vez na página, é sempre `unica`, independentemente do percentual calculado.

**Agregação para L=0:** quando o mesmo `font_name` tem múltiplos `style_id` (ex: Helvetica em tamanhos diferentes), os spans de todos os `style_id` são somados para determinar a classe do `font_name`. A verificação de `unica` usa o total de spans somados.

### 4.4 Isolamento

O **isolamento** mede o quanto um span está cercado por spans de tipos diferentes. É um valor entre `0.0` e `1.0`:

- `0.0` = todos os vizinhos imediatos na mesma linha têm o mesmo `style_id`
- `1.0` = todos os vizinhos imediatos têm `style_id` diferente (span isolado tipograficamente)

**Algoritmo de cálculo:**

1. Os spans de cada página são ordenados por `bbox_y0` (posição vertical) e `bbox_x0` (posição horizontal)
2. Spans com `bbox_y0` dentro de uma tolerância de **4 pontos** são agrupados na mesma linha visual
3. Dentro de cada linha visual, para cada span `i`:
   - Verifica o vizinho esquerdo (`i-1`) e o vizinho direito (`i+1`)
   - Um vizinho é considerado **válido** se o gap horizontal entre os bboxes for `≤ tamanho_da_fonte × 5.0`
   - `viz` = número de vizinhos válidos
   - `dif` = número de vizinhos válidos com `style_id` diferente
   - `isolamento = dif / viz`
4. Se todos os vizinhos da linha estão além do gap máximo: `isolamento = 1.0`
5. Se o span é o único na linha (n=1): `isolamento = 0.0`

O limiar de gap (`FATOR_GAP = 5.0`) evita que spans muito distantes (texto justificado, colunas separadas) sejam tratados como vizinhos próximos.

**Interpretação prática:**
- Spans com `isolamento = 1.0` são marcados como `[ISOLADO]` nos popups
- Alto isolamento em uma fonte rara/outlier é um indicador de inserção pontual no texto
- Isolamento = 0.0 em fonte dominante indica texto homogêneo

### 4.5 Fontes embutidas e subsets

**Fonte embutida (`is_embutida = True`):** a fonte está fisicamente dentro do arquivo PDF (não depende de instalação no sistema). Detectada por `get_fonts(full=True)` verificando o campo de extensão da fonte (não nulo e não `n/a`). Desde a v2.0.0, o flag `is_embutida` do span é resolvido pelo **xref** do dicionário de fonte (`font_xref`), não pelo nome da família.

**Contagem por xref (v2.0.0):** cada subset embutido é um dicionário de fonte distinto (xref próprio). A contagem no resumo é por xref, com famílias entre parênteses: `Fontes embutidas: 6 dicionario(s) de fonte (2 familia(s))`. A contagem por família (comportamento anterior) colapsava N subsets de `ArialMT` em 1 entrada, ocultando exatamente o artefato de interesse.

**Subset prefix:** quando um PDF embute apenas os glifos usados (não a fonte completa), o nome da fonte no PDF recebe um prefixo de 6 letras maiúsculas seguido de `+`. Exemplo: `ABCDEF+Helvetica`. O prefixo `ABCDEF` é o `subset_prefix`. Prefixos diferentes da mesma fonte indicam que os subsets foram gerados em momentos ou processos diferentes — relevante para auditoria de documentos compostos.

**Atribuição de subset por span (v2.0.0):** o PyMuPDF entrega `span["font"]` **sem** o prefixo de subset — `ZEIBDN+ArialMT` e `GCVRER+ArialMT` chegam ambos como `ArialMT` no `get_text()`. A resolução correta é feita cruzando os caracteres extraídos pelo pdfminer.six (que preserva o nome completo em `LTChar.fontname`) com a bbox de cada span:

1. Para cada página, o pdfminer produz a lista `(cx, cy_topo, fontname_raw)` por caractere, com coordenadas convertidas para a convenção do PyMuPDF (origem no canto superior esquerdo).
2. Para cada span, filtram-se os caracteres cujo centro cai dentro da bbox do span (tolerância de 1.0 pt) **e** cuja família limpa coincide com o `font_name` do span.
3. O subset do span é o do nome de fonte **mais frequente** entre esses caracteres.
4. Se o span contém caracteres de subsets distintos → `subset_conflito = True`.
5. Quando o nome completo resolvido existe em `get_fonts()`, o `font_xref` do span é corrigido para o xref exato daquele subset.

Campo `subset_origem` registra o método usado: `stream` (resolução por caractere, autoritativa) ou `mapa` (fallback legado first-wins por família, usado só quando o pdfminer está ausente ou nenhum caractere casou com a bbox).

**Nome de fonte por caractere (v2.0.1):** o pdfminer, ao montar uma fonte Type0, substitui o spec pelo do DescendantFont, e `LTChar.fontname` passa a reportar o `/BaseFont` do descendant. Quando dois dicionários Type0 compartilham o mesmo DescendantFont — padrão do iText, que reaproveita o programa de fonte embutido e cria novo dicionário Type0 + ToUnicode por edição — todos os caracteres recebiam o nome de um único subset (caso real: span "10" de `GCVRER+ArialMT` atribuído a `ENMIMA+ArialMT`). A correção (`_PmResourceManager.get_font`) sobrescreve o `fontname` com o `/BaseFont` do próprio dicionário Type0 referenciado pelo content stream, que é a identidade autoritativa por recurso. Validação: os caracteres de cada span devem pertencer ao alfabeto ToUnicode do subset atribuído.

**Limitações conhecidas da resolução por stream:**
- Páginas rotacionadas ou com CropBox deslocado do MediaBox podem desalinhar as coordenadas pdfminer↔PyMuPDF, degradando silenciosamente a atribuição para o fallback.

### 4.6 Divergência de subset (indicador forense)

**`subset_divergente`:** flag por span, `True` quando o `subset_prefix` do span difere do subset **dominante** da mesma família (`font_name`) na mesma página. O dominante é o subset com mais spans daquela família na página. Spans sem subset (`subset_prefix` vazio) nunca são marcados.

**Racional:** ferramentas de edição de PDF, ao re-digitar texto, embutem um **novo subset** contendo apenas os glifos re-digitados. O resultado é uma família com dois ou mais subsets embutidos, onde o subset minoritário cobre exatamente o trecho editado. O alfabeto ToUnicode desse subset (ver 8.4) tende a conter exatamente os caracteres da string adulterada — indicador corroborante.

**Assimetria de evidência:** resultado positivo tem peso indiciário; **ausência de divergência não autentica o documento**. Documentos legítimos compostos por múltiplas ferramentas também podem exibir subsets divergentes — a interpretação é do analista.

**Saídas associadas:**
- Coluna `subset_divergente` em `analise_spans.csv`
- Bloco `ALERTA FORENSE` no terminal listando página, fonte, subset, conflito e texto de cada span divergente
- Aviso `[ATENCAO] Familia(s) com multiplos subsets embutidos` no inventário de fontes

---

## 5. Níveis de Análise

### 5.1 L=0 — por font_name (padrão)

Agrupa todos os spans pelo **nome da fonte** (`font_name`), ignorando variações de tamanho, cor e subset. Responde à pergunta: *"quais famílias de fontes são usadas e com que frequência?"*

- Spans de `Helvetica` em 10pt e `Helvetica` em 12pt → mesmo grupo
- Spans de `Helvetica` em preto e `Helvetica` em vermelho → mesmo grupo
- `Helvetica` e `Helvetica-Bold` → grupos **diferentes** (nomes distintos)

**Saídas específicas L=0:**
- `fontes_extraidas.csv`
- `hist_fontes_classe.png`
- `cobertura_fontes_classe.png`
- `overlay_spans_fontes.png`
- `overlay_spans_fontes_classe.png`
- `relatorio_fontes.pdf`

**Tabela terminal L=0:**
```
PAGINA 1  (7 fonte(s) distinta(s))
  FONTE                          FREQ  CLASSE         SPAN%   AREA%  EMB
  ------------------------------------------------------------------------
  Helvetica                       350  dominante      60.2%   64.2%  Nao
  Helvetica-Bold                  131  secundaria     22.6%   21.9%  Nao
  Courier                          60  secundaria     10.3%    8.5%  Nao
  Helvetica-Oblique                24  rara            4.1%    3.1%  Nao
  Helvetica-BoldOblique            12  rara            2.1%    1.8%  Nao
  Courier-Bold                      3  outlier         0.5%    0.4%  Nao
  Courier-Oblique                   1  unica           0.2%    0.1%  Nao
```

### 5.2 L=1 — por style_id

Analisa cada variante tipográfica completa separadamente. Responde: *"quais combinações exatas de fonte+tamanho+cor+subset são usadas?"*

- `Helvetica` em 10pt preto ≠ `Helvetica` em 12pt preto (diferentes `style_id`)
- `Helvetica` em preto ≠ `Helvetica` em vermelho (diferentes `style_id`)

Permite detectar anomalias sutis como: mesma fonte em tamanho ligeiramente diferente, ou texto com cor quase-idêntica ao fundo inserido no documento.

**Saídas específicas L=1:**
- `estilos_extraidos.csv`
- `hist_estilos_classe.png`
- `cobertura_estilos_classe.png`
- `overlay_spans_estilos.png`
- `overlay_spans_estilos_classe.png`
- `relatorio_estilos.pdf`

**Tabela terminal L=1:**
```
PAGINA 1  (8 estilo(s) distinto(s))
  ESTILO                                       FREQ  CLASSE         SPAN%   AREA%
  ------------------------------------------------------------------------------
  Helvetica@nosub@regular@10.0pt@#000000        350  dominante      60.2%   64.2%
  Helvetica-Bold@nosub@bold@10.0pt@#000000      130  secundaria     22.4%   21.2%
  ...
```

---

## 6. Parâmetros de Entrada

| Parâmetro | Tipo | Padrão | Descrição |
|---|---|---|---|
| `arquivo` | posicional, obrigatório | — | Caminho para o arquivo PDF a analisar |
| `pasta_saida` | posicional, opcional | `output` | Pasta onde todos os arquivos serão salvos |
| `--paginas` | string | todas | Seleção de páginas. Ex: `1`, `1,3`, `2-5`, `1,3-5,9` |
| `--overlay-spans` | float | `100.0` | Limiar de frequência (span%) para o overlay_spans. Só pinta tipos com `span% ≤ limiar`. O valor `100` pinta todos. |
| `--dpi` | inteiro | `150` | Resolução de renderização das páginas do PDF para os overlays PNG. Valores maiores = imagens maiores e mais nítidas, mas mais lentas |
| `-L` | inteiro | `0` | Nível de análise: `0` = por `font_name`, `1` = por `style_id` |

**Sobre `--overlay-spans`:**  
Útil para focar a visualização nas fontes menos frequentes. Com `--overlay-spans 5`, o overlay pinta apenas os spans cujo tipo tem frequência `≤ 5%` na página, tornando visíveis as fontes raras/outliers/únicas sobre fundo limpo. O filtro afeta apenas o `overlay_spans_*.png` e a página 2 do relatório PDF; os histogramas, a tabela e o `overlay_*_classe.png` sempre mostram todos os tipos.

---

## 7. Estrutura de Saída

```
pasta_saida/
├── analise_spans.csv            ← spans brutos (sempre gerado)
├── inventario_fontes.csv        ← fontes por xref + alfabeto ToUnicode (v2.0.0)
├── fontes_extraidas.csv         ← agregado por font_name (L=0)
│   ou estilos_extraidos.csv     ← agregado por style_id  (L=1)
│
├── pag-1/
│   ├── overlay_spans_fontes.png         (L=0) ou overlay_spans_estilos.png (L=1)
│   ├── overlay_spans_fontes_classe.png  (L=0) ou overlay_spans_estilos_classe.png (L=1)
│   ├── hist_fontes_classe.png           (L=0) ou hist_estilos_classe.png (L=1)
│   ├── cobertura_fontes_classe.png      (L=0) ou cobertura_estilos_classe.png (L=1)
│   └── relatorio_fontes.pdf             (L=0) ou relatorio_estilos.pdf (L=1)
│
├── pag-2/
│   └── ...
│
└── pag-N/
    └── ...
```

**Smart skip:** se `analise_spans.csv` já existir e contiver todas as páginas solicitadas, o PDF não é reprocessado — os spans são carregados diretamente do CSV. Para cada arquivo por página, se já existir, é ignorado e uma mensagem `[EXISTENTE]` é exibida. Isso permite retomar uma análise interrompida sem reprocessar o que já foi gerado.

---

## 8. Arquivos CSV

### 8.1 analise_spans.csv

Um registro por span extraído do PDF. É o dado bruto da análise. Gerado independentemente do nível.

| Campo | Tipo | Descrição |
|---|---|---|
| `pagina` | int | Número da página (base 1) |
| `bloco_idx` | int | Índice do bloco de texto na página |
| `linha_idx` | int | Índice da linha dentro do bloco |
| `span_idx` | int | Índice do span dentro da linha |
| `texto` | string | Conteúdo textual do span (até 120 chars) |
| `font_name` | string | Nome da fonte normalizado (sem prefixo de subset, sem decorações) |
| `fonte_tamanho` | float | Tamanho da fonte em pontos PDF |
| `estilo` | string | Estilo: `regular`, `bold`, `italic`, `bold-italic`, `monospace` |
| `fonte_flags` | int | Flags originais do span (bitmask PyMuPDF) |
| `fonte_cor` | string | Cor do texto em hexadecimal `#RRGGBB` |
| `bbox_x0` | float | Coordenada x esquerda do bounding box (pontos PDF) |
| `bbox_y0` | float | Coordenada y superior do bounding box (pontos PDF) |
| `bbox_x1` | float | Coordenada x direita do bounding box (pontos PDF) |
| `bbox_y1` | float | Coordenada y inferior do bounding box (pontos PDF) |
| `largura_bbox` | float | Largura do bounding box em pontos |
| `altura_bbox` | float | Altura do bounding box em pontos |
| `area_bbox` | float | Área do bounding box em pontos² (`largura × altura`) |
| `is_bold` | bool | True se flag de negrito está ativo |
| `is_italic` | bool | True se flag de itálico está ativo |
| `is_monospace` | bool | True se flag de fonte monoespaçada está ativo |
| `is_serif` | bool | True se flag de fonte serifada está ativo |
| `origem_x` | float | Coordenada x da origem do texto (baseline) |
| `origem_y` | float | Coordenada y da origem do texto (baseline) |
| `subset_prefix` | string | Prefixo de subset (`ABCDEF`) ou vazio. Desde a v2.0.0, resolvido **por span** via cruzamento geométrico com pdfminer (ver 4.5) |
| `font_xref` | int | Referência interna do objeto de fonte no PDF. Quando `subset_origem = stream`, corresponde ao xref exato do subset resolvido; no fallback `mapa`, é aproximado pelo nome limpo (ambíguo com múltiplos subsets da mesma família) |
| `subset_origem` | string | *(v2.0.0)* `stream` = subset resolvido por caractere via pdfminer (autoritativo); `mapa` = fallback legado first-wins por família |
| `subset_conflito` | bool | *(v2.0.0)* True se o span contém caracteres de subsets distintos |
| `style_id` | string | Identificador único: `font_name@subset@estilo@tampt@cor` |
| `is_embutida` | bool | True se a fonte do span está fisicamente embutida no PDF (resolvido por `font_xref`) |
| `subset_divergente` | bool | *(v2.0.0)* True se o subset do span difere do subset dominante da mesma família na mesma página (ver 4.6) |
| `isolamento` | float | Índice de isolamento tipográfico (0.0 a 1.0) |

**Notas sobre coordenadas:** o sistema de coordenadas do PDF tem origem no canto superior esquerdo. `y0 < y1` (y cresce para baixo). Valores em pontos PDF (1 ponto = 1/72 polegada).

**Ordem real das colunas no arquivo:** as colunas derivadas (`style_id`, `is_embutida`, `subset_divergente`, `isolamento`) são acrescentadas após os campos do dataclass; `subset_origem` e `subset_conflito` fazem parte do dataclass e vêm após `font_xref`.

### 8.2 fontes_extraidas.csv (L=0)

Um registro por `font_name` por página. Agregação dos spans brutos no nível de nome de fonte.

| Campo | Tipo | Descrição |
|---|---|---|
| `pagina` | int | Número da página |
| `font_name` | string | Nome da fonte |
| `total_spans` | int | Número absoluto de spans com essa fonte nessa página |
| `span_pct` | float | Percentual de spans: `total_spans / total_spans_pagina × 100` |
| `classe` | string | Classe de frequência: dominante / secundaria / rara / outlier / unica |
| `area_cobertura_pct` | float | Percentual da área total de bboxes coberta por essa fonte |
| `embutida` | string | `Sim` ou `Nao` |

### 8.3 estilos_extraidos.csv (L=1)

Um registro por `style_id` por página. Análise no nível de estilo completo.

| Campo | Tipo | Descrição |
|---|---|---|
| `pagina` | int | Número da página |
| `style_id` | string | Identificador completo do estilo |
| `font_name` | string | Nome da fonte (componente do style_id) |
| `subset_prefix` | string | Prefixo de subset ou `-` |
| `estilo` | string | Estilo tipográfico |
| `tamanho_pt` | float | Tamanho em pontos |
| `cor_hex` | string | Cor do texto |
| `total_spans` | int | Número absoluto de spans desse estilo nessa página |
| `span_pct` | float | Percentual de spans na página |
| `classe` | string | Classe de frequência |
| `area_cobertura_pct` | float | Percentual de área coberta |

### 8.4 inventario_fontes.csv *(v2.0.0)*

Um registro por **dicionário de fonte** (xref) do documento inteiro. Gerado na extração, junto com `analise_spans.csv`. É a fonte de verdade para contagem de subsets embutidos e para correlação alfabeto↔texto suspeito.

| Campo | Tipo | Descrição |
|---|---|---|
| `xref` | int | Referência do objeto de fonte no PDF (chave única) |
| `basefont` | string | Nome completo do BaseFont, com prefixo de subset (ex: `GCVRER+ArialMT`) |
| `subset` | string | Prefixo de subset extraído ou `-` |
| `familia` | string | Nome limpo da família (sem subset, sem decorações) |
| `recurso` | string | Nome do recurso da fonte na página (ex: `F1`) |
| `tipo` | string | Tipo da fonte no PDF (Type0, TrueType, Type1...) |
| `embutida` | bool | True se o programa de fonte está embutido (campo `ext` de `get_fonts` ≠ `n/a`) |
| `descendant_xref` | int | *(v2.0.1)* xref do DescendantFont (fontes Type0) ou `-1`. Valores repetidos entre dicionários = compartilhamento do programa de fonte (padrão de edição iText) |
| `glifos_mapeados` | int | Quantidade de caracteres Unicode mapeados no CMap ToUnicode; `-1` se não há CMap acessível |
| `alfabeto` | string | Caracteres Unicode cobertos pelo CMap ToUnicode, ordenados |

**Extração do alfabeto:** o CMap ToUnicode da fonte é localizado via regex `/ToUnicode N 0 R` no objeto do xref e parseado nos blocos `bfchar` (par `<src> <dst>`, com suporte a múltiplos code units UTF-16BE no destino) e `bfrange` (forma `<lo> <hi> <dst>`; a forma com array `[...]` é ignorada).

**Uso forense:** o alfabeto de um subset inserido por ferramenta de edição tende a conter **exatamente os caracteres digitados na edição**. Comparar o alfabeto do subset minoritário com a string suspeita é o indicador corroborante do caso de validação (código de controle substituído em certidão, jul/2026).

---

## 9. Imagens PNG

Todas as imagens são geradas na resolução definida por `--dpi` (padrão 150). A página do PDF é renderizada como imagem base e os overlays são compostos por cima usando transparência RGBA.

### 9.1 overlay_spans_fontes.png / overlay_spans_estilos.png

**O que é:** a página do PDF renderizada com retângulos coloridos sobrepostos sobre cada span. Cada cor corresponde a um `font_name` (L=0) ou `style_id` (L=1), usando uma paleta HSL com até 15 cores distintas.

**Filtro:** apenas os tipos cujo `span%` é `≤ --overlay-spans` são pintados. Com o valor padrão de 100%, todos são pintados.

**Paleta HSL:** as cores são geradas distribuindo o matiz uniformemente no espaço HSL (luminosidade 0.55, saturação 0.78). Para mais de 15 tipos, a sequência se repete com opacidade reduzida.

**Legenda lateral:** exibida à direita da imagem. Mostra um quadrado colorido seguido do nome do tipo (`font_name` truncado a 28 chars para L=0; `s1@FontName`, `s2@FontName`... para L=1). **Ordenada por `span_pct` decrescente**, mesma ordem da tabela no relatório PDF. Tipos não visíveis (filtrados por `--overlay-spans`) não aparecem na legenda.

### 9.2 overlay_spans_fontes_classe.png / overlay_spans_estilos_classe.png

**O que é:** o mesmo tipo de sobreposição, mas usando cores fixas por **classe de frequência** em vez de cores individuais por tipo. Todos os spans são pintados independentemente do `--overlay-spans`.

| Classe | Cor | Alpha |
|---|---|---|
| dominante | Azul escuro `(33, 118, 174)` | 55 |
| secundaria | Azul claro `(87, 184, 255)` | 65 |
| rara | Âmbar `(251, 177, 60)` | 120 |
| outlier | Vermelho `(214, 34, 70)` | 160 + borda |
| unica | Roxo `(123, 45, 139)` | 175 + borda |

Spans de classe `outlier` e `unica` recebem uma **borda colorida** além do preenchimento, tornando-os visualmente salientes mesmo quando pequenos.

**Legenda lateral:** mostra apenas as classes presentes na página, na ordem: dominante → secundaria → rara → outlier → unica.

**Chave de lookup:**
- L=0: a classe de cada span é determinada pelo `font_name` agregado
- L=1: a classe é determinada pelo `style_id` individual

### 9.3 hist_fontes_classe.png / hist_estilos_classe.png

**O que é:** histograma horizontal de barras mostrando a frequência percentual (`span_pct`) de cada tipo.

- **Eixo Y:** nomes dos tipos (`font_name` para L=0; label abreviado `FontName@tam@estilo` para L=1)
- **Eixo X:** percentual de spans (%)
- **Cor de cada barra:** cor da classe de frequência do tipo
- **Número ao lado de cada barra:** número absoluto de spans (`total_spans`)
- **Linhas tracejadas cinzas:** em 1% e a cada 5% (5%, 10%, 15%...)
- **Linhas coloridas (limiares de classe):**
  - 1% — âmbar (limiar rara)
  - 5% — azul claro (limiar secundaria)
  - 40% — azul escuro (limiar dominante)
- **Legenda de classes:** canto inferior direito, mostrando apenas as classes presentes na página
- **Ordenação:** decrescente por `span_pct` (maior no topo)

### 9.4 cobertura_fontes_classe.png / cobertura_estilos_classe.png

**O que é:** histograma horizontal mostrando a cobertura de área (`area_cobertura_pct`) de cada tipo — quanto da área total de bboxes de texto da página cada tipo ocupa.

**L=0 (por font_name):**
- Eixo Y: nomes das fontes
- Barras: percentual de área
- Rótulo ao lado de cada barra: `span_pct%` (frequência de spans, 1 casa decimal)
- Linhas tracejadas: em 1% e a cada 5%

**L=1 (por style_id):**
- Eixo Y: números `1`, `2`, ..., `N` (em vez do style_id completo, que seria muito longo)
- Barras: percentual de área
- Rótulo ao lado de cada barra: `span_pct%`
- Linhas tracejadas: em 1% e a cada 5%
- **Legenda abaixo da figura:** `1— FontName@tamanho@estilo`, `2— ...` na mesma ordem do eixo Y (decrescente por `span_pct`)

A cobertura de área pode diferir significativamente da frequência de spans. Uma fonte com muitos spans curtos (ex: letras isoladas de índice) pode ter alta frequência mas baixa cobertura. Uma fonte com poucos spans de parágrafos longos pode ter baixa frequência mas alta cobertura.

---

## 10. Relatório PDF

Um PDF por página analisada, com 3 páginas internas.

### 10.1 Página 1 — Tabela

Formato A4 retrato (595 × 842 pt). Fundo escuro com cabeçalho colorido.

**Cabeçalho:**
- Título: `RELATORIO DE ANALISE TIPOGRAFICA`
- Subtítulo: `Arquivo: nome.pdf   |   Pagina: N`

**Tabela L=0** — colunas:

| Coluna | Conteúdo |
|---|---|
| *(swatch)* | Quadrado colorido com a cor HSL do `font_name` na paleta |
| Fonte | Nome da fonte (até 22 chars) |
| Freq | Número absoluto de spans |
| Classe | Classe de frequência (colorida) |
| Span% | Percentual de spans |
| Area% | Percentual de cobertura de área |
| Emb | `Sim` (verde) ou `Nao` (vermelho) |

**Tabela L=1** — colunas:

| Coluna | Conteúdo |
|---|---|
| *(swatch)* | Quadrado colorido com a cor HSL do `style_id` na paleta |
| Estilo | Label abreviado `FontName@tam@estilo` |
| Freq | Número absoluto de spans |
| Classe | Classe de frequência (colorida) |
| Span% | Percentual de spans |
| Area% | Percentual de cobertura de área |

Linhas alternadas em dois tons de azul escuro. Ordenadas por `span_pct` decrescente.

Nota de rodapé: `Nota: evidencias factuais. Interpretacao e conclusao sao de responsabilidade do analista.`

### 10.2 Página 2 — Overlay spans

Contém o `overlay_spans_*.png` escalado para caber em uma página de dimensões adaptadas ao aspect ratio da imagem (máximo 1100px em qualquer dimensão).

**Cabeçalho da página:**  
`Pag. N  ---  Overlay por Fonte (HSL)` ou `Overlay por Estilo (HSL)`  
Se `--overlay-spans` for menor que 100: `Overlay por Fonte (HSL)  [limiar: X%]`

**Anotações popup:** cada span visível tem uma anotação de destaque (`highlight annotation`) clicável no PDF. Ao clicar em um span no leitor PDF (ex: Adobe Acrobat, Foxit), abre um popup com:

```
Texto     : "conteúdo do span"
Isolamento: 0.000  [ISOLADO se >= 1.0]

Nome      : FontName
Subset    : ABCDEF ou -
Estilo    : bold
Tamanho   : 12.0pt
Cor       : #000000
Embutida  : Sim ou NAO
```

O título do popup é: `FontName 12.0pt — "início do texto..."`

### 10.3 Página 3 — Overlay classe

Contém o `overlay_spans_*_classe.png`. Mesma estrutura de página que a página 2.

**Cabeçalho:** `Overlay por Classe de Frequencia`

**Anotações popup:** presentes para todos os spans (sem filtro de limiar), com o mesmo formato da página 2.

---

## 11. Comportamento de Smart Skip

O programa evita reprocessamento desnecessário em dois níveis:

**CSV de spans (`analise_spans.csv`):**
- Se o arquivo existe e contém todas as páginas solicitadas → carregado diretamente, PDF não é aberto
- Se o arquivo existe mas faltam páginas → reprocessamento do PDF com aviso
- Se não existe → extração completa e salvamento

**Compatibilidade com CSV de versão anterior à 2.0:** se o CSV carregado não contém a coluna `subset_origem`, o programa avisa que os dados foram gerados sem atribuição de subset por caractere nem flag `subset_divergente`, preenche `subset_origem = mapa`, `subset_conflito = False` e `subset_divergente = False`, e prossegue. **Para análise forense de subset, apague o CSV antigo e reprocesse** — o smart skip carregaria dados sem a correção.

**Inventário (`inventario_fontes.csv`):** gerado apenas quando o PDF é processado (não é reconstruível a partir do CSV de spans). Se já existe, mensagem `[EXISTENTE]` e mantido.

**Arquivos por página (`pag-N/`):**
- Para cada um dos 5 arquivos de saída por página, verifica existência individualmente
- Arquivos existentes: mensagem `[EXISTENTE] pag-N/arquivo — ignorado`
- Apenas os arquivos ausentes são gerados
- Se todos existem: a página é pulada sem abrir o PDF

**CSV agregado (`fontes_extraidas.csv` / `estilos_extraidos.csv`):**
- Se já existe: mensagem `[EXISTENTE]` e arquivo mantido sem sobrescrever

Isso permite retomar análises parciais sem retrabalho, útil para PDFs grandes ou quando o processo é interrompido.

---

## 12. Terminal — Saída de Texto

Ao executar, o programa exibe:

```
============================================================
  PDF-FONTMAP — ANALISE TIPOGRAFICA  (nivel L=0)
============================================================

=================================================================
  EXTRACAO DE METADADOS E FONTES
=================================================================
  Arquivo          : documento.pdf
  Paginas totais   : 12
  Titulo           : (ausente)
  Criador          : Microsoft Word
  Produtor         : Adobe PDF Library
  Criado em        : D:20230415...
  Modificado em    : D:20230415...
  Revisoes increm. : Nao detectadas
  Spans extraidos  : 3847
  Estilos distintos: 23
  Fontes embutidas : 6 dicionario(s) de fonte (4 familia(s))
  Fontes externas  : 2
  Subset por span  : stream (pdfminer)

  INVENTARIO DE FONTES (por dicionario/xref)
   XREF  BASEFONT                   REC   EMB  GLIFOS  ALFABETO ToUnicode
  ------------------------------------------------------------------------------------
     12  ZEIBDN+ArialMT             F1    sim      64  ␣!,-.0123456789ABCDEFGHIJKL...
     15  GCVRER+ArialMT             F4    sim       9  0345789BX
  ...

  [ATENCAO] Familia(s) com multiplos subsets embutidos: ArialMT
  Multiplos subsets da mesma familia sao compativeis com edicao textual posterior
  (a ferramenta de edicao embute novo subset apenas com os glifos re-digitados).

  [ATENCAO] Dicionarios Type0 compartilhando o mesmo DescendantFont (xref 25):
  ENMIMA+ArialMT, GCVRER+ArialMT
  Padrao tipico de edicao (ex.: iText): novo dicionario Type0 + ToUnicode
  reaproveitando o programa de fonte ja embutido. O alfabeto ToUnicode de cada
  dicionario delimita os caracteres cobertos por aquele 'subset' logico.

  !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  ALERTA FORENSE: SPANS COM SUBSET DIVERGENTE DO DOMINANTE
  !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
   PAG  FONTE          SUBSET   CONF  TEXTO
  --------------------------------------------------------------------------
     1  ArialMT        GCVRER   nao   '0345.789.XB'

  Interpretacao: caracteres re-digitados por ferramenta de edicao sao
  renderizados por subset embutido distinto do dominante da familia.
  Resultado positivo tem peso indiciario; ausencia de divergencia NAO
  autentica o documento (assimetria de evidencia).

  CSV salvo em: output/analise_spans.csv
  CSV salvo em: output/inventario_fontes.csv

  Analisando fontes...

  PAGINA 1  (5 fonte(s) distinta(s))
  FONTE                          FREQ  CLASSE         SPAN%   AREA%  EMB
  ...

  CSV salvo em: output/fontes_extraidas.csv

  Gerando overlays e relatorios...

  Pagina 1:
    overlay_spans_fontes.png
    overlay_spans_fontes_classe.png
    hist_fontes_classe.png
    cobertura_fontes_classe.png
    relatorio_fontes.pdf

  Concluido. Resultados em: output/
  pag-1/  relatorio_fontes.pdf  overlay_spans_fontes.png  ...
```

**Revisões incrementais:** detectadas quando o arquivo PDF contém mais de uma ocorrência de `%%EOF` — indicando que o arquivo foi modificado e salvo incrementalmente após a criação original (possível edição posterior).

**Linha `Subset por span`** *(v2.0.0)*: informa o método de atribuição efetivamente usado. `stream (pdfminer)` = resolução por caractere; `mapa legado (pdfminer ausente — precisao reduzida)` = fallback. Se o pdfminer.six não está instalado, um aviso adicional é emitido na extração: subsets da mesma família **não** serão distinguidos por span (risco de falso negativo).

**Bloco `ALERTA FORENSE`** *(v2.0.0)*: lista todos os spans com `subset_divergente = True` ou `subset_conflito = True`. A coluna `CONF` indica conflito (caracteres de subsets distintos no mesmo span). Ausência do bloco significa apenas que nenhuma divergência foi detectada — não autentica o documento.

Quando carregando do CSV (smart skip):
```
  Carregando spans de: output/analise_spans.csv
  3847 spans, 12 pagina(s) carregadas.
```

---

## 13. Referência Rápida para Uso como Prompt

> Esta seção resume o projeto de forma estruturada para ser usada como contexto em sessões futuras.

**Nome do programa:** `pdf-fontmap` (arquivo: `pdf-fontmap.py`)  
**Versão:** 2.0.1  
**Linguagem:** Python 3.12.10  
**Plataformas:** Windows e Linux  

**Dependências:** `pymupdf`, `pdfminer.six`, `pandas`, `numpy`, `matplotlib`, `pillow`  
(`pdfminer.six` é necessário para atribuição de subset por span; sem ele há fallback avisado com precisão reduzida)

**Função:** extrai e classifica tipograficamente todos os spans de um PDF, gerando overlays visuais, histogramas e relatórios por página.

**Unidade de análise:** span = sequência contígua de texto com mesmas propriedades tipográficas (font_name + tamanho + estilo + cor).

**Identificador único:** `style_id = font_name@subset@estilo@tamanhopt@cor_hex`

**Níveis:**
- `L=0`: agrega por `font_name` (visão de família de fonte)
- `L=1`: agrega por `style_id` (visão de variante completa)

**Classes (por página, em % de spans):**
- `dominante` > 40% → azul escuro
- `secundaria` 5–40% → azul claro
- `rara` 1–5% → âmbar
- `outlier` < 1% (n > 1) → vermelho
- `unica` = exatamente 1 span → roxo

**Isolamento:** valor 0.0–1.0 medindo proporção de vizinhos na mesma linha com `style_id` diferente. Gap máximo = 5× tamanho da fonte.

**Subset por span (v2.0.0):** PyMuPDF remove o prefixo de subset em `get_text()` (`GCVRER+ArialMT` → `ArialMT`). O subset de cada span é resolvido cruzando os caracteres do pdfminer (`LTChar.fontname`, nome completo) com a bbox do span (centro do char dentro da bbox, TOL=1.0pt, mesma família); subset = o mais frequente entre os chars casados. Campos resultantes: `subset_origem` (stream/mapa), `subset_conflito` (chars de subsets distintos no span), `subset_divergente` (subset ≠ dominante da família na página). Fontes embutidas contadas por xref. Divergência de subset intra-família = artefato típico de edição textual (o editor embute novo subset só com os glifos re-digitados; alfabeto ToUnicode do subset novo ≈ string editada). Assimetria: positivo é indiciário; ausência não autentica.

**Limitações da resolução de subset:** páginas rotacionadas/CropBox deslocado desalinham as coordenadas pdfminer↔PyMuPDF (cai no fallback silenciosamente). Desde a v2.0.1, dicionários Type0 compartilhando o mesmo DescendantFont são distinguidos corretamente (nome tomado do dicionário Type0, não do descendant).

**Parâmetros CLI:**
```
arquivo            PDF a analisar
pasta_saida        pasta de saída (padrão: output)
--paginas          ex: 1,3-5,9
--overlay-spans X  pinta no overlay apenas tipos com span% <= X (padrão: 100)
--dpi N            resolução (padrão: 150)
-L 0|1             nível de análise
```

**Saídas por página (`pag-N/`):**
- `overlay_spans_[fontes|estilos].png` — overlay HSL por tipo
- `overlay_spans_[fontes|estilos]_classe.png` — overlay por classe de frequência
- `hist_[fontes|estilos]_classe.png` — histograma de frequência
- `cobertura_[fontes|estilos]_classe.png` — histograma de área
- `relatorio_[fontes|estilos].pdf` — 3 páginas: tabela + overlay_spans + overlay_classe

**Saídas globais:**
- `analise_spans.csv` — spans brutos (sempre); inclui `subset_origem`, `subset_conflito`, `subset_divergente`
- `inventario_fontes.csv` — uma linha por xref: basefont completo, subset, embutida, alfabeto ToUnicode
- `fontes_extraidas.csv` (L=0) ou `estilos_extraidos.csv` (L=1) — agregado

**Smart skip:** se `analise_spans.csv` existir com as páginas solicitadas, PDF não é reaberto. Arquivos de saída por página existentes são ignorados individualmente. CSV anterior à v2.0 (sem `subset_origem`) é carregado com aviso e flags neutras — para análise de subset, apagar e reprocessar.

**Classes no código:**
- `ExtratorFontesPDF` — extrai spans e metadados do PDF
- `AnalisadorFontes` — classifica por frequência, calcula isolamento, exporta CSV e saída terminal
- `MapaCalorFontes` — gera overlays PNG com legendas e relatório PDF por página
