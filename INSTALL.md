# Guia de Instalação — pdf-fontmap

Este guia cobre a instalação completa do `pdf-fontmap` no **Windows** e no **Linux**, incluindo como configurar o sistema para rodar o programa de qualquer pasta, sem precisar digitar o caminho completo toda vez.

---

## Índice

1. [O que você vai precisar](#1-o-que-você-vai-precisar)
2. [Instalando o Python](#2-instalando-o-python)
   - 2.1 Windows
   - 2.2 Linux
3. [Baixando o pdf-fontmap](#3-baixando-o-pdf-fontmap)
4. [Criando um ambiente virtual (recomendado)](#4-criando-um-ambiente-virtual-recomendado)
5. [Instalando as dependências](#5-instalando-as-dependências)
6. [Testando a instalação](#6-testando-a-instalação)
7. [Configurando um atalho no sistema](#7-configurando-um-atalho-no-sistema)
   - 7.1 Windows — variável PATH
   - 7.2 Windows — script `.bat`
   - 7.3 Linux — variável PATH e script no `/usr/local/bin`
8. [Solução de problemas comuns](#8-solução-de-problemas-comuns)

---

## 1. O que você vai precisar

Antes de começar, você precisa entender três conceitos básicos:

**Python** é a linguagem em que o programa foi escrito. Para executar um programa Python, você precisa ter o interpretador Python instalado no seu computador — ele lê o arquivo `.py` e executa as instruções.

**pip** é o gerenciador de pacotes do Python. O `pdf-fontmap` depende de bibliotecas externas (como `pymupdf` para ler PDFs e `matplotlib` para gerar gráficos). O `pip` baixa e instala essas bibliotecas automaticamente.

**Ambiente virtual** (ou `venv`) é uma pasta isolada que contém uma instalação Python independente para o seu projeto. Isso evita conflitos entre versões de bibliotecas de projetos diferentes. É uma boa prática usá-lo, mas não é obrigatório.

**Versão mínima necessária:** Python 3.10 ou superior.  
**Versão usada nos testes:** Python 3.12.10.

---

## 2. Instalando o Python

### 2.1 Windows

**Passo 1 — Verificar se já tem Python instalado**

Abra o **Prompt de Comando** (`cmd`):
- Pressione `Win + R`, digite `cmd` e pressione Enter

Digite:
```
python --version
```

Se aparecer `Python 3.10.x` ou superior, pule para a [seção 3](#3-baixando-o-pdf-fontmap).  
Se aparecer erro ou uma versão inferior a 3.10, continue abaixo.

**Passo 2 — Baixar o instalador**

Acesse [https://www.python.org/downloads/](https://www.python.org/downloads/) e clique em **Download Python 3.x.x** (a versão mais recente).

**Passo 3 — Instalar com atenção a uma opção crítica**

Execute o instalador baixado. Na primeira tela, **antes de clicar em qualquer coisa**, marque a opção:

```
☑ Add Python to PATH
```

> **Por que isso importa?** O PATH é uma lista de pastas que o Windows consulta quando você digita um comando no terminal. Se o Python não estiver no PATH, o Windows não sabe onde encontrá-lo e retorna erro. Essa caixinha faz essa configuração automaticamente.

Depois clique em **Install Now** e aguarde a conclusão.

**Passo 4 — Verificar a instalação**

Feche e abra um novo `cmd`. Digite:
```
python --version
pip --version
```

Ambos devem mostrar versões sem erro.

---

### 2.2 Linux

No Linux, o Python geralmente já vem instalado. Verifique:

```bash
python3 --version
```

Se a versão for inferior a 3.10, atualize pelo gerenciador de pacotes da sua distribuição:

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

**Fedora / RHEL:**
```bash
sudo dnf install python3 python3-pip
```

**Arch Linux:**
```bash
sudo pacman -S python python-pip
```

> **Nota sobre Linux:** no Linux, o comando é `python3` (não `python`). Isso existe porque sistemas mais antigos vinham com Python 2 instalado, e o nome `python` era reservado para ele. Hoje a maioria das distros modernas já aponta `python` para o Python 3, mas `python3` é mais seguro de usar.

---

## 3. Baixando o pdf-fontmap

### Opção A — Com Git (recomendado)

Se você tem o Git instalado:

```bash
git clone https://github.com/seu-usuario/pdf-fontmap.git
cd pdf-fontmap
```

### Opção B — Download manual

1. Acesse a página do projeto no GitHub
2. Clique em **Code → Download ZIP**
3. Extraia o ZIP em uma pasta de sua escolha
4. Abra o terminal nessa pasta

---

## 4. Criando um ambiente virtual (recomendado)

Um ambiente virtual isola as dependências deste projeto das de outros projetos Python no seu sistema. Pense nele como uma "caixa separada" para cada projeto.

### Windows

```cmd
cd C:\caminho\para\pdf-fontmap

python -m venv venv
venv\Scripts\activate
```

Você saberá que está dentro do ambiente virtual quando o terminal mostrar `(venv)` no início da linha:
```
(venv) C:\caminho\para\pdf-fontmap>
```

### Linux

```bash
cd /caminho/para/pdf-fontmap

python3 -m venv venv
source venv/bin/activate
```

Você verá `(venv)` no início do prompt:
```
(venv) usuario@maquina:~/pdf-fontmap$
```

### Para desativar o ambiente virtual

Quando quiser sair do ambiente virtual (ao terminar de usar o programa):
```
deactivate
```

> **Importante:** sempre que abrir um novo terminal para usar o `pdf-fontmap`, lembre de ativar o ambiente virtual novamente com `venv\Scripts\activate` (Windows) ou `source venv/bin/activate` (Linux) antes de executar o programa.

---

## 5. Instalando as dependências

Com o ambiente virtual ativado (ou sem ele, se preferir instalar globalmente), instale as bibliotecas necessárias:

```bash
pip install -r requirements.txt
```

Isso instalará automaticamente:

| Biblioteca | Para que serve |
|---|---|
| `pymupdf` | Ler o PDF e extrair os spans de texto |
| `pdfminer.six` | Preservar o nome completo da fonte por caractere (atribuição de subset por span) |
| `pandas` | Organizar os dados em tabelas (DataFrames) |
| `numpy` | Cálculos numéricos auxiliares |
| `matplotlib` | Gerar os histogramas PNG |
| `pillow` | Compor os overlays PNG com legendas |

A instalação pode levar alguns minutos dependendo da sua conexão. Você verá mensagens como `Downloading pymupdf...` e `Successfully installed...` ao final.

**Verificar se instalou corretamente:**

```bash
python -c "import fitz, pandas, numpy, matplotlib, PIL; print('OK')"
```

Se aparecer `OK`, tudo está instalado.  
Se aparecer `ModuleNotFoundError`, alguma biblioteca não foi instalada — releia o passo acima.

---

## 6. Testando a instalação

Execute o programa com um PDF qualquer:

```bash
# Windows
python pdf-fontmap.py seu_arquivo.pdf saida_teste/

# Linux
python3 pdf-fontmap.py seu_arquivo.pdf saida_teste/
```

Se tudo estiver correto, você verá no terminal a extração de metadados, a tabela de fontes por página e a geração dos arquivos na pasta `saida_teste/`.

---

## 7. Configurando um atalho no sistema

Por padrão, para executar o programa você precisa:
1. Abrir o terminal
2. Navegar até a pasta onde está o `pdf-fontmap.py`
3. Digitar o comando completo

Com a configuração abaixo, você poderá executar o programa de **qualquer pasta**, apenas digitando `pdf-fontmap documento.pdf`.

---

### 7.1 Windows — adicionando ao PATH

O **PATH** é uma variável do sistema que contém uma lista de pastas. Quando você digita um comando no terminal, o Windows procura um executável com esse nome em cada uma dessas pastas, na ordem. Se encontrar, executa. Se não encontrar, retorna "não é reconhecido como comando".

**Passo 1 — Criar um script de atalho**

Crie um arquivo chamado `pdf-fontmap.bat` na pasta do projeto com o seguinte conteúdo (ajuste o caminho):

```bat
@echo off
python "C:\caminho\completo\para\pdf-fontmap\pdf-fontmap.py" %*
```

O `%*` repassa todos os argumentos que você digitar para o Python.

**Passo 2 — Adicionar a pasta ao PATH**

1. Pressione `Win + S` e pesquise por **"variáveis de ambiente"**
2. Clique em **"Editar as variáveis de ambiente do sistema"**
3. Na janela que abrir, clique em **"Variáveis de Ambiente..."**
4. Na seção **"Variáveis do usuário"**, selecione a linha `Path` e clique em **Editar**
5. Clique em **Novo** e adicione o caminho completo da pasta onde está o `pdf-fontmap.bat`:
   ```
   C:\caminho\completo\para\pdf-fontmap
   ```
6. Clique em OK em todas as janelas

**Passo 3 — Testar**

Feche e abra um novo terminal (`cmd`). De qualquer pasta, digite:

```cmd
pdf-fontmap --help
```

Se aparecer a ajuda do programa, funcionou.

---

### 7.2 Windows — alternativa mais simples (script na pasta do Python)

Uma alternativa sem mexer no PATH é colocar o script `.bat` diretamente na pasta `Scripts` do Python, que já está no PATH:

```cmd
:: Descubra onde está a pasta Scripts
python -c "import sys; print(sys.prefix)"
```

Copie o `pdf-fontmap.bat` para a subpasta `Scripts` do caminho que aparecer. Por exemplo:
```
C:\Users\SeuNome\AppData\Local\Programs\Python\Python312\Scripts\
```

---

### 7.3 Linux — atalho global via script executável

No Linux, a organização do sistema de arquivos segue o padrão FHS (Filesystem Hierarchy Standard). As pastas relevantes são:

| Pasta | Finalidade |
|---|---|
| `/usr/bin/` | Programas do sistema disponíveis para todos os usuários |
| `/usr/local/bin/` | Programas instalados manualmente pelo administrador |
| `~/.local/bin/` | Programas do usuário atual (não requer sudo) |

A pasta `/usr/local/bin/` é a mais adequada para instalar o `pdf-fontmap` de forma permanente.

**Passo 1 — Criar o script de atalho**

Crie um arquivo chamado `pdf-fontmap` (sem extensão) em `/usr/local/bin/`:

```bash
sudo nano /usr/local/bin/pdf-fontmap
```

Escreva o seguinte conteúdo (ajuste o caminho):

```bash
#!/bin/bash
python3 /caminho/completo/para/pdf-fontmap/pdf-fontmap.py "$@"
```

O `"$@"` repassa todos os argumentos que você digitar para o Python.

**Passo 2 — Tornar o script executável**

```bash
sudo chmod +x /usr/local/bin/pdf-fontmap
```

> **Por que chmod?** No Linux, um arquivo novo não tem permissão de execução por padrão. O comando `chmod +x` adiciona essa permissão, dizendo ao sistema que este arquivo pode ser executado como um programa.

**Passo 3 — Testar**

Abra um novo terminal. De qualquer pasta, digite:

```bash
pdf-fontmap --help
```

Se aparecer a ajuda do programa, funcionou.

---

### 7.3b Linux — alternativa sem sudo (pasta do usuário)

Se você não tem acesso de administrador (`sudo`), use a pasta `~/.local/bin/`:

```bash
# Criar a pasta se não existir
mkdir -p ~/.local/bin

# Criar o script
nano ~/.local/bin/pdf-fontmap
```

Conteúdo do script:
```bash
#!/bin/bash
python3 /caminho/completo/para/pdf-fontmap/pdf-fontmap.py "$@"
```

Tornar executável:
```bash
chmod +x ~/.local/bin/pdf-fontmap
```

**Verificar se `~/.local/bin` está no PATH:**

```bash
echo $PATH
```

Se o caminho `~/.local/bin` não aparecer na saída, adicione ao final do arquivo `~/.bashrc` (ou `~/.zshrc` se usar Zsh):

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

### 7.3c Linux — usando ambiente virtual no atalho

Se você instalou as dependências dentro de um ambiente virtual, o script de atalho precisa ativá-lo antes de executar o programa:

```bash
#!/bin/bash
source /caminho/completo/para/pdf-fontmap/venv/bin/activate
python3 /caminho/completo/para/pdf-fontmap/pdf-fontmap.py "$@"
```

---

## 8. Solução de problemas comuns

**`python` não é reconhecido como comando (Windows)**

O Python não foi adicionado ao PATH durante a instalação. Solução: reinstale o Python marcando a opção "Add Python to PATH", ou adicione manualmente conforme a seção 7.1.

---

**`ModuleNotFoundError: No module named 'fitz'`**

A biblioteca `pymupdf` não está instalada no ambiente Python que está sendo usado. Verifique se o ambiente virtual está ativado e rode novamente:
```bash
pip install pymupdf
```

---

**`Permission denied` ao criar o script em `/usr/local/bin/` (Linux)**

Você precisa de privilégios de administrador. Use `sudo` antes do comando, ou use a alternativa `~/.local/bin/` descrita na seção 7.3b.

---

**O programa abre mas não gera os arquivos PNG**

Verifique se `pillow` e `matplotlib` estão instalados:
```bash
python -c "import PIL; import matplotlib; print('OK')"
```

---

**`PDF não tem texto extraível` ou `Nenhum span extraído`**

O PDF provavelmente é um documento escaneado (imagem). O `pdf-fontmap` não funciona com PDFs baseados em imagem. Você precisará aplicar OCR primeiro para gerar um PDF com texto real.

---

**Caracteres estranhos nas legendas dos overlays (caixinhas ou símbolos)**

O programa não encontrou uma fonte do sistema compatível e está usando a fonte de fallback do Pillow. Instale as fontes Liberation ou DejaVu:

```bash
# Ubuntu / Debian
sudo apt install fonts-liberation fonts-dejavu
```

No Windows, as fontes Arial já devem estar presentes. Se não estiver, reinstale o pacote de fontes do Office ou baixe a Liberation Sans em [https://github.com/liberationfonts/liberation-fonts](https://github.com/liberationfonts/liberation-fonts).
