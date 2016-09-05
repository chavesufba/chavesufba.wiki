### GET /courses
Lista todos os cursos.

### GET /courses/{id}
Apresenta o curso com id passado como parâmetro.

### POST /courses
Cria um novo curso.

```
POST /courses
{
  "name": "Estatística",
  "level": "Bacharelado",
  "department": {
    "id": 1
  }
}
```

### PUT /courses/{id}
Atualiza um curso com base no id passado passado como parâmetro. No exemplo abaixo, atualizamos o nome do curso para "Bacharelado de Estatística".

```
PUT /courses/3
{
  "name": "Bacharelado de Estatística",
  "level": "Bacharelado",
  "department": {
    "id": 1
  }
}
```

### DELETE /courses/{id}
Deleta um curso com base no id passado como parâmetro.

```
DELETE /courses/3
```
