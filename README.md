🧩 Aula Prática --- Git Completo e Avançado 
========================================================

🎯 Objetivo Geral
-----------------

Este material tem como finalidade apresentar, de forma expandida e prática, o funcionamento completo do **Git**, desde conceitos fundamentais até operações avançadas envolvendo versionamento distribuído, integração com plataformas remotas e estratégias colaborativas. O foco é explicar os comandos e as situações reais de uso, aplicando uma linguagem acessível e contextualizada a exemplos do cotidiano de desenvolvedores, equipes de TI e profissionais que dependem da rastreabilidade e integridade de código.

🧱 1. Introdução ao Controle de Versão
--------------------------------------

O controle de versão é um sistema que registra as alterações feitas em arquivos ao longo do tempo, permitindo que versões anteriores possam ser restauradas, comparadas e auditadas. No contexto prático, o Git se destaca como a ferramenta mais eficiente para gerenciar projetos de software, facilitando tanto o trabalho individual quanto o colaborativo. Ele reduz conflitos, permite múltiplas linhas de desenvolvimento simultâneas e garante segurança contra perdas acidentais. Em ambientes reais, como equipes de desenvolvimento de aplicativos, o Git permite que múltiplos programadores modifiquem o mesmo código sem sobreposição de dados.

```
# Situação real: Um desenvolvedor precisa testar novas funcionalidades sem afetar o código principal.
git checkout -b nova-funcionalidade

```

⚙️ 2. Instalação e Configuração Inicial
---------------------------------------

Antes de utilizar o Git, é necessário instalá-lo e realizar a configuração inicial, definindo identidade do usuário e preferências do ambiente. Essas configurações são cruciais para manter a rastreabilidade das contribuições. Um cenário comum é quando empresas trabalham com múltiplos colaboradores e precisam identificar com clareza quem realizou cada commit. Definir corretamente nome e e-mail evita problemas em auditorias internas e facilita a integração com plataformas como GitHub e GitLab.

```
git config --global user.name "Guilherme Oliveira"
git config --global user.email "guilherme@empresa.com"
git config --global core.editor "code --wait"

```

📁 3. Criação de Repositórios Locais
------------------------------------

A criação de um repositório local é o ponto de partida para o versionamento. Um repositório atua como um cofre digital onde todas as alterações, versões e metadados são armazenados. Em contextos reais, um analista de dados pode criar um repositório local para armazenar scripts de análise, enquanto um engenheiro de software usa o mesmo conceito para manter controle sobre o desenvolvimento de um sistema de automação. Esse processo assegura que cada etapa de trabalho seja documentada e reproduzível.

```
mkdir projeto-analise
cd projeto-analise
git init

```

➕ 4. Adicionando Arquivos ao Controle
-------------------------------------

Depois de criar o repositório, os arquivos precisam ser adicionados ao controle de versão por meio do comando `git add`. Isso move os arquivos para uma área chamada *staging area*, onde aguardam confirmação para serem gravados definitivamente. Em um cenário prático, imagine uma equipe de desenvolvimento criando um sistema bancário; os arquivos de autenticação e criptografia precisam ser testados separadamente antes de integrarem o código principal. Assim, o `git add` permite preparar apenas os arquivos prontos para validação.

```
echo "Criptografia de autenticação" > auth.py
git add auth.py
git status

```

💾 5. Realizando Commits e Versionando Alterações
-------------------------------------------------

O commit é o ponto central do Git. Ele cria um marco na linha do tempo do projeto, salvando o estado atual dos arquivos. Cada commit deve conter uma mensagem clara que descreva o que foi alterado e por quê. Isso se torna essencial em contextos complexos como manutenção de sistemas hospitalares, onde erros em versões antigas precisam ser rastreados rapidamente. Uma política de mensagens bem estruturada aumenta a eficiência e reduz falhas de comunicação em equipes distribuídas.

```
git commit -m "Implementa verificação dupla de login no módulo de segurança"

```

📜 6. Verificando Histórico de Alterações
-----------------------------------------

O histórico do Git permite analisar o progresso de um projeto e reverter versões específicas quando necessário. Situações do mundo real incluem empresas que precisam reverter uma atualização defeituosa em produção ou equipes de pesquisa que precisam restaurar scripts científicos após alterações incorretas. O Git torna essas operações rápidas e seguras, garantindo que nenhum dado essencial seja perdido.

