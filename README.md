# framefrog-identity

Provedor de identidade do FrameFrog: **Keycloak** no EKS, instalado pelo **Keycloak Operator**,
com toda a configuração do realm versionada como código e aplicada pelo
**keycloak-config-cli**. Atende o requisito do enunciado de proteger o sistema com usuário e
senha (RF-03).

> **Status:** repositório inicializado. Conteúdo será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## O que fica configurado no realm `framefrog`

| Item | Configuração |
|---|---|
| Cadastro | Aberto (self-registration), com **verificação de e-mail** |
| Senha | Política forte (tamanho mínimo, complexidade, histórico) |
| Força bruta | Bloqueio temporário após tentativas erradas |
| Recuperação | "Esqueci minha senha" por e-mail |
| MFA | **TOTP opcional** (Google Authenticator, Authy) |
| Papéis | `user` (padrão no cadastro) e `admin` |
| Client `framefrog-web` | Público, Authorization Code + **PKCE (S256)**, redirect só para `app.framefrog.com.br` |
| Tokens | Access token curto; refresh token com rotação |
| E-mail | SMTP pelo Amazon SES (`no-reply@framefrog.com.br`) |
| Tema | Tela de login com a identidade visual do FrameFrog, em português |

## Como funciona o deploy

```mermaid
flowchart LR
  GH[GitHub Actions<br/>push na master] -->|kubectl apply| OP[Keycloak Operator]
  OP --> KC[Keycloak<br/>2 réplicas]
  KC --> PG[(RDS PostgreSQL<br/>dedicado)]
  GH -->|Job| CLI[keycloak-config-cli]
  CLI -->|API admin interna| KC
  CLI -. lê .-> REALM[realm/framefrog.yaml]
```

- O **Operator** cuida da instalação, das réplicas, dos upgrades e da conexão com o RDS.
- O **keycloak-config-cli** roda como Job dentro do cluster e aplica o realm de forma
  idempotente a cada deploy. A API de administração **nunca** é exposta fora da rede interna.
- Segredos (senha do banco, credenciais SMTP, senha do admin) vêm do Secrets Manager pelo
  External Secrets.

## Estrutura (proposta)

```text
k8s/
├── operator/            # Instalação do Keycloak Operator (CRDs e deployment)
├── keycloak/            # CR Keycloak, ExternalSecrets, NetworkPolicy, HPA
└── config-cli/          # Job do keycloak-config-cli
realm/
└── framefrog.yaml       # Realm como código
themes/
└── framefrog/           # Tema de login
```

*Em aberto:* a exposição pública do Keycloak em `auth.framefrog.com.br` (rota sem authorizer no
API Gateway ou ALB público).

## Testes

- Validação do YAML do realm no PR.
- Teste de integração: Keycloak em Testcontainers com o realm importado, verificando cadastro,
  login com PKCE, emissão de token com os papéis e bloqueio por força bruta.
- Kubescape nos manifests.

## CI/CD

PR: lint dos manifests, Kubescape, validação do realm, Gitleaks.
`master`: sobe a camada efêmera se necessário → aplica Operator e CR → roda o Job do
keycloak-config-cli.
