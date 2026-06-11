# Explicação do `main.go`

Este arquivo é o programa inteiro. Ele cria um servidor web com login por senha e uma rota que só funciona com um token JWT (um “passe” digital gerado após o login).

---

## Imports (linhas 3–10)

O programa usa bibliotecas prontas:

- `encoding/json` — lê e escreve dados em formato JSON.
- `net/http` — cria o servidor e recebe requisições da internet.
- `strings` — manipula textos (por exemplo, remover `Bearer ` do token).
- `time` — trabalha com data e hora (para definir quando o token expira).
- `github.com/golang-jwt/jwt/v5` — cria e valida tokens JWT.

---

## Configuração inicial (linhas 12–16)

```go
const jwtSecret = "minha-chave-secreta"

var users = map[string]string{
    "admin": "123456",
}
```

- `jwtSecret` é a senha que o servidor usa para **assinar** e **conferir** os tokens. Só quem tem essa chave consegue criar um token válido.
- `users` é uma lista simples de usuários e senhas. Aqui existe só o usuário `admin` com senha `123456`.

---

## Structs — formatos de dados (linhas 18–30)

O código define três “moldes” de informação:

**`LoginRequest`** — o que chega no login:
- `username` (nome de usuário)
- `password` (senha)

**`LoginResponse`** — o que o servidor devolve após login bem-sucedido:
- `token` (o JWT)

**`Claims`** — o que fica guardado **dentro** do token:
- `Username` — quem está logado
- `RegisteredClaims` — dados padrão do JWT, como data de emissão e data de expiração

---

## `main` — ponto de partida (linhas 32–38)

Quando o programa inicia:

1. Registra a rota `POST /login` → chama `loginHandler`.
2. Registra a rota `GET /protected` → passa por `authMiddleware` antes de chegar em `protectedHandler`.
3. Imprime no terminal que a API está rodando.
4. Sobe o servidor na porta `8000` e fica esperando requisições.

---

## `loginHandler` — função de login (linhas 40–61)

Trata requisições em `POST /login`.

1. **Lê o corpo da requisição** e transforma o JSON em `LoginRequest`.
   - Se o JSON estiver errado → responde `400` com `"JSON inválido"`.

2. **Confere usuário e senha** na lista `users`.
   - Se não existir ou a senha estiver errada → responde `401` com `"usuário ou senha inválidos"`.

3. **Gera um token** chamando `generateToken`.
   - Se der erro → responde `500` com `"erro ao gerar token"`.

4. **Devolve o token** em JSON: `{"token":"..."}`.

---

## `generateToken` — cria o JWT (linhas 63–74)

Recebe o nome do usuário e monta o token:

1. Coloca o `username` nos claims.
2. Define que o token **expira em 24 horas** (`ExpiresAt`).
3. Registra **quando foi criado** (`IssuedAt`).
4. Assina tudo com `jwtSecret` usando o algoritmo `HS256`.
5. Retorna o token como texto (aquela string longa com pontos no meio).

---

## `authMiddleware` — verifica o token (linhas 76–97)

É uma “camada de segurança” que roda **antes** da rota protegida.

1. Lê o header `Authorization` da requisição.
2. Espera o formato `Bearer <token>`.
   - Se estiver vazio ou no formato errado → responde `401` com `"token ausente"`.

3. Remove o `Bearer ` e fica só com o token.
4. Valida o token com a mesma `jwtSecret`.
   - Se estiver inválido, expirado ou adulterado → responde `401` com `"token inválido"`.

5. Se tudo estiver certo → chama a próxima função (`protectedHandler`).

---

## `protectedHandler` — rota protegida (linhas 99–104)

Só é executada se o middleware aprovar o token.

Responde com JSON:

```json
{"message": "acesso autorizado!"}
```

---

## Como as partes se conectam

```
main
 ├── POST /login        → loginHandler → generateToken
 └── GET /protected     → authMiddleware → protectedHandler
```

**Login:** usuário + senha corretos → servidor gera e devolve um JWT.

**Rota protegida:** cliente envia o JWT no header `Authorization: Bearer ...` → middleware valida → se ok, a rota responde.
