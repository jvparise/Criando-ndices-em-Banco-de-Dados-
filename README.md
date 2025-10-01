# Projeto: Índices e Procedures em Banco de Dados (MySQL)

Este projeto demonstra a criação de **índices otimizados** e **procedures** no banco de dados `company`, além de exemplos em `universidade` e `ecommerce`.  

O objetivo é mostrar:
- Como índices podem **acelerar consultas**.
- Como procedures podem **padronizar inserções, atualizações e remoções**.

---

## 🔎 Parte 1 – Índices e Consultas

### Consultas resolvidas
1. **Qual o departamento com maior número de pessoas?**  
2. **Quais são os departamentos por cidade?**  
3. **Relação de empregados por departamento**  

### Índices criados
- `idx_employee_dno` → campo `employee.Dno` (chave estrangeira).  
  **Motivo:** junções entre empregados e departamentos.  

- `idx_employee_address` → campo `employee.Address`.  
  **Motivo:** agrupamento/ordenação por cidade.  

- `idx_department_name` → campo `department.Dname`.  
  **Motivo:** listagem e ordenação por nome de departamento.  

**Tipo utilizado:** `BTREE`, por ser mais eficiente em consultas com `JOIN`, `GROUP BY` e `ORDER BY`.

---

## ⚙️ Parte 2 – Procedures

Foram criadas procedures para manipulação de dados em:
- **Universidade** (`student`)
- **E-commerce** (`cliente`)

A procedure recebe uma variável de controle:
- `1 → SELECT`
- `2 → INSERT`
- `3 → UPDATE`
- `4 → DELETE`

---

## 🚀 Como executar
1. Clone o repositório
2. Importe os scripts do diretório `scripts/` no MySQL
3. Execute as queries e teste as procedures com `CALL`
