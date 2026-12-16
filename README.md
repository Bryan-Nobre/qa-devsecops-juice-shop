# 🛡️ QA & DevSecOps Engineering — OWASP Juice Shop

Repositório dedicado à engenharia de **Garantia de Qualidade (QA)**, **Segurança de Aplicações (AppSec)**, **Automação CI/CD (DevSecOps)** e **Infraestrutura Cloud (AWS)** aplicada sobre o [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/).

## 🏗️ Arquitetura do Ecossistema (Roadmap 2027)

- [ ] **Fase 1 (Q1) — Base QA & API Testing:** Documentação de requisitos, plano de testes, modelagem de casos de teste (ISTQB) e coleção automatizada de API no **Postman**.
- [ ] **Fase 2 (Q2) — Automação E2E & Auditoria AppSec:** Suíte ponta a ponta com **Playwright (TypeScript)**, análise dinâmica com **OWASP ZAP** e relatório técnico baseado no **OWASP Top 10**.
- [ ] **Fase 3 (Q3) — Esteira DevSecOps (CI/CD):** Orquestração com **Docker** e pipeline no **GitHub Actions** integrando testes automatizados, **Semgrep** (SAST) e **Trivy** (SCA).
- [ ] **Fase 4 (Q4) — Cloud & Segurança na AWS:** Deploy containerizado na **AWS** com políticas de privilégio mínimo (**IAM**), **Security Groups** e monitoramento (**CloudWatch**).

## 📂 Estrutura do Repositório

```text
├── docs/
│   ├── 01-regras-de-negocio.md   # Regras mapeadas da aplicação alvo
│   ├── 02-plano-de-testes.md     # Estratégia, escopo e critérios (ISTQB)
│   └── 03-casos-de-teste.md      # Cenários positivos, negativos e de borda
└── README.md
```

## 🚀 Como Executar a Aplicação Alvo Localmente

```bash
docker run --rm -p 3000:3000 bkimminich/juice-shop
```
