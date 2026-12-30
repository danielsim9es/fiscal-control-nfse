# Acesso e atualizações

[Voltar ao início](../README.md)

A apresentação é pública e o sistema é privado. São dois repositórios:

| Repositório | Visibilidade | Conteúdo |
|---|---|---|
| Este | Público | Documentação e imagens com dados fictícios |
| Versões do sistema | Privado | Instalador, pacotes cifrados de cada versão e o canal assinado |

## Chave de acesso

O sistema instalado busca versões novas com uma **chave de acesso** do GitHub (token *fine-grained*). Ela é opcional: sem chave, o sistema funciona normalmente e não procura versões novas.

- **Só lê:** tem a permissão *Contents: Read-only* e vale para um único repositório.
- **Vence:** o prazo é definido na criação, e o administrador é avisado nos 15 dias anteriores.
- **Pode ser trocada ou removida** em *Configurações › Atualizações*. Uma chave nova só é guardada se funcionar.
- **Pode ser revogada** no GitHub a qualquer momento.

## Como a atualização funciona

```mermaid
flowchart TD
  A[Administrador entra no sistema] --> B{Há chave e versão nova?}
  B -->|Não| F[Segue normalmente]
  B -->|Sim| C[Aviso com as novidades]
  C -->|Atualizar agora| D[Confere a assinatura e o pacote]
  D --> E[Faz backup, troca o programa e reabre]
  E -->|Abriu| G[Pronto]
  E -->|Não abriu| H[Volta à versão e ao banco anteriores]
```

- O canal de versões é assinado com Ed25519. O pacote é cifrado com AES-256-GCM e conferido por SHA-256. Um arquivo alterado é recusado.
- A consulta acontece a cada 4 horas de uso, no máximo, e só o administrador pode aplicar a versão.
- Nenhuma nota ou dado do usuário é enviado.
- Os dados ficam fora da pasta do programa e não são substituídos.
