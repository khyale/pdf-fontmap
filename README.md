# pdf-fontmap

**Análise tipográfica quantitativa de documentos PDF.**

`pdf-fontmap` lê um PDF, extrai cada fragmento de texto com suas propriedades tipográficas e gera mapas visuais, histogramas e relatórios que mostram como as fontes estão distribuídas pelo documento — identificando inconsistências, anomalias e inserções atípicas de texto.

```
python pdf-fontmap.py contrato.pdf resultados/ --overlay-spans 10 -L 1
```

---

## Por que isso importa?

Quando um texto é adulterado num documento PDF — uma palavra substituída, um número alterado, um parágrafo inserido — a fonte usada na adulteração raramente é idêntica à fonte original. Pode ser a mesma família tipográfica, mas com tamanho ligeiramente diferente, cor levemente distinta, ou embutida com um prefixo de subconjunto diferente. Essas diferenças são invisíveis a olho nu, mas quantificáveis.

`pdf-fontmap` torna essas diferenças visíveis.

---

## Como o texto funciona num PDF

Para entender o que o programa faz, é útil entender como um PDF armazena texto.

Ao contrário de um arquivo `.docx` ou `.txt`, um PDF **não guarda o texto como uma sequência contínua de caracteres**. Ele guarda instruções de renderização: "coloque este caractere, nesta posição, com esta fonte, neste tamanho, nesta cor." O resultado visual é o mesmo, mas a estrutura interna é radicalmente diferente.

Internamente, o PDF organiza o conteúdo de cada página em **blocos** → **linhas** → **spans**.

### O que é um span?

Um **span** é a menor unidade de texto que compartilha as mesmas propriedades tipográficas:

- Nome da fonte (ex: `Helvetica-Bold`)
- Tamanho em pontos (ex: `12.0pt`)
- Cor (ex: `#000000`)
- Estilo (regular, bold, italic...)

Sempre que **qualquer** uma dessas propriedades muda, começa um novo span. Assim, uma linha de texto aparentemente uniforme pode conter vários spans internamente:

```
"O valor é R$ 1.500,00 conforme acordado."
 ─────────── ──────────── ────────────────
  span 1        span 2         span 1
 (regular)     (bold)        (regular)
```

Neste exemplo, "R$ 1.500,00" está em negrito — cria um span próprio. Se alguém substituísse "1.500,00" por "15.000,00" usando uma fonte ligeiramente diferente, o span resultante teria propriedades distintas e seria detectável.

### Por que scans não funcionam

PDFs gerados por scanner **não têm texto interno** — são imagens. O programa não consegue extrair spans de imagens. Para analisar PDFs escaneados, é necessário primeiro aplicar OCR (reconhecimento óptico de caracteres) com ferramentas como Tesseract ou Adobe Acrobat, gerando um PDF com texto real.

---

## O que o programa analisa

Para cada página do PDF, `pdf-fontmap` extrai todos os spans e os classifica por **frequência de uso**. A lógica é simples: num documento consistente, a grande maioria dos spans usa as mesmas poucas fontes. Uma fonte que aparece em 0,2% dos spans merece atenção.

### Classes de frequência

| Classe | Critério | Cor |
|---|---|---|
| **dominante** | > 40% dos spans da página | 🔵 Azul escuro |
| **secundaria** | 5% a 40% | 🔵 Azul claro |
| **rara** | 1% a 5% | 🟡 Âmbar |
| **outlier** | < 1% e mais de 1 span | 🔴 Vermelho |
| **unica** | exatamente 1 span na página | 🟣 Roxo |

A frequência é calculada **por página**. Uma fonte pode ser dominante na página 1 e rara na página 7.

### Índice de isolamento

Além da frequência, o programa calcula o **isolamento** de cada span: o quanto ele está cercado por spans de tipos diferentes.

O isolamento é um número entre 0 e 1:

- `0.0` → todos os vizinhos próximos têm a mesma fonte
- `1.0` → todos os vizinhos próximos têm fontes diferentes

