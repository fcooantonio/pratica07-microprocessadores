# Relatório de Laboratório: Prática 07 - Semáforo Digital com LCD e Temporização

Este repositório contém a documentação em LaTeX do relatório técnico desenvolvido para a **Prática 07** da disciplina de Microprocessadores. O trabalho aborda a implementação do **Desafio 2: Modo Noturno com Frequência Alternada** utilizando o microcontrolador PIC18F4520.

## 👥 Equipe
* Francisco Antonio Paiva de Sousa (Matrícula: 569944)
* Micaias Martins de Aquino (Matrícula: 535732)
* Otoniel Sabino Bezerra de Fraga (Matrícula: 473043)

## 🏢 Instituição
* **Universidade:** Universidade Federal do Ceará (UFC)
* **Campus:** Sobral
* **Curso:** Engenharia de Computação / Engenharia Elétrica
* **Disciplina:** (SBL0082) Microprocessadores
* **Orientadores:** Prof. Me. Alan Marques da Rocha e Prof. Dr. Marcelo Marques Simões de Souza

---

## 🛠️ Ambiente de Desenvolvimento e Ferramentas

O documento foi desenvolvido e diagramado localmente utilizando a seguinte infraestrutura de software:

* **Editor de Texto:** [Visual Studio Code (VS Code)](https://code.visualstudio.com/)
* **Extensão de Desenvolvimento:** [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
* **Distribuição TeX:** [MiKTeX](https://miktex.org/) (Responsável por gerenciar os pacotes estruturais como `abntex2` e `listings`)
* **Ferramenta de Automação de Compilação:** `latexmk` (Utilitário acionado automaticamente pela extensão do VS Code para coordenar as passagens do motor `pdflatex`)

---

## 🗂️ Estrutura do Projeto

O projeto adota uma abordagem modular para otimizar a manutenção do texto acadêmico:

```text
├── .gitignore          # Filtro de arquivos auxiliares gerados pelo MiKTeX
├── README.md           # Instruções gerais do repositório
├── main.tex            # Arquivo centralizador do projeto (Carrega a classe abntex2)
├── capa.tex            # Folha de rosto com dados institucionais e identificação do grupo
├── introducao.tex      # Contextualização sobre sinalização semafórica e microcontroladores
├── objetivos.tex       # Objetivos gerais e específicos da prática laboratorial
├── materiais.tex       # Relação de componentes de hardware e ferramentas de software
├── procedimento.tex    # Descrição da modelagem no Proteus e o código em C do Desafio 2
├── resultados.tex      # Discussão sobre o comportamento síncrono e o fluxo do Modo Noturno
└── conclusao.tex       # Considerações finais sobre a varredura ativa temporizada