# VassCommerce Web

Painel em React (Vite) para o catálogo do VassCommerce. Consome a API REST em Spring Boot.

## Requisitos

- Node.js 22 ou 24 (com npm)
- JDK 17 ou mais novo (só para a API)

## Como rodar

### 1. API (porta 8080)

Com o JAR fornecido na atividade:

```bash
java -jar vasscommerce-api.jar
```

Ou pelo código-fonte, dentro da pasta `vasscommerce-api`:


### 2. Front (porta 5173)

Em outro terminal, nesta pasta:

```bash
npm install
npm run dev
```

Abra http://localhost:5173. O Vite repassa `/api` para a porta 8080 (proxy).

```


## Telas

- **Vitrine:** cartões de produtos, preço promocional com o antigo riscado, aviso "Esgotado", filtro por categoria (nova requisição), busca por nome (sem requisição), editar e excluir com confirmação.
- **Formulário:** cadastro (POST) e edição (PUT). Erros de validação (400) aparecem sob cada campo; erro de regra de negócio (422) aparece no topo.

## Organização das pastas

```
src/
  App.jsx                  navegação entre as telas (por estado)
  shared/
    api/http.js            única função que chama fetch
    components/            Aviso, Cabecalho, Campo
    utils/formatarMoeda.js
  features/catalogo/
    index.js               páginas exportadas pela feature
    services/              chamadas HTTP
    hooks/                 estado e efeitos
    components/            peças de interface
    pages/                 telas
    utils/                 conversão formulário <-> DTO
```
