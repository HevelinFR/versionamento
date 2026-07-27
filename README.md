# Dicas de Versionamento com Git e GitHub

Este repositório foi criado para compartilhar explicações simples, comandos básicos e boas práticas sobre versionamento de código utilizando Git e GitHub.

## O que é versionamento?

Versionamento é uma forma de registrar as alterações realizadas em um projeto ao longo do tempo.

Com o versionamento, podemos:

* acompanhar o histórico do projeto;
* identificar quem fez cada alteração;
* recuperar versões anteriores;
* trabalhar em equipe;
* testar mudanças sem prejudicar o projeto principal.

## O que é Git?

Git é uma ferramenta de controle de versões instalada no computador.

Ele registra as alterações feitas nos arquivos de um projeto.

Com o Git, podemos criar commits, branches e consultar o histórico de alterações, mesmo sem conexão com a internet.

## O que é GitHub?

GitHub é uma plataforma online utilizada para armazenar e compartilhar repositórios Git.

Com o GitHub, podemos:

* salvar projetos na internet;
* trabalhar em equipe;
* compartilhar códigos;
* criar branches;
* abrir Pull Requests;
* acompanhar alterações;
* revisar códigos.

## Git e GitHub são a mesma coisa?

Não.

* **Git:** ferramenta instalada no computador para controlar versões.
* **GitHub:** plataforma online para armazenar e compartilhar repositórios Git.

## O que é um repositório?

Um repositório é a pasta de um projeto que está sendo controlada pelo Git.

Existem dois tipos principais:

* **Repositório local:** fica armazenado no computador.
* **Repositório remoto:** fica armazenado em uma plataforma online, como o GitHub.

## O que é um commit?

Um commit é um registro das alterações realizadas no projeto.

Ele funciona como um ponto salvo no histórico.

Exemplo:

```bash
git commit -m "feat: adiciona página inicial"
```

A mensagem do commit deve explicar de forma simples o que foi alterado.

## O que é staging?

Staging é uma área intermediária onde colocamos as alterações que serão incluídas no próximo commit.

Para adicionar um arquivo à área de staging:

```bash
git add nome-do-arquivo
```

Para adicionar todas as alterações:

```bash
git add .
```

## O que é uma branch?

Uma branch é uma linha separada de desenvolvimento.

Ela permite criar ou testar uma funcionalidade sem alterar diretamente a branch principal.

Exemplo:

```bash
git checkout -b nova-funcionalidade
```

Para voltar para a branch principal:

```bash
git checkout main
```

## O que é a branch main?

A `main` é normalmente a branch principal do projeto.

Ela costuma armazenar a versão mais estável e atualizada da aplicação.

## O que é README?

O `README.md` é um arquivo de apresentação do projeto.

Ele pode conter:

* descrição do projeto;
* instruções de instalação;
* tecnologias utilizadas;
* comandos importantes;
* exemplos de uso;
* informações para colaboradores.

## O que é .gitignore?

O arquivo `.gitignore` informa ao Git quais arquivos ou pastas não devem ser enviados para o repositório.

Exemplo:

```gitignore
node_modules/
.env
nao-publicar.txt
```

Arquivos com senhas, configurações privadas ou dependências geralmente não devem ser publicados.

## Comandos básicos

### Iniciar um repositório

```bash
git init
```

### Verificar o estado dos arquivos

```bash
git status
```

### Adicionar um arquivo ao staging

```bash
git add nome-do-arquivo
```

### Adicionar todas as alterações

```bash
git add .
```

### Criar um commit

```bash
git commit -m "mensagem do commit"
```

### Consultar o histórico de commits

```bash
git log
```

### Adicionar um repositório remoto

```bash
git remote add origin URL_DO_REPOSITORIO
```

### Verificar o repositório remoto

```bash
git remote -v
```

### Trocar o endereço do repositório remoto

```bash
git remote set-url origin NOVA_URL
```

### Enviar alterações para o GitHub

```bash
git push -u origin main
```

### Baixar alterações do GitHub

```bash
git pull origin main
```

### Clonar um repositório

```bash
git clone URL_DO_REPOSITORIO
```

## Fluxo básico de trabalho

O fluxo mais comum é:

```bash
git status
git add .
git commit -m "descrição da alteração"
git push
```

Antes de começar a trabalhar em um projeto compartilhado, é recomendado baixar as alterações mais recentes:

```bash
git pull
```

## Boas práticas

* Utilize mensagens de commit claras.
* Faça commits pequenos e organizados.
* Não publique senhas ou dados pessoais.
* Use o arquivo `.gitignore`.
* Execute `git pull` antes de começar uma alteração.
* Verifique a branch atual antes de publicar.
* Utilize branches para desenvolver novas funcionalidades.
* Revise as alterações antes de fazer o commit.

## Exemplos de mensagens de commit

```bash
git commit -m "feat: adiciona formulário de cadastro"
```

```bash
git commit -m "fix: corrige erro no botão de login"
```

```bash
git commit -m "docs: atualiza documentação do projeto"
```

```bash
git commit -m "style: ajusta espaçamento da página"
```

## Conclusão

O Git ajuda a controlar as versões do projeto no computador, enquanto o GitHub permite armazenar, compartilhar e colaborar em projetos pela internet.

Utilizar essas ferramentas facilita a organização, a segurança e o trabalho em equipe.