**Como é calculado:** os spans de cada linha visual são ordenados da esquerda para a direita. Para cada span, o programa verifica os vizinhos imediatos (esquerda e direita). Um vizinho é considerado "próximo" se a distância horizontal entre os bounding boxes for menor que 5× o tamanho da fonte — isso evita que colunas separadas ou texto justificado sejam tratados como vizinhos. O isolamento é a proporção de vizinhos próximos com tipo diferente.

Um span com `outlier` + `isolamento = 1.0` é o caso mais suspeito: fonte raríssima, completamente cercada por fontes diferentes — padrão típico de uma palavra inserida individualmente no texto.

---

## Níveis de análise

O programa oferece dois níveis de detalhe, controlados pelo parâmetro `-L`:

### Nível 0 — por nome de fonte (padrão)

```
-L 0
```

Agrupa todos os spans pelo nome da fonte, ignorando variações de tamanho, cor e subconjunto. Responde à pergunta: *quais famílias tipográficas são usadas?*

Exemplo de saída no terminal:

```
PAGINA 3  (6 fonte(s) distinta(s))
  FONTE                          FREQ  CLASSE         SPAN%   AREA%  EMB
  ------------------------------------------------------------------------
  Helvetica                       412  dominante      67.9%   71.2%  Nao
  Helvetica-Bold                  148  secundaria     24.4%   22.1%  Nao
  Courier                          30  rara            4.9%    4.8%  Nao
  Helvetica-Oblique                12  rara            2.0%    1.4%  Nao
  Courier-Bold                      3  outlier         0.5%    0.4%  Nao
  Helvetica-Oblique                 1  unica           0.2%    0.1%  Nao
```

### Nível 1 — por estilo completo

```
-L 1
```

Analisa cada combinação exata de fonte + tamanho + cor + subconjunto separadamente. Responde: *existem variantes quase idênticas que distinguem o texto original do inserido?*

Exemplo: `Helvetica@nosub@regular@12.0pt@#000000` é diferente de `Helvetica@nosub@regular@11.9pt@#000000`. No nível 0, ambas aparecem como "Helvetica". No nível 1, são dois tipos distintos.

---

## Instalação

**Requisitos:** Python 3.10 ou superior. Testado em Python 3.12.10 no Windows e Linux.

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/pdf-fontmap.git
cd pdf-fontmap

# 2. Instale as dependências
pip install -r requirements.txt
```

---

## Uso

### Sintaxe

```
python pdf-fontmap.py ARQUIVO [PASTA_SAIDA] [opções]
```

### Parâmetros

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `ARQUIVO` | *(obrigatório)* | Caminho para o PDF |
| `PASTA_SAIDA` | `output` | Pasta onde os resultados serão salvos |
| `--paginas` | todas | Páginas a processar. Ex: `1`, `3-7`, `1,3,5-9` |
| `--overlay-spans X` | `100` | Pinta no overlay apenas fontes com frequência ≤ X%. Útil para destacar raras/outliers |
| `--dpi N` | `150` | Resolução das imagens PNG geradas |
| `-L 0` ou `-L 1` | `0` | Nível de análise (0 = por fonte, 1 = por estilo completo) |

### Exemplos

```bash
# Análise básica de todas as páginas
python pdf-fontmap.py contrato.pdf

# Salvar em pasta específica, analisar só páginas 1 a 5
python pdf-fontmap.py contrato.pdf resultados/ --paginas 1-5

# Destacar apenas fontes raras no overlay (≤ 5% de frequência)
python pdf-fontmap.py contrato.pdf resultados/ --overlay-spans 5

# Análise de estilo completo (nível 1), alta resolução
python pdf-fontmap.py laudo.pdf analise/ -L 1 --dpi 200

