# Manual de uso

[Voltar ao início](../README.md)

## Rotina sugerida

1. Baixe no Emissor Nacional os XMLs das notas do período e os XMLs dos eventos de cancelamento e substituição.
2. Em **Importação de XML**, arraste os arquivos, o ZIP ou a pasta inteira e clique em **Importar**.
3. Em **Inteligência fiscal**, veja os alertas de prioridade alta.
4. Em **Conciliação financeira**, informe as datas previstas e registre as baixas.
5. Exporte os relatórios do mês.

## Filtros

A barra de filtros é a mesma em todos os módulos e continua valendo quando você muda de tela. A busca por nome aceita parte do nome e ignora acentos: "associacao" encontra "Associação". **Mais filtros** mostra datas, competência, número, município, UF, serviço, NBS, valores, ISS, retenções, tributo e recebimento. O filtro de município e UF procura no tomador, no local da prestação e no de incidência.

**Exportar** gera PDF ou Excel da tela, ou o Excel completo com 8 abas, com os filtros ou com todas as notas. Uma cópia de cada arquivo fica na pasta `relatorios`.  PDFs com milhares de notas podem levar cerca de um minuto; filtre por período para agilizar.

## Importação

- Reimportar um arquivo não duplica a nota: a chave de acesso é o identificador.
- Se a mesma chave vier com conteúdo diferente, a nota é atualizada, e baixas e classificações são mantidas.
- Um evento importado antes da nota fica guardado e é aplicado quando a nota chegar.
- Notas de homologação são guardadas, mas não entram no faturamento.
- Arquivos com erro aparecem com o motivo e podem ser reprocessados.
- São lidas somente NFS-e do padrão nacional. Notas de leiaute municipal antigo (ABRASF) são recusadas com aviso.

## Cancelamentos e substituições

O caminho correto é importar o XML do evento. Uma nota que cita outra como substituída já marca a original. Sem o XML do evento, abra a nota, aba **Eventos**, e registre manualmente. Isso só muda o controle interno, não envia nada ao Emissor Nacional, e pode ser desfeito.

## Conciliação

Clique em **Dar baixa** ou abra a nota na aba **Recebimento**. São aceitas várias baixas parciais. A nota vencida é a que tem data prevista passada e saldo em aberto. Em **Configurações** dá para definir um prazo padrão, usado quando a nota não tem data prevista. Divergências são valores recebidos acima do líquido ou ligados a nota cancelada.

## Serviços e classificações

Use **Cadastrar a partir das notas** para criar os serviços com os códigos dos XMLs. Depois defina centro de custo, projeto e departamento no serviço: as notas ligadas a ele herdam. Para classificar várias notas de uma vez, marque-as em **Notas emitidas**.

## Usuários

| Perfil | Pode |
|---|---|
| Administrador | Tudo, inclusive usuários, configurações, registros e restauração |
| Fiscal | Importar, registrar eventos, classificar, fazer backup e exportar |
| Financeiro | Baixas, previsões, classificação e exportação |
| Consulta | Ver e exportar |

Cinco senhas erradas bloqueiam o usuário por 15 minutos. A tela bloqueia por inatividade no tempo definido em **Configurações**. Em **Registros** ficam os acessos e as operações.

## Nome e logomarca

Em **Configurações**, preencha **Nome da empresa** e, se quiser, a descrição. Eles aparecem no menu, nos PDFs e no Excel.

Em **Configurações > Logomarca**, envie o arquivo oficial em PNG ou JPG. Ele aparece na entrada, no menu, nos PDFs e no Excel, sem alteração.
