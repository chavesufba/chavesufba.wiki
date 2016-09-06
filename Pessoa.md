### GET /people
Lista todos os usuários.

### GET /people/{id}
Apresenta o usuário com id passado como parâmetro.

### POST /people
Cadastra uma nova pessoa.

```
POST /people
{
  "name": "Rafael Dourado",
  "email": "rafael@dourado.com.br",
  "phone": "71998878909",
  "photo": "",
  "login": "rafaeldourado",
  "password": "123456"
}
```

### PUT /people/{id}
Atualiza os dados de uma pessoa com base no id passado passado como parâmetro. No exemplo abaixo, atualizamos o email da pessoa.

```
PUT /people/5
{
  "name": "Rafael Dourado",
  "email": "rafaeldourado@dourado.com.br",
  "phone": "71998878909",
  "photo": "",
  "login": "rafaeldourado",
  "password": "123456"
}
```

### DELETE /people/{id}
Deleta o registro de uma pessoa com base no id passado como parâmetro.

```
DELETE /people/5
```
