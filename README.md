# API JWT em Go

API mínima com login e rota protegida.

## Como rodar

```bash
go mod tidy
go run main.go
```

## Testar

**1. Login (obter token)**

```bash
curl -X POST http://localhost:8000/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"123456"}'
```

**2. Acessar rota protegida**

```bash
curl http://localhost:8000/protected \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

## Usuário de teste

| Usuário | Senha   |
|---------|---------|
| admin   | 123456  |
