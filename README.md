# Modelo de Relatório de Estágio em LaTeX

Este repositório contém um modelo/template acadêmico genérico estruturado para Relatório de Estágio Supervisionado Obrigatório em LaTeX, adaptado às diretrizes e normas usuais de formatação acadêmica.

Todas as informações pessoais, institucionais e conteúdos específicos foram substituídos por instruções detalhadas em português sobre o que deve ser escrito em cada seção do relatório.

---

## 📁 Estrutura de Arquivos do Projeto

O modelo é dividido de forma modular em vários arquivos `.tex` para facilitar a manutenção e organização:

- **`main.tex`**: Arquivo principal que carrega os pacotes, define as configurações de formatação (margens, espaçamentos, fontes) e inclui todos os outros arquivos do relatório.
- **`capa.tex`**: Capa externa com informações institucionais, nome do estagiário, título, cidade e ano.
- **`capa2.tex`**: Folha de rosto interna com o detalhamento da finalidade do projeto e nome do orientador.
- **`resumo.tex`**: Resumo em língua portuguesa (contendo instruções estruturais e palavras-chave).
- **`abstract.tex`**: Resumo em língua inglesa (versão traduzida do resumo).
- **`lista-de-figuras.tex`**: Sumário automático/manual de figuras utilizadas.
- **`lista-de-quadros.tex`**: Sumário automático/manual de quadros/tabelas qualitativas utilizadas.
- **`lista-de-abreviaturas-e-siglas.tex`**: Tabela de correspondência de siglas usadas no texto.
- **`sumario.tex`**: Sumário geral do relatório de estágio.
- **`1-introducao.tex`**: Seção introdutória contendo a área de conhecimento, objetivos (geral e específicos) e a justificativa.
- **`2-apresentacao-empresa.tex`**: Seção de apresentação da empresa concedente (histórico, porte, produtos e serviços).
- **`3-metodologia.tex`**: Descrição dos métodos, frameworks e cronograma de execução do estágio (Quadro 1).
- **`4-revisao-bibliografica.tex`**: Fundamentação teórica contendo exemplos de citações acadêmicas e citação a um autor modelo (`Silva, 2025`).
- **`5-atividades-desenvolvidas.tex`**: Relato das atividades práticas de estágio. Contém exemplos de:
  - **Figura genérica** (`figura1.png`)
  - **Tabela genérica** (laterais abertas, dados quantitativos)
  - **Quadro genérico** (laterais fechadas, dados qualitativos)
- **`6-consideracoes-finais.tex`**: Conclusão geral, autoavaliação e principais aprendizados do estágio.
- **`referencias.tex`**: Bibliografia contendo formatações exemplares (livros, artigos e sites) segundo o padrão ABNT, incluindo o autor fictício citado.

---

## ⚙️ Programas e Ferramentas para Baixar

Para editar e compilar este relatório localmente no Windows, você precisará instalar uma distribuição LaTeX e um editor de código. A seguir estão os programas recomendados:

### 1. Distribuição LaTeX (Compilador)

A distribuição contém o compilador (como o `pdflatex`) e todos os pacotes necessários para diagramação de texto.

- **MiKTeX** (Recomendado para Windows): É leve e baixa pacotes adicionais de forma automática sob demanda.
  - 🌐 [Baixar MiKTeX](https://miktex.org/download)

### 2. Editor de Texto

#### VS Code + Extensões (Altamente Recomendado)

O VS Code é um editor moderno com excelente suporte a LaTeX por meio de extensões gratuitas.

- 🌐 [Baixar Visual Studio Code](https://code.visualstudio.com/)
- **Extensões essenciais no VS Code**:
  1. **LaTeX Workshop** (desenvolvida por _James Yu_): Permite compilar o código apertando um botão, autocompleta comandos, exibe avisos de erros e fornece um visualizador de PDF integrado.
  2. **LTeX – LanguageTool** (opcional): Excelente corretor gramatical e ortográfico para português e inglês.

## 🚀 Como Compilar o Relatório

### Utilizando o VS Code (com LaTeX Workshop)

1. Abra a pasta do projeto no VS Code.
2. Abra o arquivo `main.tex`.
3. Clique no ícone do TeX no menu lateral esquerdo (guia do LaTeX Workshop).
4. Sob **Commands**, selecione **Build LaTeX project** (ou use o atalho padrão `Ctrl + Alt + B`).
5. Para visualizar o PDF gerado ao lado do código, clique em **View LaTeX PDF** > **View in VS Code tab** (atalho `Ctrl + Alt + V`).

### Utilizando a Linha de Comando (PowerShell / Terminal)

Navegue até a pasta do projeto e execute o comando abaixo duas vezes (a segunda execução é necessária para atualizar referências cruzadas e números de página no sumário):

```bash
pdflatex main.tex
pdflatex main.tex
```

---

## 💡 Dicas de Customização

- Substitua todos os textos fictícios e explicativos de cada seção pelo seu relato de estágio.
- Para inserir novas figuras, coloque as imagens na pasta raiz e utilize a tag `\includegraphics` conforme exemplificado em `5-atividades-desenvolvidas.tex`.
- Use a `Tabela 1` ou o `Quadro 2` do capítulo 5 como modelos para apresentar dados quantitativos ou textuais, respectivamente.
