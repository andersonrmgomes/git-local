🧩 Aula Prática -- Git Completo (Do Local ao Avançado)
=====================================================

🎯 Objetivo
-----------

Aprender a utilizar o **Git** localmente e remotamente, desde versionar projetos, criar commits e branches, até manipular o histórico e conectar com repositórios (como o GitHub).

🧱 1. Configuração inicial
--------------------------

Esses comandos configuram o nome e o e-mail do usuário (necessário para registrar os commits).

```
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"
git config --global core.editor "code --wait"   # Define o VS Code como editor padrão (opcional)
git config --list                                # Verifica as configurações atuais

```

📂 2. Criar e iniciar um repositório
------------------------------------

```
mkdir meu_projeto
cd meu_projeto
git init

```

> O comando `git init` cria um repositório local, gerando a pasta oculta `.git`.

🏷️ 3. Alterar a branch padrão de `master` para `main`
------------------------------------------------------

Por padrão, o Git pode criar a branch inicial como master.  

Para padronizar e seguir boas práticas, altere para main:

```
git branch -m master main

```

Se quiser definir **main** como padrão para novos repositórios:

```
git config --global init.defaultBranch main

```

📄 4. Criar arquivos e verificar status
---------------------------------------

```
echo "Meu primeiro arquivo" > readme.txt
git status

```

> `git status` mostra arquivos novos, modificados ou prontos para commit.

🧺 5. Adicionar arquivos à área de staging
------------------------------------------

```
git add readme.txt       # adiciona um arquivo específico
git add .                # adiciona todos os arquivos do diretório
git status

```

> A área de staging é onde os arquivos ficam "preparados" antes do commit.

💾 6. Fazer o primeiro commit
-----------------------------

```
git commit -m "Primeiro commit - adiciona readme.txt"

```

> Um commit é o "salvamento" oficial no histórico do repositório.

🔍 7. Ver histórico e detalhes
------------------------------

```
git log
git log --oneline
git show

```

> Use `--oneline` para visualizar um resumo simplificado.

✏️ 8. Editar arquivos e registrar mudanças
------------------------------------------

```
echo "Adicionando nova linha" >> readme.txt
git status
git diff
git add readme.txt
git commit -m "Atualiza readme.txt com nova linha"

```

> `git diff` mostra as diferenças entre a versão atual e a anterior.

♻️ 9. Desfazer mudanças
-----------------------

```
git restore readme.txt              # descarta mudanças não adicionadas
git restore --staged readme.txt     # remove da área de staging

```

> Ideal para corrigir erros antes de um commit.

🌿 10. Criar e alternar entre branches
--------------------------------------

```
git branch                         # lista branches
git branch nova_funcionalidade     # cria nova branch
git switch nova_funcionalidade     # muda para ela

```

> Cada branch é uma linha independente de desenvolvimento.

🧬 11. Fazer commits em outra branch
------------------------------------

```
echo "Nova feature" > feature.txt
git add feature.txt
git commit -m "Adiciona nova feature"

```

🔀 12. Voltar e mesclar mudanças
--------------------------------

```
git switch main
git merge nova_funcionalidade

```

> Junta as alterações da branch `nova_funcionalidade` na `main`.

🗑️ 13. Excluir branches locais
-------------------------------

```
git branch -d nova_funcionalidade

```

⏪ 14. Revertendo um Commit (O Jeito Seguro)
-------------------------------------------

Se você fez um commit e percebeu que ele estava errado, mas *não quer apagar o histórico* (especialmente se já o compartilhou), você pode "reverter" o commit.

```
git log --oneline
# 0a1b2c3 (HEAD -> main) Adiciona feature ruim
# c4d5e6f Atualiza readme
# f7g8h9i Primeiro commit

git revert 0a1b2c3

```

> O `git revert` criará um **novo commit** que faz exatamente o *oposto* do commit que você quer reverter. O histórico é preservado (você verá o commit ruim *e* o commit de reversão), tornando-o seguro para branches compartilhadas.

♻️ 15. Atalho para Criar e Mudar de Branch
------------------------------------------

