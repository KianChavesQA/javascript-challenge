# 🚀 Desafios de Lógica em JavaScript

Este repositório contém uma coleção de scripts desenvolvidos para resolver problemas de manipulação de objetos, estruturas de repetição, formatação de dados e algoritmos de ordenação.

## 📂 Descrição dos Ficheiros

1. **cleaning.js** - Limpeza de Objetos  
   **Objetivo:** Remover propriedades de um objeto caso o valor atribuído a elas seja estritamente null.  
   **Exemplo de Uso:**

   ```javascript
   const obj = { name: null, surname: "Silva", age: 30 };
   cleanObject(obj); // Remove a propriedade 'name'
   ```

2. **frame.js** - Gerador de Molduras  
   **Objetivo:** Desenhar uma moldura retangular no console utilizando caracteres ASCII (+, - e espaços).  
   **Lógica:**
   - Constrói a line (topo e base) e a middleLine (laterais) com base no número de colunas (row).
   - Utiliza loops for para preencher o conteúdo interno.
   - Imprime a estrutura respeitando as dimensões de largura e altura (column).

3. **organizer.js** - Ordenação de Prioridade  
   **Objetivo:** Ordenar uma lista de usuários priorizando primeiro o usuário logado (itsMe) e, em seguida, os administradores (admin).  
   **Lógica:**
   - Utiliza o método .sort() com funções de comparação customizadas.
   - Prioridade 1: Se itsMe for verdadeiro, o objeto assume uma posição anterior no array (índice menor).
   - Prioridade 2: Uma segunda ordenação é aplicada para agrupar administradores no topo.

4. **percentage.js** - Cálculo de Porcentagem  
   **Objetivo:** Calcular e exibir a relação percentual entre dois números.  
   **Lógica:**
   - Divide o numerador pelo denominador para obter o valor decimal.
   - Multiplica o resultado por 100 para converter em escala percentual.
   - Retorna uma string formatada para facilitar a leitura.

5. **stringCounter.js** - Contador de Caracteres  
   **Objetivo:** Contar quantas vezes uma letra específica aparece em uma string.  
   **Lógica:**
   - Itera sobre a string utilizando um loop for...in.
   - Incrementa um contador sempre que houver uma correspondência entre o caractere atual e a letra pesquisada.
   - Possui tratamento gramatical para exibir "vez" (singular) ou "vezes" (plural).

## 🛠️ Tecnologias Utilizadas

- **Runtime:** Node.js
- **Linguagem:** JavaScript (ES6+)

## 🚀 Quick Start

```bash
# Clonar o repositório
git clone <url-do-repositorio>

# Executar um script
node cleaning.js
```

## 📝 Exemplos

Cada ficheiro inclui exemplos prontos para execução. Consulte o código dentro de cada arquivo para detalhes específicos.

## 📄 Licença

MIT

**Ponto de Atenção:** A lógica atual deleta apenas uma propriedade por execução (a primeira que encontrar como nula). Caso existam múltiplos campos nulos, seriam necessárias múltiplas chamadas ou uma estrutura de repetição.

Dica: Para rodar qualquer um dos scripts, utilize o comando `node nome-do-arquivo.js` no seu terminal.
