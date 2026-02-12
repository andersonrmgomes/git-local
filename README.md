## Aula Prática — Git Local (sem GitHub)

Aprenda a usar o **Git** localmente, criar *commits*, *branches* e manipular o histórico de forma segura e profissional.

---

###  Objetivo

Saber sobre  Git e aplicá-los em um fluxo de trabalho real, com exemplos práticos e explicações.

---

### 1. Clonagem e Configuração
Colnagem um processo de copiar um repositório  do (GitHub) para o seu computador.
Etapas 

 1- Etapas:
 
Enviar o Branch para o GitHub	Digite: 

git push -u origin documentacao-colaboracao.	Envia o novo branch para o repositório GitHub.
Ver Branches	Digite:

git branch -a. Mostrando todos os branches locais e remotos.

Ver Status dos Arquivos	Digite:

git status	Verifica o que mudou no seu repositório arquivos modificados, adicionados ou não rastreados.

2- Adicione as seções sobre:
Como integrar o Git Local ao GitHub: (Comandos de clone, add, commit, push).

Ex:
```bash
git add .
```
3- Criar um commit

Crie um snapshot das alterações feitas (uma versão salva do projeto):

Ex:

```
git commit -m "mensagem explicando as alterações"
```
4- Enviar as alterações para o GitHub

Envie suas alterações locais para o repositório remoto:
Ex:

```
git push origin <nome-do-branch>
```

### 2. GitFluence
Site para ajudar pessoas em codigos Git, servindo como um assistente de linha de comandos.

Ex:

<img width="258" height="63" alt="image" src="https://github.com/user-attachments/assets/64535d9a-943d-4abc-9aab-521332c06390" />



###  2. Configuração inicial

Esses comandos Registra seu nome, e-mail e editor padrão como vscode para registrar *commits* corretamente:

```bash
git config --global user.name "Matheus"
git config --global user.email "garciadeoliveira@gmai.com"
git config --global core.editor "code --wait"
git config --list
```

 O comando `git config --list` exibe todas as configurações atuais.

---

###  2. Criar e iniciar um repositório

Crie uma pasta para o projeto e inicialize o Git:

```bash
mkdir projeto
cd projeto
git init
```

 Isso cria a pasta oculta `.git`, onde o Git armazena o histórico do repositório.

---

###  3. Alterar o nome da branch padrão

Por padrão, o Git cria a branch `master`. Vamos mudar para `main`:

```bash
git branch -m master main
git config --global init.defaultBranch main
```

 Isso define `main` como a branch padrão para todos os novos repositórios.

---

###  4. Criar arquivos e verificar status

```bash
echo "Meu primeiro arquivo" > readme.txt
git status
```

 O comando `git status` mostra arquivos novos, modificados ou prontos para *commit*.

---

###  5. Adicionar arquivos à área de staging

```bash
git add readme.txt  # Adiciona um arquivo 
git add .            # Adiciona todos os arquivos
```

 A área de *staging* é onde ficam os arquivos prontos para o próximo *commit*.

---
###  6. Fazer o primeiro commit

```bash
git commit -m "Primeiro commit - adicionar readme.txt"
```

 Cada *commit* é uma versão salva do seu projeto.

---

###  7. Ver histórico e detalhes

```bash
git log
git log --oneline
git show
```

 `git log` mostra o histórico de *commits*. Use `--oneline` para visualizar de forma resumida.

---

###  8. Editar arquivos e registrar alterações

```bash
echo "Adicionando nova linha" >> readme.txt
git status
git diff
git add readme.txt
git commit -m "Atualiza readme.txt com nova linha"
```

 `git diff` mostra o que mudou entre a versão anterior e a atual.

---

###  9. Desfazer mudanças

```bash
git restore readme.txt              # Desfaz alterações 
git restore --staged readme.txt     # Remove da área de staging
```

 Útil para corrigir erros antes de um *commit*.

---

###  10. Criar e alternar entre branches

```bash
git branch                      # Lista branches
git branch nova_funcionalidade  # Cria uma nova branch
git switch nova_funcionalidade  # Muda para ela
```

 Cada *branch* é uma linha de desenvolvimento independente.

---

###  11. Fazer commit em outra branch

```bash
echo "Nova feature" > feature.txt
git add feature.txt
git commit -m "Adicionar nova feature"
```

 Assim você testa novas ideias sem afetar o código principal.

---

###  12. Voltar e mesclar mudanças

```bash
git switch main
git merge nova_funcionalidade
```

 Junta as alterações da *branch* `nova_funcionalidade` na `main`.

---

### 🗑️ 13. Excluir branches locais

```bash
git branch -d nova_funcionalidade
```

 Limpa branches antigas já mescladas.

---

###  14. Ignorar arquivos com `.gitignore`

Crie um arquivo `.gitignore` para evitar enviar arquivos desnecessários:

```bash
echo "*.log\n*.tmp\nnode_modules/" > .gitignore
git add .gitignore
git commit -m "Adicionar arquivo .gitignore"
```

 O Git vai ignorar todos os arquivos e pastas que corresponderem a essas regras.

---

### 15. Visualizar informações úteis

```bash
git status
git diff
git show HEAD
```

---

