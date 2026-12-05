# CICD - Aula 02 - Exercício 03

## Criando Projeto

### PROJETO JAVASCRIPT

Crie uma pasta uf-cicd-calcjs-nomealuno  
Acesse a pasta uf-cicd-calcjs-nomealuno  
Crie um repositório GIT.  
Configure seu usuário e email:

```bash
git config --global user.email "<emai@gmail.com>"
git config --global user.name "<NOME DO ALUNO>"
```

Inicialize o projeto Javascript.

```bash
npm init
```

Crie uma pasta src.  
Crie o commit inicial do seu projeto com a estrutura básica;  
Crie um branch develop.  
No branch develop, crie um arquivo calculadora.js dentro da pasta src com a função adição:

```js
// Função de adição
function add(a, b) {
    return a + b;
}

// Exportar as funções
module.exports = {
    add
};
```

Faça o 2º Commit do projeto.  
Ainda no branch develop, altere o arquivo calculadora.js adicionando a função subtração.

```js
// Função de subtração
function subtract(a, b) {
    return a - b;
}

// Exportar as funções
module.exports = {
    add,
    subtract
};
```

Faça o 3º Commit do projeto.  
A partir do branch develop, crie um novo branch chamado feature-multiplicacao.  
Já no branch feature-multiplicacao, altere o arquivo calculadora.js adicionando a função multiplicação.

```js
// Função de multiplicação
function multiply(a, b) {
    return a * b;
}

// Exportar as funções
module.exports = {
  add,
  subtract,
  multiply
};
```

Faça o 4º Commit do projeto.

A partir do branch develop, crie um novo branch chamado feature-divisao.

Já no branch feature-divisao, altere o arquivo calculadora.js adicionando a função divisão.

```js
// Função de divisão
function divide(a, b) {
    if (b === 0) {
    throw new Error("Divisão por zero não é permitida.");
    }
    return a / b;
}

// Exportar as funções
module.exports = {
  add,
  subtract,
  divide,
};
```

Faça o 5º Commit do projeto.  
Vá para o branch develop e faça o merge com o branch feature-multiplicacao.  
Ainda no branch develop, altere o arquivo calculadora.js adicionando a função potenciação.

```js
// Função de potenciação
function power(base, exponent) {
    return Math.pow(base, exponent);
}

// Exportar as funções
module.exports = {
  add,
  subtract,
  multiply,
  power
};
```

Faça o 7º Commit do projeto.  
Vá para o branch feature-divisao e faça o merge com o branch develop.  
Resolva o conflito gerado e faça o 8º Commit;  
Vá para o branch develop e faça o merge com o branch feature-divisao.  
Adicione a biblioteca do JEST para execução dos testes unitário:

```bash
npm install --save-dev jest
```

No branch develop, crie o arquivo calculadora.test.js na pasta src com o conteúdo a seguir;

```js
const { add, subtract, multiply, divide, power } = require('./calculadora');

describe('Funções Matemáticas Básicas', () => {
  
  // Teste da função de adição
  test('Deve adicionar dois números corretamente', () => {
    expect(add(1, 2)).toBe(3);
    expect(add(-1, 1)).toBe(0);
  });

  // Teste da função de subtração
  test('Deve subtrair dois números corretamente', () => {
    expect(subtract(5, 2)).toBe(3);
    expect(subtract(10, 20)).toBe(-10);
  });

  // Teste da função de multiplicação
  test('Deve multiplicar dois números corretamente', () => {
    expect(multiply(3, 4)).toBe(12);
    expect(multiply(-3, 4)).toBe(-12);
  });

  // Teste da função de divisão
  test('Deve dividir dois números corretamente', () => {
    expect(divide(10, 2)).toBe(5);
    expect(divide(9, 3)).toBe(3);
  });

  // Teste de divisão por zero
  test('Deve lançar erro ao tentar dividir por zero', () => {
    expect(() => divide(10, 0)).toThrow("Divisão por zero não é permitida.");
  });

  // Teste da função de potenciação
  test('Deve calcular a potenciação corretamente', () => {
    expect(power(2, 3)).toBe(8);  // 2^3 = 8
    expect(power(5, 2)).toBe(25); // 5^2 = 25
    expect(power(3, 0)).toBe(1);  // 3^0 = 1
    expect(power(7, -1)).toBeCloseTo(0.142857, 6); // 7^-1 = 1/7 = 0.142857...
  });
});
```