Na seção 10, você viu como criar (`git branch`) e depois mudar (`git switch`). Você pode fazer os dois passos com um único comando:

```
git switch -c minha-nova-feature

# Este comando é um atalho para:
# git branch minha-nova-feature
# git switch minha-nova-feature

```

> `switch -c` (de "create") é a forma moderna. Você também pode ver o comando mais antigo `git checkout -b minha-nova-feature`, que faz a mesma coisa.

💥 16. Lidando com Conflitos de Merge
-------------------------------------

Quando você tenta mesclar (`git merge`) e o Git encontra mudanças conflitantes no *mesmo lugar* de um arquivo em ambas as branches, o merge falha e pede sua intervenção.

```
git switch main
git merge dev
# Saída: CONFLITO (conteúdo): Conflito de merge em readme.txt

```

**Como resolver:**

1.  Abra o(s) arquivo(s) com conflito (o `git status` lhe dirá quais são).

2.  Você verá os marcadores de conflito:

    ```
    <<<<<<< HEAD
    Esta é a versão da 'main' (HEAD).
    =======
    Esta é a versão da 'dev'.
    >>>>>>> dev

    ```

3.  Edite o arquivo: apague os marcadores (`<<<<`, `====`, `>>>>`) e deixe o conteúdo final da forma que você deseja.

4.  Após resolver e salvar, marque o conflito como resolvido:

    ```
    git add readme.txt
    git commit

    ```

> O git commit (sem -m) abrirá seu editor de texto com uma mensagem de merge padrão, que você pode apenas salvar e fechar.
>
> Se ficar confuso, você pode cancelar tudo com: git merge --abort.

🧠 17. Visualizar informações úteis
-----------------------------------

```
git status
git log --oneline --graph --decorate
git diff
git show HEAD

```

> `--graph` mostra o histórico com ramificações visualmente.

💡 18. Exemplo de fluxo completo
--------------------------------

```
git init
echo "Aula prática Git local" > readme.txt
git add .
git commit -m "Primeiro commit"
git branch dev
git switch dev
echo "Nova versão em desenvolvimento" >> readme.txt
git add .
git commit -m "Atualiza versão dev"
git switch main
git merge dev
git log --oneline --graph

```

🌎 19. `git clone` (Conexão Remota)
-----------------------------------

```
git clone [https://github.com/usuario/repositorio.git](https://github.com/usuario/repositorio.git)

```

> Baixa (clona) um repositório remoto para a sua máquina local, já configurando a conexão (`remote`). É o "git init" para projetos que já existem.

🔗 20. `git remote` (Conexão Remota)
------------------------------------

```
git remote -v
git remote add origin [https://github.com/usuario/repo.git](https://github.com/usuario/repo.git)

```

> Gerencia as conexões remotas. `git remote -v` lista os remotos existentes (geralmente `origin`). `git remote add` é usado para conectar um repositório local (criado com `git init`) a um remoto.

📥 21. `git fetch` (Conexão Remota)
-----------------------------------

```
git fetch

```

> Busca todas as atualizações do repositório remoto (novas branches, novos commits), mas **não** as mescla no seu trabalho local. Permite que você veja o que mudou antes de integrar.

⬇️ 22. `git pull` (Conexão Remota)
----------------------------------

```
git pull

```

> Atualiza sua branch local com as mudanças da branch remota correspondente. É uma combinação de `git fetch` (buscar) + `git merge` (mesclar). Essencial antes de começar a trabalhar.

⬆️ 23. `git push` (Conexão Remota)
----------------------------------

```
git push
git push origin minha-branch

```

> Envia seus commits locais para o repositório remoto, compartilhando seu trabalho com a equipe. Na primeira vez, você pode precisar especificar a branch (`git push -u origin nome-da-branch`).

📦 24. `git stash` (Fluxo Avançado)
-----------------------------------

```
git stash
git stash pop
git stash list

```

> Salva temporariamente suas modificações locais (que não estão prontas para commit) em uma "pilha", limpando sua área de trabalho. Útil quando você precisa trocar de branch rapidamente. `git stash pop` reaplica as mudanças.

