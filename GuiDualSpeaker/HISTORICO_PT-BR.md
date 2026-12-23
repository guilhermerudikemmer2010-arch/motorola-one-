# Gui Dual Speaker — histórico de versões

Projeto experimental para investigar a reprodução simultânea pelo alto-falante principal e pelo auricular do Motorola One (deen_sprout, Qualcomm MSM8953, Android 10).

## Estado geral

Nenhuma destas versões comprovou separação estéreo física L/R. Os ensaios de baixo nível confirmaram que os backends PRI_MI2S_RX e QUAT_MI2S_RX conseguem iniciar juntos em DAPM, mas isso não identifica por si só os transdutores físicos nem prova que um recebe L e o outro R.

Os ZIPs desta pasta são os pacotes originais arquivados para preservar o histórico. As versões 0.1.x foram consideradas tentativas de diagnóstico; 0.2.0 continua experimental e começa em modo somente monitoramento.

## Versões

### 0.1.0 — primeira beta experimental
- Tentava ativar a rota candidata SLIMBUS_0_RX junto ao caminho RX1 do auricular durante reprodução.
- A rota experimental vinha habilitada por padrão.
- O vínculo físico de SLIMBUS_0_RX com o auricular não foi comprovado.
- Arquivada como histórico; não é recomendada para instalação.

### 0.1.1 — Safe Beta
- Corrigiu o padrão para modo somente monitoramento.
- Exigiu duas opções explícitas para permitir a rota experimental SLIMBUS_0_RX.
- Melhorou a leitura e a restauração dos controles de dois canais.
- A rota ainda não tinha confirmação acústica.

### 0.1.2 — Speaker Minus 6 dB
- Manteve o modo somente monitoramento.
- Aplicava atenuação adicional de 6 dB somente à seção MEDIA do perfil externo, por overlay systemless.
- Não habilitava o auricular junto da mídia.
- Não deve ser interpretada como a versão de dois alto-falantes funcional.

### 0.2.0 — MI2S Route Test
- Abandonou a hipótese SLIMBUS_0_RX, herdada de outra plataforma.
- Baseou a tentativa nos backends PRI_MI2S_RX e QUAT_MI2S_RX observados no aparelho.
- Só considera elegível adicionar PRI quando QUAT já está ativo e PRI ainda está inativo.
- Exige EXPERIMENTAL_ROUTE=1 e CONFIRM_UNVERIFIED_ROUTE=1; ambos começam em 0.
- Faz verificação DAPM e tenta restaurar os valores capturados se a verificação falhar.
- Não altera ganhos, boost, volume digital, EAR_S, RDAC, OSPL ou registradores I²C.
- Ainda não comprova saída acústica simultânea nem separação L/R.

## Organização

Cada ZIP é guardado no diretório da própria versão. Os nomes e os bytes dos pacotes foram preservados; SHA-256 consta em SHA256SUMS.txt.
