# Instalação e operação

[Voltar ao início](../README.md)

O instalador é de uso interno e não é distribuído aqui.

**Requisitos:** Windows 10 ou 11 de 64 bits, Google Chrome e cerca de 500 MB livres. Não é preciso instalar programas adicionais, nem ter senha de administrador do Windows. A internet só é usada para baixar o instalador e, se você quiser, para verificar cancelamentos e receber versões novas.

## Instalar

1. Baixe `Instalar-Fiscal-Control.msi` do repositório privado de versões.
2. Execute o arquivo e aguarde a barra de progresso. Se uma versão anterior estiver aberta, ela é fechada sozinha.
3. No fim, o sistema abre no navegador. Depois, use o atalho **Fiscal Control** na área de trabalho.
4. Na primeira tela, crie o administrador e informe o CNPJ da empresa emitente.

| Item | Local |
|---|---|
| Programa | `%LOCALAPPDATA%\Programs\Fiscal-Control` |
| Dados | `%USERPROFILE%\Fiscal-Control-Dados` |

Atualizar, reinstalar ou desinstalar o programa não apaga a pasta de dados.

## Se o Windows mostrar um aviso

O instalador não tem assinatura digital comercial, e isso pode gerar dois avisos diferentes:

- **"O Windows protegeu o computador"**: clique em **Mais informações** e **Executar assim mesmo**.
- **Vírus ou ameaça detectada**: não libere o arquivo. Anote o nome da ameaça em **Segurança do Windows > Proteção contra vírus e ameaças > Histórico de proteção** e peça a conferência.

## Atalhos do menu Iniciar

| Atalho | O que faz |
|---|---|
| Fiscal Control | Abre o sistema. Se já estiver aberto, só mostra a tela. |
| Encerrar o Fiscal Control | Encerra o serviço local. Fechar o Chrome não encerra. |
| Fazer backup | Faz um backup sem precisar entrar no sistema. |
| Redefinir senha | Cria nova senha para um usuário que esqueceu a dele. |

Para remover o programa, use **Configurações do Windows > Aplicativos > Fiscal Control > Desinstalar**. Os dados são mantidos.

Para abrir o sistema ao ligar o computador, pressione `Windows + R`, digite `shell:startup` e copie para essa pasta o atalho **Fiscal Control** da área de trabalho.

## Mudar de computador

Faça um backup, instale no computador novo, crie um administrador provisório e use **Backup > Trazer backup de outro local** e **Restaurar**.

## Problemas comuns

| Situação | O que fazer |
|---|---|
| "a pasta runtime nao foi encontrada" | O programa está incompleto. Execute o instalador de novo: os dados são preservados. |
| "o sistema não iniciou" | Veja `logs\sistema.log`, na pasta de dados. O antivírus pode ter bloqueado `runtime\python\pythonw.exe`. |
| O endereço mudou de 8765 para outro número | Outro programa usava a porta. O sistema escolheu uma livre sozinho. |
| Abriu em outro navegador | O Chrome não foi encontrado. Instale-o ou acesse o endereço mostrado na janela. |

## Backup

Cada backup é um arquivo ZIP na pasta `backups` dos dados do sistema (o caminho completo aparece na tela **Backup**), com o banco de dados, todos os XMLs originais, a logomarca e as configurações.

### Fazer um backup

- **Pelo sistema:** menu **Backup > Fazer backup agora**.
- **Sem abrir o sistema:** atalho **Fazer backup** no menu Iniciar (ou `BACKUP_SISTEMA.bat`).

### Backup automático

Vem ligado, diário, às 12:00. Mude a periodicidade e o horário em **Configurações**. Se o sistema estiver fechado no horário, o backup é feito na próxima abertura depois do prazo. O sistema precisa estar aberto para o backup automático rodar.

### Conferência

Todo backup é conferido assim que é gravado. Para conferir um antigo, use **Validar**: o sistema verifica cada arquivo e a integridade do banco.

### Cuidados

- O sistema nunca apaga backups antigos. Se quiser liberar espaço, apague você mesmo na pasta.
- Copie os backups para um pendrive, outro computador ou nuvem. Um backup no mesmo disco não protege contra defeito ou roubo.
- O arquivo contém dados fiscais e não é criptografado. Guarde em local de acesso restrito.

## Restauração

Restaurar troca todos os dados atuais pelos do backup. O que foi lançado depois da data do backup deixa de aparecer. Só o administrador pode restaurar.

### Passo a passo

1. Abra **Backup**. Se o arquivo estiver em outro lugar, use **Trazer backup de outro local**.
2. Clique em **Restaurar** na linha do backup. O sistema confere o arquivo e recusa se houver algo corrompido.
3. Leia o aviso, digite `RESTAURAR` e confirme.
4. Entre de novo. Valem os usuários e senhas que existiam na data do backup.

### Se restaurou o backup errado

Antes de cada restauração, o sistema guarda o estado atual em um arquivo terminado em `antes-de-restaurar`. Restaure esse arquivo para voltar.

### Se não lembrar a senha da época

Use o atalho **Redefinir senha** no menu Iniciar (ou `REDEFINIR_SENHA.bat`).