✍️ 25. `git commit --amend` (Fluxo Avançado)
--------------------------------------------

```
git commit --amend -m "Mensagem corrigida do último commit"

```

> Permite alterar o último commit. Você pode corrigir a mensagem ou adicionar arquivos que esqueceu (`git add arquivo_esquecido` antes de rodar).

↩️ 26. `git reset` (Manipulação de Histórico)
---------------------------------------------

```
git reset HEAD~1
git reset --soft HEAD~1
git reset --hard HEAD~1

```

> "Reseta" o estado do seu repositório. Usado com HEAD~1, ele desfaz o último commit.
>
> --soft: Mantém os arquivos modificados e na área de staging.
>
> (padrão): Mantém os arquivos modificados, mas os remove da área de staging.
>
> --hard: Descarta todas as mudanças (CUIDADO!).

❌ 27. `git rm` (Fluxo Avançado)
-------------------------------

```
git rm arquivo.txt
git rm --cached arquivo.txt

```

> Remove arquivos tanto do seu disco quanto do versionamento do Git.
>
> Use --cached para remover o arquivo apenas do Git (ex: um arquivo que foi para o .gitignore tarde demais), mas mantê-lo no seu disco.

🏗️ 28. `git rebase` (Manipulação de Histórico)
-----------------------------------------------

```
git rebase main

```

> (Quando em uma branch de feature) Reorganiza o histórico da sua branch, colocando seus commits "em cima" dos commits mais recentes da `main`. Deixa o histórico linear (sem "bolhas" de merge), mas altera o histórico (não use em branches públicas!).

🔖 29. `git tag` (Fluxo Avançado)
---------------------------------

```
git tag -a v1.0.0 -m "Lançamento da versão 1.0.0"
git push origin v1.0.0

```

> Cria uma "etiqueta" ou marcador permanente em um commit específico, geralmente usado para marcar versões de lançamento (releases).

🕵️ 30. `git blame` (Diagnóstico)
---------------------------------

```
git blame readme.txt

```

> Mostra, linha por linha, quem foi o autor da última modificação e qual commit fez essa mudança. Excelente para descobrir *por que* uma linha de código existe.

📜 31. `git reflog` (Manipulação de Histórico)
----------------------------------------------

```
git reflog

```

> Mostra um "diário" de todas as ações que alteraram o `HEAD` (troca de branch, commits, resets, etc.). É a ferramenta definitiva para recuperar commits ou branches que você acha que "perdeu" (ex: após um `git reset --hard` acidental).

🍒 32. `git cherry-pick` (Manipulação de Histórico)
---------------------------------------------------

```
git cherry-pick <hash-do-commit>

```

> Permite aplicar um commit específico de *outra* branch na sua branch atual. Útil quando você precisa apenas de *uma* correção ou feature de outra linha de desenvolvimento, sem mesclar tudo.

🎯 33. `git bisect` (Diagnóstico)
---------------------------------

```
git bisect start
git bisect good <hash-do-commit-bom>
git bisect bad <hash-do-commit-ruim>

```

> Inicia uma busca binária no histórico para encontrar *exatamente* qual commit introduziu um bug. O Git faz checkout de commits intermediários e você testa, dizendo `git bisect good` ou `git bisect bad` até isolar o culpado.

🧹 34. Ignorar arquivos com `.gitignore`
----------------------------------------

Crie um arquivo chamado `.gitignore` e adicione:

```
*.log
*.tmp
node_modules/

```

Depois:

```
git add .gitignore
git commit -m "Adiciona arquivo .gitignore"

```

🤝 35. Integrando o Git Local ao GitHub
---------------------------------------

Existem dois cenários principais para conectar seu trabalho ao GitHub.

### Cenário A: Começando de um projeto no GitHub

Este é o fluxo mais fácil. Você usa o `git clone` (como visto na seção 19) para baixar o projeto.

