# Veterinário App
 
Aplicação em Python, para a consola, que gere uma clínica veterinária: donos, animais, consultas e marcações,
vacinas, históricos de doenças e medicamentos, colaboradores, fornecedores, produtos e pagamentos.
 
Trabalho prático **TP2** do **grupo H**, na unidade curricular de Ambientes de Desenvolvimento Colaborativo (ADC).
 
## Equipa
 
| Membro | Stories |
|---|---|
| Bruno Torrado | 1, 2, 8, 14, 15 |
| Daniel Barros | 3, 5, 6, 7, 19 |
| Viktor Maly | 4, 9, 16, 17, 18 |
| Lourenço Romão | 10, 11, 12, 13 |
 
## Páginas da wiki
 
- [[Repositório e fluxo de trabalho]]
- [[Estrutura de pastas]]
- [[Base de dados]]
- [[Menus da aplicação]]
- [[User stories]]
- [[Cheat-sheet]]
## Intenção do projeto
 
Dar a uma clínica veterinária uma forma simples de guardar e consultar a informação dos donos e dos animais:
registos, consultas, marcações, vacinas, doenças e medicação. A aplicação tem também uma área de administração
(protegida por palavra-passe) para gerir animais, donos, fornecedores, produtos, colaboradores e pagamentos.
 
## Parâmetros importantes
 
- Linguagem: Python 3.10 ou superior.
- Interface: apenas consola de texto (o enunciado não permite bibliotecas gráficas nem web).
- Base de dados: SQLite (`veterinario.db`), criada automaticamente.
- Dependência externa: `reportlab` (só para exportar fichas em PDF).
- Documentação do código: Sphinx (pasta `docs/`).