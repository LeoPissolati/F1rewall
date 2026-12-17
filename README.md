# F1rewall · Interface TUN em C

Protótipo iniciado no processo seletivo do PATOS para estudar como um programa em espaço de usuário interage com a pilha de rede do Linux por meio de uma interface TUN.

O módulo [`tun.c`](tun.c) abre `/dev/net/tun`, usa `ioctl` com `TUNSETIFF` e configura a interface com o comando `ip`. O cabeçalho [`tun.h`](tun.h) expõe as duas funções. [`TUNinterface.c`](TUNinterface.c) registra o rascunho inicial.

## Estado do protótipo

A criação e configuração da interface estão implementadas como funções de um módulo. O executável, o processamento de pacotes, o roteamento e as regras de filtragem ainda estão pendentes.

No terminal Linux com compilador e cabeçalhos de desenvolvimento instalados, é possível compilar somente o módulo a partir da raiz do repositório. O comando gera um objeto, sem configurar a rede.

```sh
cc -Wall -Wextra -Wpedantic -c tun.c -o tun.o
```

Uma futura integração que execute a configuração da interface precisará de `iproute2`, suporte a TUN e permissões de administração de rede.
