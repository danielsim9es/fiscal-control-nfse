# Fiscal Control

Sistema local para Windows que lê os XMLs da NFS-e Nacional e transforma as notas emitidas em controle: faturamento, tributos, retenções, recebimentos, cancelamentos e alertas de conferência, com relatórios em Excel e PDF.

> **Ferramenta independente de controle.** Não é sistema oficial do Governo Federal nem do Sistema Nacional NFS-e, não emite notas fiscais e não substitui o parecer do contador.

Este repositório é um portfólio. O sistema é privado e de uso interno. Aqui estão a documentação e as telas; o código-fonte, o instalador e os dados não são publicados. Todas as imagens usam uma base fictícia: empresas, CNPJs, pessoas e valores foram inventados para a demonstração, e a identificação da empresa usuária foi retirada.

## O problema

Os XMLs das notas de serviço ficam espalhados em pastas, e as respostas do dia a dia dependem de planilhas montadas à mão: quanto foi faturado por cliente, quanto foi retido, o que foi cancelado, o que ainda não foi recebido. Um XML esquecido ou importado duas vezes já muda o resultado.

## O que o sistema faz

- **Importa XML e ZIP** de notas e eventos do padrão nacional, sem duplicar, e guarda os originais.
- **Mostra o nome do tomador em toda nota**, na tela e nos arquivos exportados. Se o XML não traz o nome, aparece "NÃO INFORMADO NO XML".
- **Calcula os indicadores** de faturamento bruto e líquido, ISS, IRRF, INSS, PIS, COFINS, CSLL, IBS e CBS. Notas canceladas e substituídas ficam fora das somas.
- **Separa destacado de recolhido e emitido de recebido:** uma nota só conta como recebida depois da baixa.
- **Aponta o que conferir:** numeração com lacunas, retenções que não fecham, notas vencidas, variações de faturamento e concentração por cliente.
- **Exporta** relatórios em PDF e Excel, com o Excel completo em 8 abas.
- **Protege os dados:** login com perfis, registro de operações, backup automático e restauração conferida.

## Telas

| | |
|---|---|
| ![Dashboard](imagens/01-dashboard.png) Dashboard | ![Gráficos](imagens/12-graficos.png) Gráficos |
| ![Notas emitidas](imagens/02-notas.png) Notas emitidas | ![Detalhe da nota](imagens/03-nota.png) Detalhe da nota |
| ![Inteligência fiscal](imagens/09-inteligencia.png) Inteligência fiscal | ![Conciliação](imagens/08-conciliacao.png) Conciliação financeira |

Todas as imagens estão na [galeria](docs/telas.md).

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | React, TypeScript, Vite, Recharts |
| Servidor | Python 3.13, FastAPI |
| Banco de dados | SQLite |
| Documentos | lxml (XML), openpyxl (Excel), ReportLab (PDF) |
| Distribuição | Instalador para Windows (NSIS) e atualização assinada |

## Documentação

| Documento | Conteúdo |
|---|---|
| [Manual de uso](docs/manual.md) | Rotina, filtros, importação, conciliação e usuários |
| [Telas](docs/telas.md) | Galeria com a base fictícia |
| [Instalação e operação](docs/instalacao-e-operacao.md) | Instalar, atualizar, copiar e mudar de computador |
| [Acesso e atualizações](docs/acesso-e-atualizacoes.md) | Chave de acesso e entrega de versões |
| [Regras de cálculo](docs/regras-de-calculo.md) | Como cada número é obtido do XML |
| [Arquitetura](docs/arquitetura.md) | Componentes, decisões técnicas, dados e limites |
| [Segurança](docs/seguranca.md) | Acesso, perfis e proteção dos dados |
| [Testes e qualidade](docs/testes-e-qualidade.md) | O que é testado e o que ainda falta validar |
| [Histórico de versões](docs/historico-de-versoes.md) | Evolução do produto |

## Direitos

© 2026 Connectehcode. Todos os direitos reservados. Consulte [LICENSE](LICENSE).
