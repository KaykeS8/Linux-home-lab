# Linux Home Lab

Laboratório pessoal de Linux e infraestrutura, onde pratico administração de servidores, sustentação e troubleshooting em ambiente seguro, documentando cada projeto e incidente.

## Ambiente

- **Servidor:** notebook Dell Vostro reaproveitado como servidor dedicado
- **Sistema:** Ubuntu Server
- **Hardware:** Intel Core i3 de 8ª geração, 4 GB de RAM, SSD de 250 GB
- **Acesso:** SSH a partir da máquina principal, com autenticação por chave

## Projetos

| Pasta | Projeto | O que demonstra |
|---|---|---|
| `01-home-lab-ssh` | Home lab e acesso SSH | Servidor dedicado, SSH por chave, diagnóstico de conexão |
| `02-systemd-nginx` | Serviços com systemd e Nginx | `systemctl`, `journalctl`, chamado "a página caiu" |
| `03-usuarios-permissoes` | Usuários, grupos e permissões | Administração de acessos, simulação de chamados |
| `04-healthcheck-shell` | Checklist de saúde em Shell | Script de monitoramento de CPU, memória e disco |
| `05-logs-diagnostico` | Logs e diagnóstico | Análise de falhas com `journalctl` e `grep` |