```
git log --oneline --graph --decorate

```

🌿 7. Trabalhando com Branches
------------------------------

As *branches* permitem o desenvolvimento paralelo sem interferir no código principal. Essa funcionalidade é amplamente usada em empresas de tecnologia, onde times diferentes trabalham simultaneamente em novas funcionalidades, correções e testes. Em um projeto de e-commerce, por exemplo, pode haver uma branch para o sistema de pagamento, outra para o sistema de recomendação de produtos e outra para o front-end, todas coexistindo de forma isolada e organizada.

```
git branch pagamento

```

🔄 8. Alternando Entre Branches
-------------------------------

O comando `git switch` ou `git checkout` permite alternar entre ramificações do projeto. Isso é útil quando um desenvolvedor precisa migrar rapidamente entre tarefas distintas, como corrigir um bug enquanto trabalha em uma nova feature. Um cenário real ocorre em empresas de manutenção de software industrial, nas quais engenheiros precisam alternar entre versões de firmware enquanto o sistema continua em produção.

```
git switch pagamento

```

🔗 9. Mesclando Alterações (Merge)
----------------------------------

Após finalizar o desenvolvimento em uma branch, o próximo passo é integrar as alterações ao projeto principal através do `merge`. Essa ação é comum em equipes de desenvolvimento ágil, onde o código é constantemente aprimorado e testado em paralelo. O `merge` garante que todas as atualizações aprovadas sejam incorporadas de forma controlada e rastreável, prevenindo falhas e mantendo a consistência dos dados.

```
git switch main
git merge pagamento

```

💥 10. Resolução de Conflitos
-----------------------------

Os conflitos surgem quando diferentes branches modificam o mesmo trecho de código. Resolver conflitos é uma habilidade essencial, pois garante integridade e colaboração eficiente. Em um contexto prático, isso pode ocorrer em uma equipe de desenvolvimento de aplicativos financeiros onde dois programadores alteram simultaneamente o algoritmo de cálculo de juros. O Git indica o conflito e exige intervenção manual para determinar qual código será mantido.

```
git merge interface-usuario
# conflito detectado em calculadora.py

```

🧬 11. Fazer commits em outra branch
------------------------------------

Trabalhar em múltiplas branches é essencial para separar funcionalidades ou correções de bugs. Cada branch funciona como um ambiente isolado, permitindo que alterações significativas sejam desenvolvidas sem afetar a branch principal. Por exemplo, ao desenvolver uma nova funcionalidade de login, você pode criar uma branch chamada `FeatureLogin` e fazer commits independentes do resto do projeto. Esse isolamento é crucial em equipes, evitando que erros de uma funcionalidade interfiram no restante do código.

```
echo "Nova feature de autenticação" > login.js
git add login.js
git commit -m "Adiciona script de login"

```

🔀 12. Voltar e mesclar mudanças
--------------------------------

Após desenvolver em uma branch separada, é necessário mesclar essas alterações na branch principal. O merge une os históricos, preservando todos os commits. Imagine que sua equipe de frontend adicionou um sistema de comentários em uma branch `FeatureComments`, e agora você precisa integrar isso na branch `main` para que a aplicação de teste tenha todas as funcionalidades combinadas. Mesclar corretamente evita perda de dados e garante que todos os recursos estejam sincronizados.

```
git switch main
git merge FeatureComments

```

🗑️ 13. Excluir branches locais
-------------------------------

Branches antigas ou com funcionalidades concluídas devem ser removidas para manter o repositório organizado. Antes de excluir, verifique se a branch foi completamente mesclada. Imagine que você criou uma branch temporária `FeatureTeste` para experimentar uma biblioteca externa, e agora que a funcionalidade está integrada, essa branch não tem mais utilidade. Excluir limpa o ambiente e evita confusão.

```
git branch -d FeatureTeste

```

⏪ 14. Revertendo um Commit (O Jeito Seguro)
-------------------------------------------

