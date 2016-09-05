### GET /departments
Lista todos os departamentos.

### GET /departments/{id}
Apresenta o departamento com id passado como parâmetro.

### POST /departments
Cria um novo departamento.

```
POST /departments
{
  "name": "Departamento de Física",
  "institute": {
    "id": 1
  }
}
```

### PUT /departments/{id}
Atualiza um departamento com base no id passado passado como parâmetro. No exemplo abaixo, atualizamos o nome do departamento para "Departamento de Humanas".

```
PUT /departments/5
{
  "name": "Departamento de Humanas",
  "institute": {
    "id": 1
  }
}
```

### DELETE /departments/{id}
Deleta um departamento com base no id passado como parâmetro.

```
DELETE /departments/3
```
