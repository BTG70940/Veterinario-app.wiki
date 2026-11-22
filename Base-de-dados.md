# Base de dados
 
A aplicação usa **SQLite** (módulo `sqlite3` do Python). O ficheiro `veterinario.db` é criado na pasta principal do projeto
na primeira execução. A descrição completa de cada tabela (campos, tipos e restrições) está no
[README](https://github.com/BTG70940/Veterinario-app#estrutura-da-base-de-dados).
 
## Tabelas
 
| Tabela | Para quê |
|---|---|
| `donos` | Proprietários dos animais (também identificam os utilizadores) |
| `animais` | Animais registados, ligados a um dono |
| `consultas` | Consultas realizadas a cada animal |
| `doencas` | Doenças identificadas numa consulta |
| `vacinas` | Histórico de vacinação e data da próxima dose |
| `medicamentos` | Medicamentos de cada animal, com horário e data de fim |
| `marcacoes` | Consultas marcadas (estado `marcada` ou `cancelada`) |
| `colaboradores` | Médicos e restantes colaboradores da clínica |
| `fornecedores` | Fornecedores da clínica |
| `produtos` | Produtos em stock, ligados a um fornecedor |
| `pagamentos` | Pagamentos das consultas (valor, data e método) |
 
## Relações
 
```mermaid
erDiagram
DONOS ||--o{ ANIMAIS : possui
ANIMAIS ||--o{ CONSULTAS : realiza
ANIMAIS ||--o{ MEDICAMENTOS : recebe
ANIMAIS ||--o{ VACINAS : recebe
ANIMAIS ||--o{ MARCACOES : tem
CONSULTAS ||--o{ DOENCAS : identifica
CONSULTAS ||--o| PAGAMENTOS : "é paga com"
COLABORADORES ||--o{ MARCACOES : atende
FORNECEDORES ||--o{ PRODUTOS : fornece
```
 
## Regras importantes
 
- Não podem existir dois donos com o mesmo nome e contacto.
- Eliminar um animal apaga também as suas consultas, doenças, vacinas, medicamentos, marcações e pagamentos.
- Eliminar a conta apaga o dono e todos os seus animais, com os dados associados.
- Só se podem marcar consultas para datas futuras, e um médico ou animal não pode ter duas marcações à mesma hora.
- Se o esquema mudar, apagar o `veterinario.db` antigo antes de testar.