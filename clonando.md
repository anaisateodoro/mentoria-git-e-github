📥 Clonando um repositório

Para copiar (clonar) um repositório remoto para o seu computador, use o comando:

```git 
git clone URL
```
Exemplo: 
```git 
git clone https://github.com/anaisateodoro/dashboard-spotify.git
```
✅ Isso cria uma cópia local completa do repositório.

🔎 Visualizando repositórios remotos

Após clonar ou trabalhar em um repositório, você pode listar os remotos configurados:


```git 
git remote
```
Esse comando mostra apenas os nomes dos remotos.
Para ver mais detalhes (como as URLs), use:

```git 
git remote -v
```
👉 O -v vem de verbose (detalhado).

🌐 Remote padrão: origin
Quando você clona um repositório, o Git automaticamente cria um remoto chamado:

```git 
origin
```
Esse nome é apenas um padrão — você pode alterá-lo ou adicionar outros remotos.

➕ Adicionando um novo remoto
Para adicionar um novo repositório remoto, use:

```git 
git remote add NOME URL
```
Exemplo:

```git 
git remote add womakescode https://github.com/repo/womakerscode
```
✅ Aqui você criou um remoto chamado womakescode.
💡 Dar nomes claros aos remotos ajuda muito na organização e na hora de fazer integrações (merge/pull/push).

🧠 Exemplo prático
1. Clonando um repositório
Você quer criar uma cópia local de um repositório:

```git
git clone /home/repl/womakescode
```
2. Renomeando ou adicionando um remoto
Depois de clonar, você decide adicionar um novo nome para facilitar a identificação:

```git
git remote add back-up /home/repl/womakerscode
```
✅ Agora você tem um remoto chamado back-up.

💡 Resumo
git clone → copia um repositório para sua máquina
git remote → lista os remotos
git remote -v → mostra detalhes dos remotos
git remote add → adiciona um novo remoto
origin → nome padrão criado automaticamente