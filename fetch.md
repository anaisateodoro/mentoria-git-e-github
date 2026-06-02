# 📥 Fetch (buscando atualizações do remoto)

O comando git fetch é usado para baixar as atualizações de um repositório remoto, sem alterar seus arquivos locais automaticamente.

🔄 Buscando do remoto origin
Para buscar atualizações do remoto padrão (origin):
```git 
git fetch origin 
```
✅ Isso baixa todas as atualizações das branches remotas
❗ Mas não faz merge automaticamente

🌿 Buscando uma branch específica
Se quiser buscar apenas a branch main do remoto origin:
```git 
git fetch origin main
```

Exemplo de retorno:
```git 
From https://github.com/womakerscode/project 
* branch                
main     -> FETCH_HEAD
```
👉 O FETCH_HEAD representa os dados que acabaram de ser baixados.

⚠️ O que o git fetch faz (e o que NÃO faz)
✅ O que ele faz:

- Baixa commits do repositório remoto
- Atualiza referências locais das branches remotas
- Pode trazer novas branches remotas

❌ O que ele NÃO faz:

- Não altera seus arquivos locais
- Não faz merge automaticamente

🔀 Aplicando as mudanças (merge)
Depois de usar o fetch, você precisa fazer o merge manualmente:

```git 
git merge origin

```
👉 Isso mescla a branch padrão do remoto (main, na maioria dos casos) com a sua branch atual.

🧠 Fluxo comum
```git 
git fetch origin
git merge origin/main

```

✅ Esse fluxo é útil quando você quer:

Revisar as mudanças antes de aplicar
Ter mais controle do que está sendo integrado

📌 Resumo

git fetch → baixa atualizações do remoto
Não altera seu código automaticamente
Use git merge depois para aplicar as mudanças
Mais seguro que git pull (pois dá mais controle)