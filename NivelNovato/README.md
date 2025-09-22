## 🃏 Super Trunfo de Países - Nível Novato

Este é um projeto simples em linguagem C que simula o **cadastro de duas cartas** do jogo Super Trunfo, com foco em cidades e suas características.

---

### ✅ Objetivo

Criar um programa que:
- Permita ao usuário inserir os dados de **duas cartas**.
- Armazene essas informações em variáveis apropriadas.
- Exiba os dados de forma **clara e organizada** no terminal.

---

### 🏗️ Funcionalidades

Para **cada carta**, o programa solicita:
- **Estado**: Uma letra de 'A' a 'H'
- **Código da Carta**: Uma combinação de letra + número (ex: A01)
- **Nome da Cidade**
- **População**
- **Área** (em km²)
- **PIB** (em bilhões de reais)
- **Número de Pontos Turísticos**

Depois, imprime essas informações formatadas para o usuário.

---

### 🖥️ Exemplo de Execução

```bash
Cadastro da Carta 1:
Informe o Estado (A-H): A
Informe o Código da Carta (ex: A01): A01
Informe o Nome da Cidade: São Paulo
Informe a População: 12325000
Informe a Área (em km²): 1521.11
Informe o PIB (em bilhões de reais): 699.28
Informe o Número de Pontos Turísticos: 50

Cadastro da Carta 2:
Informe o Estado (A-H): B
Informe o Código da Carta (ex: B02): B02
Informe o Nome da Cidade: Rio de Janeiro
Informe a População: 6748000
Informe a Área (em km²): 1200.25
Informe o PIB (em bilhões de reais): 300.50
Informe o Número de Pontos Turísticos: 30

Carta 1:
Estado: A
Código: A01
Nome da Cidade: São Paulo
População: 12325000
Área: 1521.11 km²
PIB: 699.28 bilhões de reais
Número de Pontos Turísticos: 50

Carta 2:
Estado: B
Código: B02
Nome da Cidade: Rio de Janeiro
População: 6748000
Área: 1200.25 km²
PIB: 300.50 bilhões de reais
Número de Pontos Turísticos: 30
🛠️ Tecnologias Utilizadas
Linguagem C (padrão C99)

Terminal/Console

Editor de texto ou IDE (VSCode, Dev-C++, Code::Blocks, etc.)

📦 Como Compilar e Executar
🔧 Compilação (usando GCC):
bash
Copiar código
gcc super_trunfo.c -o super_trunfo
▶️ Execução:
bash
Copiar código
./super_trunfo
💡 Você também pode executar o programa em ambientes online como Replit ou OnlineGDB.

📄 Regras do Projeto
Sem uso de laços (for, while) ou condicionais (if, else).

Leitura e exibição de duas cartas apenas.

Foco em clareza e organização dos dados.

