# Arquitetura

[Voltar ao início](../README.md)

```mermaid
flowchart LR
  subgraph PC[Computador do usuário]
    L[Iniciador] -->|abre e atualiza| S[Servidor FastAPI em 127.0.0.1]
    N[Chrome] --> S
    S --> DB[(SQLite)]
    S --> F[Pasta de dados: XMLs, relatórios, backups]
  end
  S -.->|só com chave cadastrada| R[Repositório privado de versões]
```

## Decisões técnicas

- **Local.** Os dados fiscais ficam no computador do usuário. O servidor só atende o próprio computador.
- **Nada a instalar à parte.** O instalador traz o Python e as bibliotecas, sem mexer em outros programas.
- **Uma definição por relatório.** A tela, o PDF e o Excel usam a mesma consulta, e por isso mostram os mesmos números.
- **Dado original preservado.** O XML fica guardado, e as notas podem ser relidas quando o leiaute muda, sem perder baixas e classificações.
- **Dúvida aparece como dúvida.** Um valor que o XML não separa é mostrado em conjunto, com alerta.

## Dados

| Grupo | Conteúdo |
|---|---|
| Notas | Notas, tomadores, prestadores, tributos, retenções e eventos |
| Financeiro | Recebimentos previstos e baixas |
| Classificação | Serviços, centros de custo, projetos e classificações |
| Operação | Importações, arquivos, usuários, sessões, registros e configurações |

## Limites

- Uma instalação por escritório; as outras pessoas usam pelo navegador, com o acesso pela rede ligado. Quem usa o token no próprio computador instala o mesmo programa lá, só como conector, sem dados fiscais.
- Lê somente a NFS-e do padrão nacional. Leiautes municipais antigos (ABRASF) são recusados com aviso.
- Não emite notas, não consulta o portal nacional e não acompanha guias pagas.
