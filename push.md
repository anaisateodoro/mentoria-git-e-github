# 🚀 Push (enviando alterações para o remoto)
O comando git push é usado para enviar suas alterações locais para um repositório remoto.

✅ Antes de fazer push
💡 Sempre salve suas alterações localmente antes:

```git 
git add .
git commit -m "Minhas alterações"
```
👉 O push só envia commits já realizados

📤 Enviando alterações para o remoto
Estrutura do comando:
```git 
git push NOME_DO_REMOTO BRANCH_LOCAL
```
🌐 Exemplo com origin e main

```git 
git push origin main
```
✅ Isso envia as alterações da sua branch main local para o repositório remoto origin.

⚠️ Atenção: ordem correta
Evite fazer push antes de atualizar seu repositório local.
❌ Não recomendado:
```git 
git push origin main
```
(se seu repositório estiver desatualizado)
👉 Isso pode gerar conflitos ou rejeição do push.

✅ Fluxo recomendado
```git 
git pull origin main
git push origin main
```
✅ Primeiro você atualiza
✅ Depois envia suas alterações

🧠 O que o git push faz
✅ Ele:

- Envia commits locais para o remoto
- Atualiza a branch remota

❌ Ele não:

- Cria commits automaticamente
- Resolve conflitos sozinho

📌 Resumo

git push → envia alterações para o remoto
Sempre faça commit antes
Use git pull antes para evitar conflitos
Exemplo comum:

```git 
git push origin main
```