```
# 1. Clone o repositório
git clone [https://github.com/usuario/repositorio.git](https://github.com/usuario/repositorio.git)

# 2. Entre na pasta
cd repositorio

# 3. Faça suas mudanças, adicione e commite
echo "Nova mudança" >> readme.txt
git add .
git commit -m "Minha mudança"

# 4. Envie suas mudanças
git push

```

### Cenário B: Enviando um projeto local existente para o GitHub

Você começou um projeto com `git init` (seção 2) e agora quer salvá-lo no GitHub.

1.  **No GitHub:** Crie um novo repositório (ex: "meu-projeto-novo") e **não** o inicialize com `README` ou `.gitignore`.

2.  **No seu terminal:** Pegue a URL do repositório criado (ex: `https://github.com/usuario/meu-projeto-novo.git`).

```
# 1. Conecte seu repositório local ao remoto (como na seção 20)
git remote add origin [https://github.com/usuario/meu-projeto-novo.git](https://github.com/usuario/meu-projeto-novo.git)

# 2. (Opcional) Verifique se a branch principal é 'main' (seção 3)
git branch -M main

# 3. Envie seus commits locais para o GitHub (como na seção 23)
# O -u define o "upstream" para que futuros 'git push' funcionem sem argumentos
git push -u origin main

```

🧑‍🤝‍🧑 36. Adicionando Colaboradores no GitHub
------------------------------------------------

Para trabalhar em equipe em um repositório privado, você precisa convidar colaboradores (isso é feito na interface do GitHub, não por comandos Git).

1.  Acesse a página principal do seu repositório no GitHub.

2.  Clique na aba **"Settings"** (Configurações).

3.  Na barra lateral esquerda, clique em **"Collaborators"** (Colaboradores).

4.  Clique no botão verde **"Add people"** (Adicionar pessoas).

5.  Digite o nome de usuário, nome completo ou e-mail do GitHub da pessoa que você quer convidar.

6.  A pessoa convidada receberá um e-mail com um convite, que ela deve aceitar para ganhar acesso de escrita (`push`) ao repositório.

🌊 37. Usando o Git com Fluência (O Workflow "GitFluence")
----------------------------------------------------------

"GitFluence" (Fluência em Git) não é um comando, mas um **fluxo de trabalho (workflow)** que garante que o histórico do projeto permaneça limpo e que a colaboração seja fácil. O fluxo mais comum é o "Feature Branch Workflow".

**Objetivo:** Nunca fazer commits diretamente na branch `main`. Todo trabalho novo é feito em uma branch separada.

### Exemplo de Fluxo "GitFluence":

```
# 1. (Comece na main) e garanta que ela está atualizada
git switch main
git pull

# 2. Crie uma nova branch para sua tarefa (seção 15)
git switch -c minha-nova-feature

# 3. Trabalhe na sua feature (faça edições)
echo "login.js" > login.js
git add .
git commit -m "Adiciona lógica de login"

echo "login.css" > login.css
git add .
git commit -m "Estiliza página de login"

# 4. Quando a feature estiver pronta, atualize a 'main' novamente
# (Outra pessoa pode ter enviado código novo enquanto você trabalhava)
git switch main
git pull

# 5. Volte para sua feature e integre as mudanças da 'main'
git switch minha-nova-feature

# 5a. (Opção A: Merge) Simples e seguro.
git merge main

# 5b. (Opção B: Rebase) Mais avançado, deixa o histórico linear (seção 28).
git rebase main
# (Pode pedir para resolver conflitos, se houver)

# 6. Agora, mescle sua feature (já atualizada) de volta na 'main'
git switch main
git merge minha-nova-feature

# 7. Envie a 'main' atualizada para o GitHub
git push

# 8. Limpe a branch que já foi mesclada (seção 13)
git branch -d minha-nova-feature

```

📘 Créditos
-----------

Material criado para fins educacionais na aula prática de Git Local,  

ministrada por Anderson R. M. Gomes 🧑‍🏫

🚀 Próximos passos:  

Com os comandos desta Aula Prática Completa, você tem um conjunto robusto para versionar localmente e colaborar remotamente usando Git.
