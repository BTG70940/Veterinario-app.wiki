# Cheat-sheet
 
## Git
 
```bash
git status                           # ver o estado
git checkout main                    # mudar para a main
git pull                             # trazer as novidades do GitHub
git checkout -b feature/nome         # criar uma branch nova
git add ficheiro.py                  # preparar um ficheiro para commit
git commit -m "Mensagem"             # guardar o commit
git push -u origin feature/nome      # enviar a branch (a primeira vez)
git log --oneline --graph --all -15  # ver o historial com as branches
git shortlog -sn --all               # commits por pessoa
git diff                             # ver o que mudou
```
 
## Se o Git abrir um ecrã preso
 
- No editor `vim` (mensagem de merge): carregar em `Esc`, escrever `:wq` e Enter.
- No ecrã de ajuda ou lista (`less`): carregar em `q`.
- Se aparecer `>` no início de cada linha: foi aberta uma aspa sem fechar; carregar em `Ctrl+C`.
## Conflitos
 
Se aparecerem marcas `<<<<<<<`, `=======` e `>>>>>>>` num ficheiro, o Git não conseguiu juntar as duas versões.
Abrir o ficheiro, escolher o que fica, apagar as marcas, e depois `git add` e `git commit`.
Verificar com `grep -c "<<<<<<<" src/*.py`, que deve dar `0` em todos.
 
## Documentação com Sphinx
 
```bash
python -m pip install sphinx
python -m sphinx.ext.apidoc -o docs/api src      # só quando há módulos novos
python -m sphinx -b html docs docs/_build/html   # gerar o HTML
```
 
A página inicial fica em `docs/_build/html/index.html`.
 
## Executar a aplicação
 
```bash
pip install reportlab
python src/main.py
```