# Manual de uso

[Voltar ao início](../README.md)

## Rotina sugerida

1. Baixe no Emissor Nacional os XMLs das notas do período.
2. Em **Importação de XML**, arraste os arquivos, o ZIP ou a pasta inteira e clique em **Importar**.
3. Em **Canceladas e substituídas**, conecte o token e clique em **Verificar cancelamentos**.
4. Em **Inteligência fiscal**, veja os alertas de prioridade alta.
5. Em **Conciliação financeira**, informe as datas previstas e registre as baixas.
6. Exporte os relatórios do mês.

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

## Buscar as notas com o certificado

Com o token (ou certificado instalado no Windows) da empresa, o sistema busca na base oficial da NFS-e as notas que a empresa emitiu e os cancelamentos, sem precisar baixar XML.

1. Na primeira vez, o administrador abre **Configurações > Certificado da empresa**, clica em **Procurar certificado** e escolhe o da empresa.
2. Em **Importação de XML**, clique em **Buscar notas** e digite o PIN na janela do token, se ela aparecer.

A primeira busca percorre todo o histórico disponível e pode demorar. As seguintes trazem só o que é novo. Notas já importadas não são duplicadas, e notas recebidas de fornecedores não entram no sistema.

Depois da primeira busca completa, o sistema repete a busca uma vez por dia, quando estiver aberto e com o token conectado. O programa do token pode pedir o PIN. Para desligar, use **Configurações > Busca automática de notas**.

## Cancelamentos e substituições

O XML da nota não muda quando ela é cancelada: o cancelamento fica em um registro separado, chamado evento. Por isso, uma nota cancelada depois da importação continua como autorizada até ser verificada.

**Buscar notas** já traz os cancelamentos. Para conferir também as notas que foram importadas por arquivo:

1. Conecte o token da empresa (e-CNPJ) ao computador. Um certificado instalado no Windows também serve.
2. Na primeira vez, o administrador abre **Configurações > Certificado da empresa**, clica em **Procurar certificado** e escolhe o da empresa.
3. Em **Canceladas e substituídas**, clique em **Verificar cancelamentos** e digite o PIN na janela do token, se ela aparecer. A janela pode abrir atrás do navegador.

O sistema consulta cada nota autorizada na base oficial da NFS-e e registra os cancelamentos e as substituições que encontrar. É preciso internet. O sistema não guarda o certificado nem o PIN. Repita a verificação sempre que quiser, por exemplo antes de fechar o mês.

**Atenção:** errar o PIN várias vezes bloqueia o token. Se der erro, confira o PIN antes de tentar de novo.

O XML do evento também pode ser importado, se você tiver. Uma nota que cita outra como substituída já marca a original. Sem nenhuma dessas opções, abra a nota, aba **Eventos**, e registre manualmente. Isso só muda o controle interno, não envia nada ao Emissor Nacional, e pode ser desfeito.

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

## Acesso por outros computadores

Outras pessoas da mesma rede podem usar o sistema pelo navegador, sem instalar nada.

1. No computador onde o sistema está instalado, abra **Configurações > Acesso por outros computadores** e clique em **Ligar acesso pela rede**.
2. Se o Windows perguntar, permita o acesso em redes privadas. Isso pode pedir a senha de administrador do Windows.
3. Em **Configurações > Usuários**, crie um usuário para cada pessoa.
4. Nos outros computadores, abra no navegador o endereço que aparece na tela.

O computador do sistema precisa estar ligado e com o sistema aberto. Prefira o endereço com o nome do computador, porque o número pode mudar.

Se os outros computadores não conseguirem abrir, o Firewall do Windows pode estar bloqueando. Peça a quem administra a rede para liberar a porta mostrada no endereço, em TCP, só para a rede local.

Se aparecer "Acesso não permitido" para alguém do escritório, abra a mesma tela no computador do sistema: o endereço estará em **Computadores barrados**. Clique em **Permitir** só se reconhecer quem tentou. Isso acontece, por exemplo, com VPN.

Outros acessos de fora da rede do escritório são recusados. A conexão dentro da rede não é criptografada: não use em Wi-Fi de visitantes. Escolher certificado, restaurar backup e instalar versões só funcionam no computador do sistema.

### Usar o token no computador de cada pessoa

Quem tem o token no próprio computador pode buscar notas e verificar cancelamentos por ele. O PIN é digitado só ali e não passa pela rede.

1. No computador do sistema, ligue o acesso pela rede e crie um usuário para a pessoa, com o perfil **Fiscal**.
2. No computador da pessoa, instale o Fiscal Control com o mesmo instalador e conecte o token.
3. Na tela **Primeiro acesso**, não crie o administrador: clique em **Usar só o token deste computador**.
4. Informe o endereço do sistema, o usuário e a senha dela, clique em **Procurar o token**, escolha o certificado e clique em **Ligar ao sistema**.
5. Daí em diante, o atalho **Fiscal Control** desse computador abre o sistema do outro. Entre com o mesmo usuário e use **Buscar notas** normalmente.

O token só é usado por quem o ligou e no computador dessa pessoa. O administrador vê e retira os tokens em **Configurações > Tokens em outros computadores**. A busca automática diária continua usando só o certificado escolhido no computador do sistema. Se nada acontecer, abra `http://localhost:8765` no computador da pessoa: a tela mostra se ele está ligado ao sistema e o motivo da falha.

## Nome e logomarca

Em **Configurações**, preencha **Nome da empresa** e, se quiser, a descrição. Eles aparecem no menu, nos PDFs e no Excel.

Em **Configurações > Logomarca**, envie o arquivo oficial em PNG ou JPG. Ele aparece na entrada, no menu, nos PDFs e no Excel. As margens vazias em volta do desenho são ignoradas na exibição; o arquivo enviado não é alterado. Na tela, o logo aparece branco sobre o fundo azul; para ver as cores originais, mude **Configurações > Logomarca na tela**. Nos PDFs e no Excel, as cores são sempre as originais.