# Combinar: nível 1, páginas selecionadas, destaque de outliers
python pdf-fontmap.py documento.pdf saida/ -L 1 --paginas 1,3-5,9 --overlay-spans 5
```

---

## Arquivos gerados

Para cada página analisada, o programa cria uma subpasta `pag-N/` com os seguintes arquivos:

### Relatório PDF (`relatorio_fontes.pdf` ou `relatorio_estilos.pdf`)

Arquivo principal da análise. Contém 3 páginas:

**Página 1 — Tabela de evidências**

Tabela com todas as fontes/estilos da página, ordenados do mais frequente ao menos frequente. Cada linha mostra: nome da fonte, contagem absoluta de spans, classe de frequência (com cor), percentual de spans, cobertura de área, e se a fonte está embutida no PDF.

**Página 2 — Overlay por fonte/estilo**

A página original do PDF com retângulos coloridos sobrepostos sobre cada span. Cada cor representa uma fonte diferente. Se `--overlay-spans` for usado, apenas as fontes que satisfazem o critério são pintadas — o restante fica no fundo limpo, tornando imediatamente visíveis as fontes anômalas. Ao clicar num span destacado (em leitores como Adobe Acrobat ou Foxit), abre um popup com detalhes completos do span.

**Página 3 — Overlay por classe**

O mesmo overlay, mas usando as cores fixas de classe (azul = dominante, âmbar = rara, vermelho = outlier, roxo = única). Permite ver de relance a distribuição tipográfica da página inteira.

### Imagens PNG individuais

| Arquivo | Conteúdo |
|---|---|
| `overlay_spans_fontes.png` | Overlay com cores HSL por fonte (L=0) |
| `overlay_spans_fontes_classe.png` | Overlay com cores fixas por classe |
| `hist_fontes_classe.png` | Histograma horizontal: frequência de spans por fonte |
| `cobertura_fontes_classe.png` | Histograma horizontal: cobertura de área por fonte |

*(nomes com `estilos` no lugar de `fontes` para `-L 1`)*

**O histograma de frequência** mostra barras horizontais com o percentual de spans de cada fonte. Linhas verticais marcam os limiares de classe (1%, 5%, 40%). O número absoluto de spans aparece ao lado de cada barra.

**O histograma de cobertura** mostra quanto da área total de texto cada fonte ocupa — complementa a frequência, pois uma fonte com poucos spans longos pode ter baixa frequência mas alta cobertura.

### Arquivos CSV

| Arquivo | Conteúdo |
|---|---|
| `analise_spans.csv` | Dado bruto: um registro por span, com todas as propriedades (coordenadas, fonte, cor, isolamento, `subset_origem`, `subset_conflito`, `subset_divergente`) |
| `inventario_fontes.csv` | Uma linha por dicionário de fonte (xref): BaseFont completo com subset, recurso, embutida, nº de glifos e alfabeto coberto pelo CMap ToUnicode |
| `fontes_extraidas.csv` | Dado agregado por fonte por página (L=0): frequência, classe, área coberta |
| `estilos_extraidos.csv` | Dado agregado por estilo por página (L=1): idem, no nível de style_id |

O `analise_spans.csv` é o arquivo mais rico: permite análises personalizadas, cruzamentos e buscas específicas (ex: "todos os spans com isolamento > 0.8 e fonte não-dominante").

---

## Comportamento inteligente de retomada

Se você interromper a análise e executar o programa novamente na mesma pasta:

- **`analise_spans.csv` já existe** → spans carregados do CSV, PDF não é reaberto
- **Arquivo por página já existe** → ignorado com mensagem `[EXISTENTE]`, não é regererado

Isso é especialmente útil para PDFs grandes ou quando você quer apenas refazer um tipo de saída sem reprocessar tudo.

---

## Limitações

| Limitação | Detalhe |
|---|---|
| **PDFs escaneados** | Imagens não contêm spans de texto. É necessário OCR antes de usar o programa |
| **PDFs protegidos** | Documentos com senha ou restrição de extração de texto não são processados |
| **Texto em imagens embutidas** | Texto dentro de imagens JPEG/PNG incorporadas no PDF não é extraído |
| **Fontes não embutidas** | A coluna `is_embutida` será `False`; a detecção depende da estrutura interna do PDF |
| **Desempenho** | PDFs com centenas de páginas e/ou muitos spans podem levar vários minutos com `--dpi 200`. A passada adicional do pdfminer aumenta o tempo de extração |
| **Texto vertical/rotacionado** | Extraído, mas o bounding box pode não refletir a posição visual corretamente. Páginas rotacionadas ou com CropBox deslocado podem prejudicar o cruzamento geométrico da atribuição de subset |
| **Subsets com programa de fonte compartilhado** | O nome de subset por span provém do DescendantFont (pdfminer): dois dicionários Type0 que apontam para o mesmo programa de fonte embutido serão reportados com o mesmo subset. A distinção completa por dicionário consta em `inventario_fontes.csv` |
| **Ausência de divergência não autentica** | O detector aponta divergência de subset quando ela existe. Um documento editado com a mesma ferramenta da geração original, ou com a página inteira reescrita, não produz esse artefato. Resultado positivo tem peso indiciário; negativo é inconclusivo |

---

## Detecção de subsets divergentes (v2.0)

O PyMuPDF normaliza o nome da fonte nos spans, removendo o prefixo de subconjunto (`GCVRER+ArialMT` → `ArialMT`). Até a v1.x, isso fazia com que caracteres inseridos por ferramenta de edição — embutidos em subset próprio — fossem absorvidos pelo estilo dominante da mesma família: um **falso negativo silencioso**.

A v2.0 corrige isso cruzando geometricamente cada span com os caracteres extraídos pelo `pdfminer.six`, que preserva o nome completo da fonte por caractere. Cada span recebe:

- `subset_prefix` — o subset real que renderizou o span;
- `subset_origem` — `stream` (resolvido por caractere) ou `mapa` (fallback legado, quando o pdfminer não está instalado);
- `subset_conflito` — o span contém caracteres de subsets distintos;
- `subset_divergente` — o subset difere do dominante da mesma família na página (o artefato típico de edição textual).

Divergências disparam um **alerta forense** no console, e o `inventario_fontes.csv` expõe o alfabeto ToUnicode de cada subset — um subset inserido por edição tende a conter exatamente os caracteres re-digitados.

Sem o `pdfminer.six` instalado, o programa avisa explicitamente e opera em modo degradado (comportamento da v1.x), mas o inventário por xref continua revelando múltiplos subsets embutidos da mesma família.

---

## Changelog

### v2.0.0 (2026-07)

Correções de relevância forense — a v1.x produzia falso negativo silencioso em documentos com edição textual:

- **Corrigido**: contagem de fontes embutidas por xref (antes, N subsets da mesma família colapsavam em 1 entrada).
- **Corrigido**: mapa nome→subset com política *first-wins* descartava silenciosamente subsets adicionais da mesma família; spans editados herdavam o subset do texto original.
- **Corrigido**: colisão de chave no mapa nome→xref entre subsets da mesma família (*last-wins*), gravando `font_xref` incorreto.
- **Novo**: atribuição de subset por span via `pdfminer.six` (colunas `subset_origem`, `subset_conflito`, `subset_divergente`).
- **Novo**: `inventario_fontes.csv` com alfabeto ToUnicode por dicionário de fonte.
- **Novo**: alerta forense no console para spans com subset divergente e para famílias com múltiplos subsets embutidos.
- **Validação**: caso positivo — certidão com datas e código de controle substituídos via Acrobat (TouchUp), detectado integralmente; caso negativo — `examples/dummy1.pdf`, sem falso positivo.

---

## Estrutura do projeto

```
pdf-fontmap/
├── pdf-fontmap.py        # Programa principal
├── requirements.txt      # Dependências Python
├── README.md             # Este arquivo
├── docs/
│   └── pdf-fontmap-docs.md   # Documentação técnica completa
└── examples/
    └── (PDFs de exemplo e saídas de referência)
```

---

## Licença

GPL v3 — veja o arquivo `LICENSE` para detalhes.

Qualquer modificação ou derivação deste projeto deve ser distribuída sob a mesma licença, com o código-fonte aberto.
