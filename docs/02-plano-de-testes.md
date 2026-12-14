# Plano de Testes — OWASP Juice Shop (Ciclo 1: API & Funcionalidades Core)

**Versão:** 1.0  
**Responsável:** Bryan Henrique  
**Aplicação Alvo:** OWASP Juice Shop (Ambiente Local Docker — `http://localhost:3000`)  
**Base Metodológica:** ISTQB CTFL 4.0  

---

## 1. Objetivo
Definir a estratégia, o escopo, os critérios e os recursos necessários para validar as regras de negócio essenciais e a integridade da API REST da aplicação alvo, garantindo conformidade funcional e tratamento adequado de entradas inválidas.

---

## 2. Escopo dos Testes

### 2.1. Dentro do Escopo (In-Scope)
- **Autenticação e Gestão de Usuários:** Cadastro de cliente, login, geração/validação de token JWT e recuperação de senha.
- **Catálogo de Produtos:** Listagem, busca por palavra-chave e visualização de detalhes/avaliações.
- **Carrinho e Pedidos:** Adição/remoção de itens, cálculo de subtotal, aplicação de cupons de desconto e finalização de compra.
- **Contratos de API REST:** Status codes HTTP, estrutura de resposta JSON e validação de campos obrigatórios.

### 2.2. Fora do Escopo desta Fase (Out-of-Scope)
- Testes automatizados de interface gráfica (UI/E2E) — *previstos para a Fase 2 com Playwright*.
- Testes de carga e estresse — *previstos para etapa posterior com JMeter*.
- Exploração aprofundada de vulnerabilidades — *prevista para a Fase 2 com OWASP ZAP*.

---

## 3. Estratégia e Técnicas de Teste
Serão aplicados **testes funcionais (caixa-preta)** via requisições HTTP no Postman, utilizando as seguintes técnicas formais de modelagem:
- **Partição de Equivalência (PE):** Separação de entradas válidas e inválidas (ex.: formatos de e-mail válidos vs. malformados).
- **Análise de Valor Limite (AVL):** Teste nas fronteiras de regras de negócio (ex.: tamanho mínimo de senha, quantidade `0`, `1` e valores negativos no carrinho).
- **Tabela de Decisão:** Combinação de condições de negócio (ex.: usuário autenticado + cupom válido + estoque disponível).

---

## 4. Critérios de Entrada e Saída

### Critérios de Entrada
- Container Docker do OWASP Juice Shop ativo e respondendo na porta `3000`.
- Regras de negócio documentadas em `docs/01-regras-de-negocio.md`.
- Ambiente e variáveis configurados no Postman.

### Critérios de Saída (Conclusão do Ciclo)
- 100% dos casos de teste planejados executados.
- Coleção automatizada no Postman rodando sem erros de script (`pm.test`).
- Todos os defeitos encontrados registrados e classificados no **GitHub Issues**.

---

## 5. Riscos e Mitigações

| Risco Identificado | Impacto | Probabilidade | Ação de Mitigação |
| :--- | :--- | :--- | :--- |
| Perda de massa de dados ao reiniciar o container Docker | Médio | Alta | Criar script de setup inicial no Postman para cadastrar usuário e autenticar automaticamente antes da execução da suíte. |
| Falhas intencionais da aplicação alvo mascararem bugs funcionais | Médio | Média | Documentar no relatório de defeitos a diferença entre erro funcional inesperado e vulnerabilidade proposital do laboratório. |
