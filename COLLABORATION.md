# Guia de Colaboração e Fluxo de Trabalho do Stitch

Este documento orienta os desenvolvedores e designers sobre como colaborar no projeto FutGrind usando o Google Stitch e o Git, mantendo o repositório organizado e evitando conflitos de código.

---

## 1. Regras de Estrutura do Repositório

Para manter o projeto organizado, siga rigorosamente a estrutura de diretórios:

*   Telas em HTML ou Markdown (telas de especificação) devem ficar obrigatoriamente na pasta /screens.
*   Imagens, mockups e capturas de tela devem ficar na pasta /assets.
*   O arquivo DESIGN.md na raiz serve como a definição de cores e estilos para a inteligência artificial do Stitch. Não o altere sem alinhamento prévio com o time.
*   Nenhum emoji deve ser inserido nos arquivos do projeto. Utilize apenas ícones vetoriais/SVG.

---

## 2. Como Editar e Testar as Telas do Stitch Localmente

Você pode editar os arquivos HTML das telas diretamente em seu editor de código (como o VS Code) e abri-los no navegador para testar o comportamento.

### Pré-requisitos
Para enviar suas alterações de volta ao Stitch do dono do projeto, você precisará da ferramenta de linha de comando do Stitch:
1. Instale o Node.js em sua máquina.
2. Certifique-se de ter sua chave de acesso (Stitch API Key) fornecida pelo administrador do projeto.

### Enviando a tela alterada para o Stitch
Após fazer as alterações locais no arquivo HTML da tela, utilize a CLI do Stitch para fazer o upload:

$env:STITCH_API_KEY="SUA_CHAVE_API_AQUI"
npx -y @_davideast/stitch-mcp@latest upload -p ID_DO_PROJETO -f "screens/Nome_Do_Arquivo.html" --title "Titulo da Tela no Stitch"

Nota: Substitua ID_DO_PROJETO pelo identificador do projeto do dono (ex: 2141316630084702613) e Nome_Do_Arquivo pelo nome do arquivo na pasta /screens.

---

## 3. Como o Dono do Projeto Deve Importar e Validar

Quando você enviar novas alterações para o repositório ou fazer o upload de uma tela modificada:
1. O upload via CLI criará uma nova versão da tela no canvas do Stitch do dono do projeto.
2. O dono do projeto deve organizar a nova tela na posição correta do canvas.
3. Após validar que as alterações estão corretas, o dono do projeto deve apagar a versão antiga/obsoleta da tela no painel do Stitch para evitar duplicatas e confusão visual.

---

## 4. Fluxo de Trabalho do Git (Evitando Conflitos)

Para evitar que duas pessoas alterem o mesmo arquivo ao mesmo tempo e sobrescrevam o trabalho uma da outra, utilize o seguinte fluxo de trabalho:

### Passo 1: Antes de começar, atualize seu código local
Sempre puxe as alterações mais recentes da branch principal (main) antes de editar qualquer arquivo:

git checkout main
git pull origin main

### Passo 2: Crie uma branch para o seu desenvolvimento
Nunca edite diretamente na branch main. Crie uma branch com o nome da funcionalidade que você está criando/ajustando:

git checkout -b feature/nome-da-alteracao

### Passo 3: Faça suas alterações locais e comite
Edite os arquivos nas pastas /screens ou /assets, depois registre as alterações:

git add .
git commit -m "Descricao clara da alteracao realizada"

### Passo 4: Envie sua branch para o GitHub e abra um Pull Request (PR)
Envie sua branch para o repositório remoto:

git push origin feature/nome-da-alteracao

Vá até a página do repositório no GitHub e abra um Pull Request da sua branch para a main. Peça para o dono do projeto revisar e aprovar as mudanças.

---

## 5. Como Resolver Conflitos no GitHub

Se você e outro desenvolvedor alterarem o mesmo arquivo e a mesma linha simultaneamente, o GitHub impedirá a mesclagem automática e exibirá um aviso de conflito.

### Como resolver localmente:
1. No seu terminal, volte para a main e puxe as últimas alterações que foram aprovadas:
   git checkout main
   git pull origin main
2. Volte para a sua branch de desenvolvimento e tente mesclar a main atualizada nela:
   git checkout feature/nome-da-alteracao
   git merge main
3. O Git indicará quais arquivos estão em conflito. Abra esses arquivos no seu editor de código (como o VS Code).
4. No arquivo em conflito, você verá marcações parecidas com esta:
   <<<<<<< HEAD
   Seu código local que você acabou de escrever
   =======
   Código que já está na branch main no GitHub
   >>>>>>> main
5. Decida qual dos códigos é o correto (ou combine ambos). Apague as linhas de marcação (<<<<<<<, =======, >>>>>>>).
6. Salve o arquivo, adicione e faça o commit da resolução:
   git add .
   git commit -m "Resolvendo conflitos de merge com a main"
7. Envie novamente para o GitHub:
   git push origin feature/nome-da-alteracao
8. O Pull Request no GitHub agora estará liberado para ser aprovado e mesclado sem conflitos.
