# WebMinimalAPI-Jwt

Minimal API em ASP.NET Core com autenticação JWT.

## Configuração local

Senhas e chaves não ficam no repositório. Antes de executar, defina as variáveis de ambiente:

| Variável | Conteúdo |
| --- | --- |
| `ConnectionStrings__Connection` | conexão do SQL Server |
| `Jwt__Key` | chave de assinatura com pelo menos 32 caracteres |
| `DemoUser__UserName` e `DemoUser__Password` | usuário de demonstração do `/login` |

O login com um usuário fixo é só para demonstração e não deve ser usado em produção.
