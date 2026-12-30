# 01 — Home Lab e Acesso SSH

## Objetivo

Montar um servidor Linux dedicado em casa e acessá-lo remotamente com segurança, como base para os próximos projetos de infraestrutura e sustentação.

## Ambiente

- Dell Vostro com Ubuntu Server (i3 8ª geração, 4 GB RAM, SSD 250 GB)
- Acesso por SSH a partir da máquina principal, com autenticação por chave

## Verificação do servidor

```bash
hostnamectl   # identificação do sistema
uname -a      # kernel e arquitetura
uptime        # tempo ligado e carga
df -h         # uso de disco
free -h       # uso de memória
ip a          # interfaces e IPs
```

## Incidente: conexão SSH recusada

- **Sintoma:** `permission denied` ao conectar; o IP retornado era `127.0.1.1`.
- **Diagnóstico:** `127.0.1.1` é loopback, não o IP da rede local. Com `hostname -I` identifiquei o IP correto. O erro de permissão era o usuário: eu usava o da máquina principal, não o do servidor.
- **Correção:** conectar com o usuário do servidor e configurar autenticação por chave SSH.
- **Validação:** login direto por chave, sem senha.

## Exercício: processos e sinais

- Processo `sleep` em background, listado com `jobs -l`, parado, retomado com `SIGCONT`, estado `S` confirmado e encerrado com `SIGTERM`.
- Conceitos: `fork` (clone com copy-on-write), `exec` (substituição do programa), `wait/waitpid` (coleta do status, sem zumbis).
