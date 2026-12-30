# Segurança

[Voltar ao início](../README.md)

## Acesso

- Não há usuário nem senha de fábrica: o administrador é criado na primeira abertura.
- As senhas têm no mínimo 8 caracteres, com letras e números, e são guardadas com scrypt e sal individual.
- Cinco tentativas erradas bloqueiam o usuário por 15 minutos.
- A sessão fica em cookie `HttpOnly` e `SameSite=Strict` e termina por inatividade, no tempo configurado.

| Perfil | Pode |
|---|---|
| Administrador | Tudo, inclusive usuários, configurações, atualizações e restauração |
| Fiscal | Importar, registrar eventos, classificar, fazer backup e exportar |
| Financeiro | Baixas, previsões, classificação e exportação |
| Consulta | Ver e exportar |

O servidor confere o perfil em cada rota.

## Aplicação

- De fábrica, atende somente 127.0.0.1. O administrador pode ligar o acesso pela rede do escritório, que aceita só endereços internos e as faixas que ele permitir, e continua exigindo usuário e senha.
- Na rede, a conexão é HTTP, sem criptografia: use só em rede de confiança.
- O token no computador de cada pessoa é usado só por quem o ligou. O PIN não passa pela rede, e o conector aceita apenas consultas de leitura à base oficial.
- Escolher certificado, restaurar backup, instalar versões e ligar o acesso pela rede só funcionam no computador do sistema.
- Operações de escrita exigem um cabeçalho próprio, o que impede outro site de usar a sessão.
- XML com DTD é recusado, ZIPs têm limites de tamanho e textos do XML nunca viram fórmula no Excel.
- Acessos e operações ficam registrados.

## Dados

- O banco e os backups não são criptografados. A proteção depende do usuário do Windows e, se possível, do BitLocker.
- A chave de acesso às versões fica na pasta de dados, não aparece na tela depois de salva e não entra nos backups.
