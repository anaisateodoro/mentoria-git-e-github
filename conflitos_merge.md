# ⚠️ Resolvendo conflitos de merge

Conflitos de merge acontecem quando duas branches alteram a mesma parte de um arquivo, e o Git não consegue decidir automaticamente qual versão manter.
💡 Dica: editar arquivos pelo terminal
Você pode usar o nano para editar arquivos diretamente no terminal:

```git 
nano readme.md
```
Comandos úteis no nano:

Salvar Ctrl + O (letra o) → depois enter
Sair: Ctrl + x

🔀 Fazendo merge de branches
O comando para mesclar uma branch em outra é:
```git 
git merge nome-da-branch
```
✅ Boa prática
Para reduzir conflitos de merge, evite:

- Editar o mesmo arquivo
- Na mesma parte do código
- Em branches diferentes ao mesmo tempo

🧠 Exemplo prático com conflito

Cenário:
Você está na branch main e quer trazer as alterações da branch documentation.

1) Faça o merge da branch documantation na sua branch atual, main.

```git 
git merge documentation
```

Resultado com conflito:

```git 
$ git merge documentation
Auto-merging task_list.txt
CONFLICT (content): Merge conflict in task_list.txt
Automatic merge failed; fix conflicts and then commit the result.
$ 
```
👉 O Git informa que houve um conflito e precisa de intervenção manual.


🛠️ Resolvendo o conflito

Abra o arquivo com conflito (ex: task_list.txt ou README.md)
Você verá algo assim:

```git 
<<<<<<< HEAD
Sua versão (branch atual)
=======
Versão da outra branch
>>>>>>> documentation

```
Edite o arquivo:

Escolha uma das versões ou combine as duas
Remova os marcadores (<<<<<<, =======, >>>>>>>)

✅ Finalizando o merge
Depois de resolver o conflito:
```git 
git add README.md
git commit -m "Resolvendo conflito no README.md"
```
🔄 Tentando o merge novamente
Após resolver tudo, se necessário:

```git 
git add README.md
git merge documentation
```
Possível resultado:
```git 
Already up to date.
```
✅ Isso significa que não há mais nada para mesclar.

📌 Resumo

git merge → junta branches
Conflitos acontecem quando há alterações no mesmo trecho
Resolva manualmente editando os arquivos
Use git add + git commit para finalizar