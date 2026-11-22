# Repositório e fluxo de trabalho
 
## Como clonar
 
```bash
git clone https://github.com/BTG70940/Veterinario-app.git
cd Veterinario-app
pip install reportlab
python src/main.py
```
 
Cada membro configura o seu nome e email (os mesmos em todos os commits):
 
```bash
git config user.name "Nome Apelido"
git config user.email "email@exemplo.com"
```
 
## Branches
 
| Branch | Para quê |
|---|---|
| `main` | Versão estável da aplicação. Nunca se faz commit diretamente nela. |
| `feature/...` | Uma funcionalidade ou user story (ex.: `feature/story-12-pagamentos`) |
| `fix/...` | Correção de um erro (ex.: `fix/unificar-tabela-donos`) |
| `docs/...` | Documentação (ex.: `docs/sphinx`) |
 
## Fluxo de trabalho
 
1. `git checkout main` e `git pull`, para começar sempre com a versão mais recente.
2. `git checkout -b feature/nome-da-tarefa`.
3. Fazer commits pequenos, cada um com uma coisa que funciona.
4. `git push -u origin feature/nome-da-tarefa`.
5. Abrir um **pull request** para a `main` (no GitHub, "Compare & pull request").
6. Outro membro rever o PR (separador *Files changed*) antes do merge.
7. Fazer **merge** e voltar a `git checkout main` e `git pull`.
## Mensagens de commit
 
- Frase curta, no presente, a dizer o que foi feito: "Adiciona listagem de donos", "Corrige o menu de históricos".
- Quando existir, referir a issue: "Adiciona tabela de pagamentos (#12)".
## Pull requests
 
- Título claro, com o número da story quando existir.
- Descrição com três partes: o que foi feito, como testar, e notas.
- Cada PR deve ter uma coisa só, para ser fácil de rever.
## Issues
 
Cada user story tem uma issue. As issues das stories feitas são fechadas com um comentário a indicar o PR.