Ao cometer um erro, o `git revert` é a maneira segura de desfazer um commit, criando um novo commit que desfaz apenas as alterações problemáticas. Por exemplo, se um commit acidentalmente removeu funções críticas de autenticação, é possível reverter esse commit sem apagar o histórico do repositório, garantindo rastreabilidade e segurança.

```
git log --oneline
git revert 3f2a1c4

```

♻️ 15. Atalho para Criar e Mudar de Branch
------------------------------------------

Criar e alternar para uma nova branch pode ser feito em um único comando usando `git switch -c`. Isso simplifica o fluxo de trabalho, especialmente quando várias branches temporárias são necessárias em paralelo, como testar integrações de API e ajustar scripts de CI/CD simultaneamente.

```
git switch -c FeatureAPI

```

💥 16. Lidando com Conflitos de Merge
-------------------------------------

Conflitos acontecem quando duas branches alteram a mesma linha de um arquivo. Para resolver, é necessário revisar manualmente e escolher qual versão manter. Imagine que dois desenvolvedores alteraram simultaneamente o arquivo `config.js`, um ajustando a URL da API e outro adicionando parâmetros de autenticação. Resolver o conflito de forma precisa é essencial para que o sistema funcione corretamente.

```
# Arquivo em conflito
<<<<<< HEAD
url: '[https://api.local](https://api.local)'
=======
url: '[https://api.prod](https://api.prod)'
>>>>>>> FeatureAPI

```

🧠 17. Visualizar informações úteis
-----------------------------------

Visualizar o histórico e diferenças ajuda a entender alterações recentes e investigar bugs. Por exemplo, em um projeto grande de ecommerce, verificar `git log --graph` pode revelar exatamente quando uma função de pagamento foi alterada, facilitando a auditoria e manutenção do código.

```
git status
git log --oneline --graph --decorate
git diff
git show HEAD

```

💡 18. Exemplo de fluxo completo
--------------------------------

Um fluxo completo demonstra boas práticas de versionamento. Imagine um projeto de aplicativo de delivery onde você cria uma branch `FeatureCheckout`, desenvolve scripts de pagamento, testa a integração e depois integra na `main` garantindo que todo o histórico e funcionalidades permaneçam consistentes.

```
git init
echo "Projeto Delivery" > readme.txt
git add .
git commit -m "Primeiro commit"
git branch FeatureCheckout
git switch FeatureCheckout
echo "Script de pagamento" >> checkout.js
git add .
git commit -m "Adiciona feature checkout"
git switch main
git merge FeatureCheckout
git log --oneline --graph

```

🌎 19. `git clone` (Conexão Remota)
-----------------------------------

Clonar um repositório remoto permite trabalhar localmente em projetos existentes. Por exemplo, ao colaborar em uma plataforma de análise de dados, clonar o repositório garante que você tenha todos os scripts, configurações e histórico sem depender do acesso direto ao servidor.

```
git clone [https://github.com/usuario/analise-dados.git](https://github.com/usuario/analise-dados.git)

```

🔗 20. `git remote` (Conexão Remota)
------------------------------------

Gerenciar conexões remotas permite sincronizar seu repositório local com o GitHub ou GitLab. Por exemplo, ao conectar seu repositório local de um sistema de estoque, você pode garantir que alterações no servidor e local estejam alinhadas, evitando divergências entre ambientes.

```
git remote add origin [https://github.com/usuario/estoque.git](https://github.com/usuario/estoque.git)
git remote -v

```

🧱 21. `git fetch` (Conexão Remota)
-----------------------------------

O comando `git fetch` permite atualizar o repositório local com as informações do remoto sem mesclar automaticamente. Isso é essencial para projetos colaborativos onde múltiplos desenvolvedores estão fazendo commits simultâneos.

> **Situação-problema:** Um colega adicionou autenticação OAuth e tokens expirados. Usando `fetch`, você analisa primeiro:

```
git fetch
git log origin/main --oneline

```

⬇️ 22. `git pull` (Conexão Remota)
----------------------------------

`git pull` combina `fetch` e `merge`, atualizando sua branch com as mudanças do repositório remoto. É útil quando você precisa manter sua branch sincronizada antes de adicionar novas funcionalidades, evitando conflitos complexos.

> **Situação-problema:** Você está implementando um sistema de reserva de salas e outro desenvolvedor já atualizou a lógica de horário. Antes de continuar, `git pull` garante que sua branch reflita a última versão.

