# Lab de troubleshooting: "o sistema está lento"

Laboratório prático de suporte e infraestrutura: investigar um chamado de lentidão em um
servidor Linux fictício, identificar a causa raiz, definir a ação corretiva e documentar tudo
como um analista faria em um incidente real.

> **Aviso:** o cenário é **fictício e simulado**. As saídas de `uptime`, `top`, `free`, `df`,
> `ps`, `du` e `systemctl` são arquivos de texto reproduzidos por funções de shell, e os logs
> foram gerados para o exercício. Nenhum comando destrutivo é executado.

## Objetivo
Praticar um método de investigação em ordem: **carga → CPU → memória → processo → disco → log → ação**.

## Habilidades exercitadas
Linux (monitoramento de recursos, processos, disco), análise de logs com `grep`/`tail`/`awk`,
`systemd`, raciocínio de causa raiz e documentação técnica (relatório de incidente e post-mortem).

## Estrutura
```
.
├── cenario/
│   ├── chamado.txt        # chamado aberto pelo usuário
│   ├── saidas/            # saídas "capturadas" dos comandos do servidor
│   └── logs/              # app.log e relatorio.log
├── simulador/simular.sh   # faz os comandos mostrarem o servidor do chamado
└── docs/
    ├── 01-investigacao.md # passo a passo da investigação
    ├── 02-post-mortem.md  # relatório final do incidente
    └── 03-comandos.md     # o que cada comando responde
```

## Como executar
```bash
git clone <url-do-repositorio> && cd <pasta>
cat cenario/chamado.txt
source simulador/simular.sh