Execute os testes unitários para verificar se tudo está ok;

```bash
npm test
```

Faça o 9º Commit do projeto.  
Faça login no Repositorio NPM:

```bash
npm login --auth-type legacy
```

Publique a versao no repositório NPM:

```bash
npm publish
```

Acesse o repositório NPM e verifique se o a versão do projeto uf-cicd-calcjs-nomealuno foi adicionada.

Atualize a chave SSH para envio do projeto para o github:

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Acesse o link https://github.com/settings/keys para cadastro de chave SSH.  
Crie um repositório no github com o nome uf-cicd-calcjs-nomealuno.  
Crie o arquivo .gitignore com o conteúdo gerado pelo site https://gitignore.io/ para aplicações node;  
Faça o envio do código do projeto para o github.  
Crie um arquivo em `.github/workflows/ci.yml` com o seguinte conteúdo:

```yaml
name: CI Pipeline
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # Passo 1: Fazer checkout do código
      - name: Check out the repository
        uses: actions/checkout@v3
```

Faça o 10º Commit do projeto.  
Adicione a task de configuração do NodeJS:

```yaml
      # Passo 2: Instalar o Node.js
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
```

Faça o 11º Commit do projeto.  
Adicione a task responsável por instalar as dependências do projeto:

```yaml
      # Passo 3: Instalar dependências do projeto
      - name: Install dependencies
        run: npm install
```

Faça o 12º Commit do projeto.  
Adicione a task responsável pela execução dos testes do projeto:

```yaml
      # Passo 4: Rodar os testes unitários
      - name: Run tests
        run: npm test
```

Faça o 13º Commit do projeto.  
Crie um segundo stage comado publish que será responsável pela publicação no repositório NPM;

```yaml
  publish:
    runs-on: ubuntu-latest
    needs: build
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      # Passo 1: Fazer checkout do código
      - name: Check out the repository
        uses: actions/checkout@v3
```

Faça o 14º Commit do projeto.  
Adicione a task de configuração do NodeJS:

```yaml
      # Passo 2: Instalar o Node.js
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
```

Gere um TOKEN no repositório NPM e adicione no github como secret com o nome NPM_TOKEN.  
Adicione a task de configuração de autenticação no NPM:

```yaml
      # Passo 3: Autenticar no NPM
      - name: Authenticate to npm
        run: echo "//registry.npmjs.org/:_authToken=${{ secrets.NPM_TOKEN }}" > ~/.npmrc
```

Faça o 15º Commit do projeto.  
Adicione a task de publicação no NPM:

```yaml
      # Passo 4: Publicar no npm, se a versão tiver sido incrementada
      - name: Publish to npm
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

Faça o 16º Commit do projeto.

Faça o cadastro no SONARCLOUD e crie um projeto público com o nome uf-cicd-calcjs-nomealuno;

Gere um TOKEN no SONARCLOUD e adicione no github como secret com o nome SONAR_TOKEN.

Adicione a task responsável por análise estática de código com o sonarcloud antes dos testes unitários;

```yaml
      # Passo 4: Rodar análise de código com SonarCloud
      - name: SonarCloud Scan
        uses: SonarSource/sonarcloud-github-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

Crie o arquivo sonar-project.properties com as seguintes propriedades:

```properties
# Chave única do projeto no SonarCloud
sonar.projectKey=<your-project-key>

# Organização do projeto no SonarCloud
sonar.organization=<your-organization-key>

# Linguagem principal do projeto
sonar.language=js

# Diretório com código fonte a ser analisado
sonar.sources=./src

# Diretório dos testes
sonar.tests=./tests

# Informa o nome da branch padrão (geralmente "main")
sonar.branch.name=main
```

Faça o 17º Commit do projeto.
