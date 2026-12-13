# Execução e configuração

Revisado em 13/12/2026. Procedimentos atuais mantidos junto do código:

- [README e variáveis](https://github.com/jardimdesoftware/horamais#readme).
- [Deploy por digest e rollback](https://github.com/jardimdesoftware/horamais/blob/main/docs/deploy-automatico.md).
- [Nginx e HTTPS](https://github.com/jardimdesoftware/horamais/blob/main/docs/proxy-producao.md).
- [Garage](https://github.com/jardimdesoftware/horamais/blob/main/docs/garage.md).
- [Administração](https://github.com/jardimdesoftware/horamais/blob/main/docs/administracao-usuarios.md).
- [Containers sem root](https://github.com/jardimdesoftware/horamais/blob/main/docs/containers-sem-root.md).

Use .NET 8, Node compatível com package.json, Docker e Compose. Preencha segredos
fora do Git. O acesso público usa Google institucional; senhas e convites antigos
ficam restritos aos testes de compatibilidade.

O domínio confirmado é https://horamais.me. O homepage horamais.app e a proteção
da main precisam de ADMIN do repositório; a conta disponível tem WRITE.
