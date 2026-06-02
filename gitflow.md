# 📌 GitFlow — Resumo

O **GitFlow** é um modelo de workflow para Git que fornece uma estrutura organizada para o desenvolvimento de software em equipe.  
Ele foi criado e popularizado por **Vincent Driessen** e é amplamente utilizado em projetos com versionamento semântico e ciclos de release planejados. 【1-12d4a6】【2-31f669】

## 🎯 Objetivo

O GitFlow define regras claras para:
- Organização do código
- Desenvolvimento paralelo
- Controle de versões
- Preparação e lançamento de releases 【2-31f669】

---

## 🌳 Estrutura de Branches

O modelo é baseado em duas branches principais e três tipos de branches de suporte.

### 🔒 Branches Principais

- **main (ou master)**  
  Contém o código em produção, sempre estável e versionado. 【3-70658a】  

- **develop**  
  Branch de integração contínua, onde as funcionalidades são consolidadas para a próxima versão. 【3-70658a】  

---

### 🚀 Branches de Suporte

- **feature/\***  
  - Usadas para desenvolver novas funcionalidades  
  - Criadas a partir da `develop`  
  - Após concluídas, retornam para `develop` 【3-70658a】  

- **release/\***  
  - Preparação para novas versões  
  - Permitem ajustes finais e testes  
  - São integradas em `main` e `develop` 【3-70658a】  

- **hotfix/\***  
  - Correções urgentes em produção  
  - Criadas a partir da `main`  
  - Mescladas em `main` e `develop` 【3-70658a】  

---

## ✅ Vantagens

- Estrutura clara e padronizada  
- Permite desenvolvimento paralelo  
- Facilita o gerenciamento de releases  
- Suporte a múltiplas versões em produção 【4-00e0da】  

---

## ⚠️ Desvantagens

- Pode ser complexo para equipes pequenas  
- Exige disciplina no uso das branches  
- Menos adequado para integração contínua moderna (CI/CD) 【4-00e0da】  

---

## 📎 Conclusão

O GitFlow é ideal para projetos com:
- Releases planejados
- Equipes maiores
- Necessidade de controle rigoroso de versões

Apesar de sua robustez, pode não ser a melhor escolha para fluxos modernos mais simples e contínuos.