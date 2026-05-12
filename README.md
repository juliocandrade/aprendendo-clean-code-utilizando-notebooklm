# aprendendo-clean-code-utilizando-notebooklm
Uso do NotebookLM para o aprendizado de clean code
# 📘 Caderno Temático: Clean Code: & Desenvolvimento Eficiente

## 🎯 Contexto e Objetivos
Este repositório contém o desenvolvimento de um caderno de estudos inteligente criado com o auxílio do **NotebookLM**. O tema escolhido foi **Clean Code: & Desenvolvimento Eficiente** devido à sua relevância em boas práticas para a programação.

* **Objetivo Principal:** Dominar os conceitos de Clean Code.
* **Meta de Estudo:** Criar um fluxo de trabalho onde a IA atue como um tutor socrático, filtrando ruídos das fontes selecionadas.

---

## 📚 Curadoria de Fontes
As fontes abaixo foram selecionadas por sua autoridade e licença aberta, servindo de base para o treinamento do notebook:

1.  **[Clean Code](https://www.lkhibra.ma/books/clean-code.pdf)**: [Link para website contendo o pdf do livro Clean Code. A Handbook of Agile Software Craftsmanship].
2.  **[Clean Code - Uncle Bob / Lesson 1](https://www.youtube.com/watch?v=7EmboKQH8lM)**: [Link para o vídeo 1 da série de vídeo sobre Clean Code - Uncle Bob].
3.  **[Clean Code - Uncle Bob / Lesson 2](https://www.youtube.com/watch?v=2a_ytyt9sf8)**: [Link para o vídeo 2 da série de vídeo sobre Clean Code - Uncle Bob].
4.  **[Clean Code - Uncle Bob / Lesson 3](https://www.youtube.com/watch?v=Qjywrq2gM8o)**: [Link para o vídeo 3 da série de vídeo sobre Clean Code - Uncle Bob].
5.  **[Clean Code - Uncle Bob / Lesson 4](https://www.youtube.com/watch?v=58jGpV2Cg50)**: [Link para o vídeo 4 da série de vídeo sobre Clean Code - Uncle Bob].
6.  **[Clean Code - Uncle Bob / Lesson 5](https://www.youtube.com/watch?v=sn0aFEMVTpA)**: [Link para o vídeo 5 da série de vídeo sobre Clean Code - Uncle Bob].
7.  **[Clean Code - Uncle Bob / Lesson 6](https://www.youtube.com/watch?v=l-gF0vDhJVI)**: [Link para o vídeo 6 da série de vídeo sobre Clean Code - Uncle Bob].

> **Acesso ao Notebook:** [Clean Code: A Handbook of Agile Software Craftsmanship](https://notebooklm.google.com/notebook/d745368d-457e-4270-982b-35641e59b233)

---

## 🧠 Engenharia de Prompts e "Cicatrizes"
Documentar o raciocínio é essencial. Nesta seção, registro a evolução das interações e os ajustes técnicos realizados.

### Registro de Iterações (Troubleshooting)
| Prompt Inicial | Problema Encontrado | Refinamento (Prompt Final) | Por que melhorou? |
| :--- | :--- | :--- | :--- |
| "O que é SRP?" | Resposta muito teórica e abstrata. | "Explique o Princípio de Responsabilidade Única (SRP) com um exemplo de código 'antes e depois' em Java." | A IA forneceu uma visualização prática que facilitou a memorização. |
| "Resuma o livro." | O resumo ignorou detalhes sobre nomes de variáveis. | "Extraia especificamente as regras de 'Nomes Significativos' mencionadas no Capítulo 2 do livro do Robert Martin." | Forçou o NotebookLM a focar em uma seção específica da fonte carregada. |

**Dificuldade Encontrada:** Inicialmente, a IA misturava conceitos de linguagens diferentes. **Ajuste:** Passei a especificar a linguagem (ex: "Considere padrões de Java") nos prompts de contexto.

### Dificuldades e Aprendizados:
* **Context Window:** Identifiquei que, ao cruzar muitas fontes, a IA por vezes priorizava a última lida. Reajustei pedindo: "Compare a visão da Fonte A com a Fonte B".
* **Alucinações:** Reduzi erros pedindo que o NotebookLM sempre incluísse a citação direta do documento fonte.

---

## 🏁 Miniguia de Estudo (Entrega Final)

### 1. Resumos Estruturados
O estudo consolidou os seguintes pilares:
*   **Nomes Significativos:** Variáveis e funções devem revelar intenção. Se um nome precisa de um comentário, ele não é limpo.
*   **Funções Pequenas e Únicas (SRP):** Uma função deve fazer apenas uma coisa e possuir o mínimo de argumentos possível (idealmente 0 a 2).
*   **Regra do Escoteiro:** O compromisso de sempre deixar o código um pouco melhor do que você o encontrou.

### 2. Glossário de Conceitos Aprendidos
*   **DRY (Don't Repeat Yourself):** Evitar a duplicação de lógica para facilitar a manutenção futura.
*   **KISS (Keep It Simple, Stupid):** Priorizar a simplicidade; códigos complexos são mais difíceis de testar e manter.
*   **Refatoração:** Alterar a estrutura interna do código sem mudar seu comportamento externo.
*   **Code Smells:** Sinais visuais ou estruturais que indicam que o código precisa de melhorias.

### 3. Toolkit de Prompts Reutilizáveis
Estes prompts podem ser usados para revisar este tema ou validar códigos reais:
*   `Revisão de Código:` "Atue como um revisor sênior. Analise o código abaixo e identifique 3 violações de Clean Code: [inserir código]."
*   `Criação de Analogias:` "Explique o conceito de acoplamento fraco usando uma analogia com peças de computador."
*   `Gerador de Checklist:` "Crie uma lista de verificação de 5 pontos para validar se uma classe respeita o princípio de OCP (Open/Closed Principle)."