# Gabriel Lijenko

Desenvolvedor Backend Java com foco em CI/CD, infraestrutura e segurança no ciclo de desenvolvimento. São Paulo/SP.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-gabriel--lijenko-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/gabriel-lijenko)
[![Email](https://img.shields.io/badge/Email-lijenkogabriel%40hotmail.com-EA4335?logo=maildotru&logoColor=white)](mailto:lijenkogabriel@hotmail.com)

## Sobre

- Na **F1RST Tecnologia (Grupo Santander)** desenvolvo em Java uma plataforma interna que centraliza os fluxos de QA
  do banco, integrada ao OpenText Octane e ao GitHub Actions. As automações reduziram atividades de dias para menos de
  1 hora e ajudaram o time a chegar ao 1º lugar no indicador interno de qualidade.
- Como freelancer, mantenho 8+ sistemas fiscais em produção para consultorias tributárias: backend, banco de dados,
  deploy com rollback automático, hardening, TLS e backups.
- Estudando para seguir em DevOps/DevSecOps: AWS, Terraform, Kubernetes e segurança em pipelines.

## Tecnologias

| Área | |
|---|---|
| Backend | Java, Spring Boot, Node.js, TypeScript, tRPC, REST |
| Frontend | React, Vite, Tailwind CSS |
| Dados | PostgreSQL, MySQL, Redis, SQLite |
| DevOps | GitHub Actions, Docker, Linux, Windows Server, Nginx, Cloudflare, Terraform, AWS |
| Segurança | Semgrep, Trivy, gitleaks, OWASP ZAP, OWASP Dependency-Check, Checkov, SonarQube |
| Qualidade e observabilidade | JUnit, Mockito, Cucumber, Vitest, Dynatrace, Grafana |

## Projetos

### [JobHunter](https://github.com/lijenko/JobHunter)
Coleta vagas de tecnologia em várias fontes (LinkedIn, Gupy, Greenhouse, Ashby, Workday...), calcula a aderência de
cada vaga ao perfil do usuário e avisa pelo Telegram. Uso no dia a dia na minha própria busca de emprego.

- Java 21, Spring Boot, PostgreSQL, Flyway, React, TypeScript
- Pipeline DevSecOps no GitHub Actions: SAST (Semgrep), SCA (Dependabot, Dependency Review, Trivy, OWASP Dependency-Check),
  segredos (gitleaks), varredura da imagem (Trivy), DAST (OWASP ZAP) e quality gate que bloqueia o merge
- Infraestrutura AWS em Terraform validada com Checkov: ECS Fargate, RDS, ALB com WAF, KMS e Secrets Manager

### Sistemas fiscais (freelance, privados)
Conjunto de sistemas para consultorias tributárias com autenticação centralizada (SSO), motor de regras, auditoria e
geração de arquivos no leiaute oficial da SEFAZ e da Receita Federal (SPED, ICMS-ST, CIAP, PER/DCOMP, PIS/COFINS).
Stack padronizada (Node.js, tRPC, Drizzle, MySQL, React) e pipeline de deploy compartilhada com migrations, smoke
test e rollback automático. Os repositórios são privados por conterem regras de negócio de clientes.

### Migração de aplicação para a nuvem
Migração de uma aplicação em produção para servidores com aplicação e banco em camadas separadas: Docker,
PostgreSQL, Redis, PgBouncer, rede privada, TLS, backups automatizados e deploy por GitHub Actions + GHCR.

### Outros
- [BankSecure](https://github.com/raquelrleite/banksecure): API REST em Java e Spring Boot com SonarQube no CI (projeto em equipe, F1RST e FIAP)
- [Eats Better](https://github.com/lijenko/PI_4): app de nutrição em React Native, Node.js, PostgreSQL e Prisma (Projeto Integrador, SENAC)
- Bot automatizado para Telegram e WhatsApp, com atendimento em grupos, comandos de administração e painel web. Node.js e SQLite em VPS Linux
- [MTechVR](https://mtechvr.com.br): site com experiência 3D em React Three Fiber

## Formação e certificações

- Tecnologia em Análise e Desenvolvimento de Sistemas, SENAC São Paulo (conclusão em 12/2026)
- AWS Certified Cloud Practitioner (em andamento)
- Inglês avançado

