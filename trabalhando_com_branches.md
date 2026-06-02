# 🌿 Trabalhando com branches

Branches permitem que você trabalhe em diferentes versões do seu projeto sem afetar a principal.

🔎 Ver todas as branches

```git 
git branch
```
✅ Lista todas as branches locais
👉 A branch atual aparece com *

🔄 Trocar de branch
Para mudar para uma branch existente:

```git 
git switch hotfix 
```

➕ Criar e trocar para uma nova branch
```git 
git switch -c hotfix 
```
✅ Cria a branch hotfix e já muda para ela

🔍 Comparar branches
Para ver as diferenças entre duas branches:

```git 
git diff main hotfix 
```
👉 Mostra o que mudou entre main e hotfix

✏️ Renomear uma branch
Rename a branch
```git 
git branch -m hotfix bugfix 
```
✅ Renomeia a branch de hotfix para bugfix

🗑️ Deletar uma branch
Delete a branch
```git 
git branch -d hotfix
```
✅ Remove a branch local hotfix

#  Fazendo merge de branches

Estando na branch main, para trazer alterações da ai-assistant:


```git 
git merge ai-assistant 
```

⚠️ Observação importante
O comando merge sempre aplica as mudanças na branch atual.
👉 Por isso, primeiro garanta que você está na branch correta:

```git 
git branch
```
🧠 Sobre este formato
```git 
git merge ai-assistant main 
```
❗ Esse formato não é o mais comum no dia a dia.
O fluxo recomendado é:

Ir para a branch de destino
Fazer o merge da branch de origem

⚠️ Conflitos de merge
Conflitos podem acontecer quando duas branches alteram a mesma parte de um arquivo.
👉 Nesse caso, você precisará resolver manualmente (como visto no guia de conflitos).

🔄 Sincronizando com o repositório remoto
📥 Buscar atualizações

```git 
git fetch origin 
```

🔄 Atualizar com merge automático

```git 
git pull origin 
```
🚀 Enviar alterações
```git 
git push origin documentation  
```
✅ Envia a branch documentation para o remoto

📌 Resumo

git branch → lista branches
git switch → troca de branch
git switch -c → cria e troca
git diff → compara branches
git merge → junta branches
git fetch / pull / push → sincronização com remoto