```
git pull origin main

```

⬆️ 23. `git push` (Conexão Remota)
----------------------------------

`git push` envia suas alterações locais para o repositório remoto. Este comando é crucial para compartilhar código em equipe e manter o projeto atualizado. Sempre verifique se sua branch está sincronizada para evitar erros de push rejeitado.

> **Situação-problema:** Você corrigiu bugs críticos em feature de pagamento online. Ao empurrar as alterações:

```
git push -u origin payment-feature

```

📦 24. `git stash` (Fluxo Avançado)
-----------------------------------

`git stash` salva temporariamente mudanças não commitadas. Essencial quando você precisa trocar de branch rapidamente sem perder progresso.

> **Situação-problema:** Você começou a refatorar código de checkout mas precisa corrigir bug de carrinho. Usando `stash`:

```
git stash save "Refatoração checkout"
git switch hotfix-cart

```

✍️ 25. `git commit --amend` (Fluxo Avançado)
--------------------------------------------

Permite corrigir o último commit. Útil em casos de commits com mensagens incorretas ou arquivos esquecidos, mantendo histórico limpo.

> **Situação-problema:** Você adicionou arquivos de configuração de banco e esqueceu de incluir README. `Amend` permite ajustar sem criar commit extra.

```
git commit --amend -m "Mensagem corrigida"
# Para adicionar arquivos esquecidos:
git add README.md
git commit --amend

```

↩️ 26. `git reset` (Manipulação de Histórico)
---------------------------------------------

`git reset` altera o estado do repositório em diferentes níveis: soft, mixed e hard. Essencial quando commits precisam ser removidos ou modificados.

> **Situação-problema:** Commit de testes automatizados falhou. Usando `soft reset`, você mantém mudanças no staging:

```
git reset --soft HEAD~1

```

❌ 27. `git rm` (Fluxo Avançado)
-------------------------------

Remove arquivos do versionamento ou do disco. Fundamental para evitar que arquivos temporários sejam versionados.

> **Situação-problema:** Um arquivo de logs de servidor foi commitado acidentalmente. Com `--cached`, você remove do Git sem apagar do disco.

```
git rm --cached server.log

```

🏗️ 28. `git rebase` (Manipulação de Histórico)
-----------------------------------------------

`git rebase` reorganiza commits de uma branch em cima de outra, mantendo histórico linear. Ideal para integrar funcionalidades sem criar merges desnecessários.

> **Situação-problema:** Você desenvolveu checkout e a `main` recebeu updates de UI. `Rebase` integra mudanças linearmente:

```
git switch checkout-feature
git rebase main

```

🔖 29. `git tag` (Fluxo Avançado)
---------------------------------

`git tag` cria marcadores em commits, normalmente usado para lançamentos de versões. Facilita rollback e referência futura.

> **Situação-problema:** Após finalizar módulo de pagamentos, você marca commit como versão estável.

```
git tag -a v1.1 -m "Versão 1.1 com checkout final"
git push origin v1.1

```

🕵️ 30. `git blame` (Diagnóstico)
---------------------------------

`git blame` identifica autor e commit de cada linha, essencial para diagnóstico de bugs complexos.

> **Situação-problema:** Uma linha no script de cálculo de descontos causa erro de lógica. Com `blame`, você encontra rapidamente o responsável e o commit.

```
git blame checkout.js

```

📜 31. `git reflog` (Manipulação de Histórico)
----------------------------------------------

`git reflog` registra histórico de movimentos do HEAD, permitindo recuperação de commits perdidos.

> **Situação-problema:** Você fez `reset --hard` acidentalmente e precisa recuperar commit que implementava regras fiscais.

```
git reflog
git checkout HEAD@{2}

```

🍒 32. `git cherry-pick` (Manipulação de Histórico)
---------------------------------------------------

`git cherry-pick` aplica commits específicos de outra branch na branch atual, útil quando apenas certas alterações precisam ser integradas.

> **Situação-problema:** Apenas a correção de cálculo de frete de uma branch de teste precisa ser aplicada na `main` sem incluir funcionalidades experimentais.

```
git cherry-pick 3c5fd31

```
