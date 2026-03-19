# Projeto Pedagógico de Curso (PPC) - Engenharia de Materiais UFPel

Este repositório contém o código-fonte e a documentação do Projeto Pedagógico do Curso (PPC) de Engenharia de Materiais da Universidade Federal de Pelotas (UFPel). 

O documento é gerado dinamicamente utilizando **Quarto**, scripts em **Python** e dados extraídos de uma folha de cálculo do Google Sheets, permitindo a exportação contínua tanto para um site interativo (HTML) quanto para um documento oficial (PDF).

## 📂 Estrutura do Repositório

* `_quarto.yml`: Ficheiro de configuração principal do site e do PDF.
* `index.qmd`: Página inicial do site.
* `capitulos/`: Ficheiros Markdown (`.qmd`) com o texto dos capítulos do PPC (Contexto, Perfil do Egresso, Matriz Curricular, etc.).
* `scripts/`: Scripts em Python para automatização (ex: extração de dados das ementas e bibliografias).
* `dados/`: Diretório para armazenamento local de ficheiros `.csv` descarregados temporariamente.
* `referencias.bib`: Ficheiro BibTeX centralizado com as referências bibliográficas do curso.
* `abnt.csl`: Ficheiro de estilo para a formatação das citações segundo as normas da ABNT.
* `assets/`: Imagens, logótipos e ficheiros de estilo personalizados.

## ⚙️ Pré-requisitos

Para compilar este projeto localmente (seja em FreeBSD, Linux, macOS ou Windows), é necessário ter instalado:

1. [Quarto](https://quarto.org/docs/get-started/)
2. [Python 3](https://www.python.org/downloads/) (com as bibliotecas listadas em `requirements.txt`, como o `pandas`)
3. Git

## 🚀 Como Compilar o Projeto Localmente

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/engmatufpel/ppc.git](https://github.com/engmatufpel/ppc.git)
   cd ppc
   ```
2. Atualizar os dados das disciplinas (Ementário):

Antes de compilar, execute o script para descarregar a versão mais recente da folha de cálculo com as ementas:

```bash
python scripts/fetch_google_sheets.py
```

3. Pré-visualizar o site:

Este comando compila o projeto e abre uma pré-visualização no navegador, atualizando automaticamente sempre que guardar um ficheiro:

```bash
quarto preview
```

4. Gerar a versão final (HTML e PDF):

```bash
quarto render
```

🤝 Como Contribuir

A manutenção deste PPC foi pensada para facilitar o trabalho conjunto do corpo docente:

- Ementas e Bibliografias: A atualização das disciplinas é feita diretamente na folha de cálculo partilhada do Google Sheets. Não é necessário editar os ficheiros deste repositório para alterar a carga horária ou a bibliografia de uma disciplina.
- Texto Geral do PPC: Correções no texto base (histórico, metodologias, regras de TCC/Estágio) devem ser feitas editando os ficheiros .qmd na pasta capitulos/. Sinta-se à vontade para submeter um Pull Request ou contactar a coordenação.

📞 Coordenação

Prof. Dr. Sergio da Silva Cava

Coordenador do Curso de Engenharia de Materiais - UFPel
