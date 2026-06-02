🔄 Pull (atualizando do remoto)
O comando git pull é usado para sincronizar seu repositório local com o remoto.
👉 Ele combina dois comandos:

- git fetch (baixar atualizações)
- git merge (mesclar atualizações)

📥 Fazendo pull do remoto origin
Para atualizar sua branch atual com o remoto padrão (origin):

```git 
git pull origin
```
✅ Isso traz as mudanças da branch padrão (geralmente main) e já faz o merge automaticamente.

🌿 Fazendo pull de uma branch específica
Se quiser puxar alterações de uma branch específica, como dev:

```git 
git pull origin dev
```
👉 Mesmo assim, o merge será feito na branch em que você está no momento.

⚠️ Importante

O git pull sempre mescla na branch atual
Certifique-se de estar na branch correta antes de executar

Exemplo:

```git 
git branch
```

💡 Boa prática
Antes de fazer um pull:
✅ Salve suas alterações locais (commit ou stash)

```git 
git add .
git commit -m "Minhas alterações"
```
👉 Isso evita conflitos ou perda de trabalho.

🧠 Fluxo comum

```git 
git pull origin main
```
✅ Atualiza sua branch atual com as últimas mudanças da main

📌 Resumo

- git pull = fetch + merge
- Atualiza seu repositório automaticamente
- Pode gerar conflitos se houver mudanças locais
- Sempre verifique em qual branch você está