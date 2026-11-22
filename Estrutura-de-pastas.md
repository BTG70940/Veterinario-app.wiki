# Estrutura de pastas

```text
Veterinario-app/
├── README.md
├── .gitignore
├── src/
│   ├── main.py            # ponto de entrada e autenticação (login e registo)
│   ├── menu.py            # menu principal
│   ├── db.py              # ligação à base de dados e tabelas
│   ├── donos.py           # gestão de donos
│   ├── animais.py         # animais, consultas, vacinas e PDF
│   ├── marcacoes.py       # marcação, listagem e cancelamento de consultas
│   ├── pagamentos.py      # pagamentos de consultas
│   ├── administracao.py   # administração (protegida por palavra-passe)
│   └── historicos/
│       ├── __init__.py
│       ├── historicos.py  # histórico de doenças e medicamentos, lembretes
│       └── menu.py        # menu dos históricos
├── tests/                 # testes (por preencher)
└── docs/                  # documentação gerada com Sphinx
    ├── conf.py
    ├── index.rst
    ├── api/
    └── _build/html/       # páginas HTML geradas
```

O ficheiro `veterinario.db` é criado ao executar a aplicação e não está no repositório.

## Como os módulos se ligam

- `main.py` cria as tabelas, faz o login ou registo e chama `menu.menu_principal`.
- `menu.py` encaminha para `donos`, `animais`, `marcacoes`, `historicos` e `administracao`.
- Quase todos os módulos usam `db.py` para aceder à base de dados.