# Contribuindo com um projeto no github

## 📘 Passo a passo para contribuir com o projeto no GitHub

### ✅ Pré-requisitos

Antes de começar, você precisa ter instalado:

- [Git](https://git-scm.com/)
- Um editor de código (para esse projeto use o [Android Studio](https://developer.android.com/studio?hl=pt-br))
- Acesso à sua conta do [GitHub](https://github.com/)
- Link do repositório do projeto (fornecido pelo líder do projeto)

# 🚀 Etapas para baixar o repositório e começar a contribuir

Na raiz da pasta ou disco que desejar, clique com o **botão direito** e abra o bash do GitHub

![image.png](https://github.com/user-attachments/assets/81d7b0ba-215b-41f4-8bbd-783bf8a433cc)


### 1. **Criar uma pasta no seu computador para o projeto (opcional)**

```bash
mkdir projetos-faculdade
cd projetos-faculdade
```

![image.png](https://github.com/user-attachments/assets/8b610e22-6fe0-459f-95c0-abb712940443)

### 2. **Clonar o repositório do GitHub**

```bash
git clone https://github.com/ferreiraffj/MemorizeFlashcardApp.git
```

![image.png](https://github.com/user-attachments/assets/29944a91-7d26-45ff-afef-81588cd1f070)

### 3. **Acessar a pasta do projeto**

```bash
cd nome-do-repositorio
```

![image.png](https://github.com/user-attachments/assets/fb02f7a3-5f2c-44aa-9103-026babcd87b6)

### 4. **Configurar seu usuário do Git (se ainda não estiver configurado)**

Verifique o usuário logado:

```bash
git config --global user.name
git config --global user.email
```

![image.png](https://github.com/user-attachments/assets/c72c0311-1e47-4542-8b5f-0a07c9771af2)

# 👨🏻‍💻 Padrão de branchs e commits

### Branchs

Antes de enviar o código para a produção (branch **main**) o PR (Pull Request) deve ser feito na branch que diz respeito ao que está sendo criado, modificado, ou corrigido, e somente após a validação realizar o merge - unir o novo código ao código principal, main.

As branchs possuem um padrão de nomeclatura para facilitar o desenvolvimento e entendimento de todos os membros da equipe, onde primeiro dizemos o tipo e em seguida o que vai ser feito (tipo/descricao), exemplo:

```bash
feature/fluxos-de-autenticacao
```

### Tipos de branchs:

| TIPO | DESCRIÇÃO | EXEMPLO |
| --- | --- | --- |
| feature | Nova Funcionalidade | `feature/adicionar-login` |
| fix | Correção de bug | `fix/erro-carregamento-home` |
| hotfix | Correção urgente em produção | `hotfix/corrigir-token-expirado` |
| refactor | Reorganização/melhoria sem mudar o fluxo | `refactor/limpar-codigo-header` |
| docs | Alterações na documentação | `docs/atualizar-readme` |
| test | Adição ou modificação de testes | `test/adicionar-testes-login` |
| chore | Tarefas gerais sem impactos no app | `chore/modificacao-de-dependencias` |

### Commits

Os commits acontecem quando enviamos o nosso código local para o repositório online no github. Quando resolvemos uma issue e realizamos um commit estamos fazendo um PR, que nada mais que uma solicitação ao organizador para aceitar nosso código.

Os commits também possuem padronização, com objetivo igual ao das branchs - facilitar o entendimento de todos os membros da equipe.

| TIPO | DESCRIÇÃO | EXEMPLO DE COMMIT |
| --- | --- | --- |
| feature | Nova Funcionalidade | `feat: criar tela de cadastro` |
| fix | Correção de bug | `fix: corrigir erro ao salvar usuário` |
| hotfix | Correção urgente em produção | `hotfix: alterando token do Cloud Firestore` |
| refactor | Reorganização/melhoria sem mudar o fluxo | `refactor: simplificar lógica do botão de login` |
| docs | Alterações na documentação | `docs: atualizar seção de instalação no README` |
| test | Adição ou modificação de testes | `test: adicionar teste para função de login` |
| chore | Tarefas gerais, sem impacto no app | `chore: atualizar dependências do projeto` |

# 🛠️ Colocando em prática

### 1. Confira em qual branch você está

```bash
git checkout
```

![image.png](https://github.com/user-attachments/assets/8dbce3bb-25c4-4904-a3a6-62cd6a930cee)

Verifique as branchs existentes:

```bash
git branch //para branchs locais
git branch -r //para branchs remotas
git branch -a //para todas as branchs
```

### 2. Vá para a branch desejada ou crie uma nova

Indo para uma branch existente:

```bash
git checkout <nome da branch>
```

![image.png](https://github.com/user-attachments/assets/97b05311-0fa5-4933-a9ca-175ef71eb1d8)

Criando uma e mude para uma nova branch:

```bash
git checkout -b <tipo/descricao-da-branch>
```

![image.png](https://github.com/user-attachments/assets/411d15b4-3523-4a74-814a-4f82fbf8bbf7)

### 3. Realize os commits

Cheque se a branch é a correta, em seguida realize o commit:

```bash
git checkout //validar branch atual
git add . //adiciona todos os arquivos editados/criados ao commit
git commit -m "tipo: descrição no imperativo"
```

Se for o primeiro commit, utilize `push -u` para enviar os arquivos ao repositório remoto

```bash
git push -u origin <tipo/descricao-da-branch>
```