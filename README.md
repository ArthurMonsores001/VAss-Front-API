# VassCommerce

Catálogo de produtos com painel em React (Vite) consumindo uma API REST em Spring Boot

## Grupo

Arthur da Silva Monsores
Hans Warhlich
Joao Antonio Ribeiro da Silva Conceição
Joao Vitor de Souza Machado

## Requisitos

- JDK 17 ou mais novo (API)
- Node.js 22 ou 24, com npm (front)

## Como rodar

### 1. API (porta 8080)

```bash
cd api/vasscommerce-api
.\mvnw.cmd spring-boot:run    # Windows (PowerShell)
```

### 2. Front (porta 5173)

Em outro terminal:

```bash
cd vasscommerce-web
npm install
npm run dev
```

Abra http://localhost:5173. O Vite repassa `/api` para a porta 8080 (proxy).

## Telas

- **Vitrine:** cartões de produtos, preço promocional com o antigo riscado, aviso "Esgotado", filtro por categoria (nova requisição), busca por nome (sem requisição), editar e excluir com confirmação.
- **Formulário:** cadastro (POST) e edição (PUT). Erros de validação (400) aparecem sob cada campo; erro de regra de negócio (422) aparece no topo.

### Vitrine

![Vitrine após salvar um produto](prints/1-erro.jpeg)

### Produto novo na lista

![Vitrine com o produto recém cadastrado](prints/2-erro.jpeg)

### Erro de validação (400)

![Preço negativo recusado com status 400](prints/produto%20novo.jpeg)

### Erro de regra de negócio (422)

![Promoção maior que o preço recusada com status 422](prints/vitrini.jpeg)

## Organização das pastas

```
api/vasscommerce-api/        API Spring Boot
prints/                      capturas de tela
vasscommerce-web/src/
  App.jsx                    navegação entre as telas (por estado)
  shared/
    api/http.js              única função que chama fetch
    components/              Aviso, Cabecalho, Campo
    utils/formatarMoeda.js
  features/catalogo/
    index.js                 páginas exportadas pela feature
    services/                chamadas HTTP
    hooks/                   estado e efeitos
    components/              peças de interface
    pages/                   telas
    utils/                   conversão formulário <-> DTO
```
