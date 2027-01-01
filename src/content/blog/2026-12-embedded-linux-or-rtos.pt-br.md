---
slug: "embedded-linux-or-rtos"
title: "Linux embarcado ou RTOS: Uma receita simples pra decidir"
language: "pt-br"
translationKey: "embedded-linux-or-rtos"
publishedAt: "2026-12-28"
summary: "Um fluxograma e um script em Python pra escolher entre bare metal, RTOS, Linux embarcado e Linux com um microcontrolador."
tags: ["linux", "embedded-linux"]
category: "Linux"
colorToken: "#1793d1"
---

## A primeira decisão

Em [[2026-12-embedded-linux-journey.pt-br|Minha relação com o Linux embarcado]], contei como foi manter uma imagem Yocto para produtos industriais e trabalhar no software de switches que rodavam uma imagem Buildroot. Hoje trabalho com Linux embarcado e sistemas operacionais de tempo real (**RTOS**).

No começo de um projeto, quero saber qual arquitetura vale a pena prototipar. Uso os requisitos obrigatórios do produto pra filtrar as opções. Depois, testo a arquitetura escolhida na placa que pretendo usar.

A ideia do roteiro veio do primeiro capítulo de *Mastering Embedded Linux Programming*, terceira edição, de Frank Vasquez e Chris Simmonds. [Prévia da Packt](https://www.packtpub.com/en-gb/product/mastering-embedded-linux-programming-9781789530384)

Também vi uma publicação de uma conexão no LinkedIn que usava MMU, RAM, armazenamento e frequência do processador pra orientar a escolha do hardware. Perdi o link da publicação. Gostei da divisão porque ela ajuda a montar uma lista do que verificar na placa.

Eu acrescentaria os requisitos do produto antes de comparar placas. Quero saber quanto tempo o controle tem pra responder, quais serviços precisam rodar e o que precisa continuar funcionando quando o Linux reinicia.

## O fluxograma

Minha ordem inicial é bare metal, RTOS, Linux embarcado e Linux com um microcontrolador (MCU). Quando o produto precisa de software que depende do Linux pra rodar, começo pelo Linux embarcado. Se mais de uma opção atende aos requisitos, ajusto a ordem conforme o que a equipe consegue manter durante a vida do produto.

```mermaid
flowchart TB
    start["Anote os requisitos do produto"] --> known{"Os requisitos obrigatórios estão definidos?"}
    known -->|Não| inconclusive["Inconclusivo: identifique o que falta verificar"]
    known -->|Sim| linux{"O produto precisa de software que depende do Linux?"}
    linux -->|Não| all["Avalie bare metal, RTOS, Linux e Linux com MCU"]
    linux -->|Sim| pair["Avalie Linux e depois Linux com MCU"]
    linux -->|Não sei| inconclusive
    all --> fit{"A próxima opção atende a todos os requisitos obrigatórios?"}
    pair --> fit
    fit -->|Sim| prototype["Monte um protótipo e faça medições na placa"]
    fit -->|Não ou não sei| record["Anote o motivo ou o que falta verificar"]
    record --> more{"Ainda há opções?"}
    more -->|Sim| fit
    more -->|Não| unknown{"Alguma opção ficou sem verificação?"}
    unknown -->|Sim| inconclusive
    unknown -->|Não| redesign["Reveja o hardware ou os requisitos"]
```

Um requisito obrigatório tem um critério de aceitação. Se um serviço Linux existente precisa entrar no produto sem alterações, anote o serviço e suas dependências. Se um laço de controle tem prazo pra responder, defina o evento que inicia a contagem, o resultado que encerra a medição e o que acontece se o prazo estourar. A linguagem de programação e as ferramentas da equipe entram como preferências, a menos que o produto dependa delas.

| Entrada | O que eu anoto |
| --- | --- |
| Tempo de resposta | Intervalo máximo entre a entrada física e a saída, variação aceitável, carga e consequência de perder o prazo |
| Processamento | Vazão exigida ou tempo de processamento aceitável com a carga real do produto |
| RAM e armazenamento | RAM disponível pro software e espaço reservado pra imagem, atualizações e dados persistentes |
| Inicialização e consumo | Tempo da energização ou do despertar até a primeira ação útil e energia consumida num ciclo de trabalho representativo |
| Conectividade | Interfaces, protocolos, vazão e funções que precisam continuar operando sem rede |
| Aplicação | Ambientes de execução, bibliotecas, drivers e serviços necessários |
| Suporte à placa e vida útil | Revisão da placa, pacote de suporte à placa (BSP), estratégia de atualização e recuperação e responsável pela manutenção |

> Se um requisito pode eliminar uma opção, escreva o critério de aceitação antes de comparar placas.

## O que verifico em cada caminho

### Tempo de resposta e controle

Pra um sensor com uma só função e um laço de eventos simples, eu começaria com bare metal. Quando várias tarefas precisam de prioridades, esperam por eventos e têm pilhas próprias, eu testaria um RTOS. O Zephyr, por exemplo, tem escalonamento por prioridade e uma pilha de rede com uma API de sockets. [Escalonamento no Zephyr](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) · [Pilha de rede do Zephyr](https://docs.zephyrproject.org/latest/services/connectivity/networking/net-stack-architecture.html)

Se o produto exige Linux e dá pra executar o laço de controle no mesmo processador, eu mediria com **PREEMPT_RT**. Essa configuração permite preempção em mais trechos do kernel e passa a maior parte do tratamento de interrupções pra threads. O `rtla timerlat` ajuda a investigar a latência no tratamento da interrupção do temporizador e na execução da thread. Pra avaliar o laço, eu mediria também o tempo da entrada física até a saída sob carga. [Como o PREEMPT_RT funciona](https://docs.kernel.org/core-api/real-time/theory.html) · [Ferramenta de medição de latência](https://docs.kernel.org/tools/rtla/rtla-timerlat-top.html)

Se o controle precisa continuar durante uma reinicialização do Linux, eu consideraria passar o laço pro MCU e deixar a interface e a rede no Linux. O MCU precisa controlar suas próprias entradas e saídas, lidar com comandos vencidos e saber o que fazer quando perde a comunicação.

Num projeto, eu e minha equipe usamos o U-Boot pra atribuir funções diferentes aos núcleos. Em plataformas compatíveis, o U-Boot pode iniciar um processador remoto durante o boot, e o Linux também pode controlar um núcleo remoto com `remoteproc`. Se o controle precisa sobreviver a uma reinicialização do Linux, eu verificaria quem controla o reset e testaria o que acontece com o outro núcleo durante o reinício. [Processadores remotos no U-Boot](https://docs.u-boot.org/en/latest/usage/cmd/rproc.html) · [Subsistema de processadores remotos do Linux](https://docs.kernel.org/6.2/staging/remoteproc.html) · [Configurações OpenAMP da AMD](https://docs.amd.com/r/2024.1-English/ug1186-zynq-openamp-gsg/Components-in-OpenAMP)

### Processador, memória e armazenamento

Eu verifico a **MMU** (unidade de gerenciamento de memória) depois de entender o que a aplicação precisa. O Linux roda em alguns alvos sem MMU, com restrições no mapeamento de memória e na criação de processos. Pra considerar Linux numa placa assim, eu verificaria se a aplicação e suas bibliotecas funcionam dentro dessas restrições. [Documentação do kernel sobre Linux sem MMU](https://docs.kernel.org/next/admin-guide/mm/nommu-mmap.html)

Quando pesquisei como instalar o OpenWrt nos [[2026-11-low-cost-homelab-setup.pt-br|roteadores Xiaomi do meu homelab]], uma referência foi o anúncio do OpenWrt 21.02.0. Ele indicava um mínimo de **8 MB de flash e 64 MB de RAM** pra rodar a imagem padrão daquela versão. [Anúncio do OpenWrt 21.02](https://lists.openwrt.org/pipermail/openwrt-announce/2021-September/000021.html)

Em uma apresentação de 2013, a Bootlin mostrou uma configuração do Buildroot com BusyBox e uma toolchain Linaro com glibc. O sistema de arquivos raiz ocupava 3,1 MB sem compressão. [Medições da Bootlin com Buildroot](https://bootlin.com/pub/conferences/2013/elc/buildroot-showcase/buildroot-slides.pdf#page=1)

Pra dimensionar o processador, eu usaria a frequência como dado de catálogo. Na placa, eu mediria a vazão ou o tempo de resposta com o software do produto, na carga que ele terá em operação. Um benchmark de CPU como o CoreMark ajuda a comparar núcleos sob a mesma carga de teste. [CoreMark, da EEMBC](https://www.eembc.org/coremark/)

Num gateway sem interface gráfica, eu mediria a RAM com o tráfego e os serviços ativos. Num produto com tela, incluiria os buffers de vídeo e mediria com a interface e os demais serviços rodando juntos.

O mapa de partições reserva espaço pra cada parte do sistema.

- Arquivos de inicialização e sistema de arquivos raiz.
- Aplicação, se estiver em uma partição própria.
- Logs e dados persistentes.
- Recuperação, os dois slots se a atualização for A/B e o espaço necessário pra armazenar temporariamente a atualização, se houver. [Cenários de atualização do RAUC](https://rauc.readthedocs.io/en/latest/scenarios.html)

### Suporte à placa

Também verifico se o BSP dá suporte aos periféricos que o produto vai usar. Numa placa com Linux, olho se consigo compilar e manter o bootloader, o kernel, o device tree e os drivers. Quero saber quem vai cuidar das correções e como recuperar o equipamento se uma atualização falhar. [Guia de BSP do Yocto Project](https://docs.yoctoproject.org/6.0/bsp-guide/bsp.html)

## Quatro produtos no fluxograma

São escolhas de protótipo pra produtos hipotéticos.

| Produto | Primeiro protótipo | O que poderia mudar a escolha |
| --- | --- | --- |
| Registrador de temperatura a bateria com temporizador e armazenamento local | Bare metal. Acordar, amostrar, gravar e voltar ao modo de baixo consumo. | Medir a energia por ciclo e verificar se uma gravação lenta ainda deixa tempo pra próxima amostra. |
| Controlador de bancada com um laço periódico e uma tarefa de diagnóstico | RTOS. Dar prioridade ao laço e tirar o diagnóstico do caminho da resposta. | Medir o tempo da entrada até a saída sob carga de interrupções e com o diagnóstico ativo. |
| Gateway de rede que precisa rodar um serviço Linux existente | Linux embarcado. Manter o serviço e suas dependências. | Medir o pico de RAM e a vazão durante reconexões e testar uma atualização interrompida. |
| Bancada de teste com interface em Linux e aquisição que precisa continuar enquanto o Linux reinicia | Linux com MCU. O MCU faz a aquisição e guarda as amostras durante a interrupção. | Reiniciar o Linux durante a aquisição e verificar a sequência das amostras, a capacidade do buffer e a retomada da comunicação. |

## Um script em Python

Salve como `receita.py` e execute `python3 receita.py`.

Pra cada opção, eu informo se ela atende aos requisitos e por quê. A justificativa pode ser uma medição ou a ausência de um driver. Se ainda falta evidência, a opção fica em aberto. A primeira que atende aos requisitos vai pra bancada.

```python
def perguntar(pergunta):
    while True:
        resposta = input(f"{pergunta} [sim/não/não sei] ").strip().lower()
        if resposta in {"sim", "não", "não sei"}:
            return resposta
        print("Digite sim, não ou não sei.")


def escolher():
    if perguntar("Os requisitos obrigatórios estão definidos?") != "sim":
        print("Inconclusivo. Anote os requisitos que faltam.")
        return

    precisa_linux = perguntar("O produto precisa de software que depende do Linux?")
    if precisa_linux == "não sei":
        print("Inconclusivo. Verifique as dependências da aplicação.")
        return

    opcoes = ["Linux embarcado", "Linux com MCU"]
    if precisa_linux == "não":
        opcoes = ["Bare metal", "RTOS", *opcoes]

    pendentes = []
    for opcao in opcoes:
        resultado = perguntar(f"{opcao}: atende a todos os requisitos obrigatórios?")
        motivo = ""
        while not motivo:
            motivo = input("Qual é a evidência ou o que falta verificar? ").strip()
        print(f"{opcao}: {resultado}. {motivo}")

        if resultado == "sim":
            print(f"Monte um protótipo com {opcao} e faça medições na placa.")
            return
        if resultado == "não sei":
            pendentes.append(opcao)

    if pendentes:
        print("Inconclusivo. Falta verificar: " + ", ".join(pendentes) + ".")
    else:
        print("Nenhuma opção atende aos requisitos. Reveja o hardware ou os requisitos.")


if __name__ == "__main__":
    escolher()
```

## Conclusão

Faço medições na placa quando a escolha depende de tempo de resposta, inicialização, consumo, folga de recursos ou comportamento sob falha. Uso a revisão de hardware, a imagem e os periféricos previstos pro produto. No teste, combino as cargas que podem ocorrer ao mesmo tempo em operação. Se há um prazo, registro o maior atraso observado e em quais condições ele ocorreu.

Pra demonstrar que o sistema sempre cumpre um prazo rígido nas condições previstas, preciso justificar um limite superior pro tempo de resposta. Também documento como o produto reage se essas condições deixarem de valer. [Estudo de Wilhelm e coautores sobre análise de tempo de execução](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/1257.pdf#page=2)

Anoto por que escolhi o protótipo e qual resultado me faria voltar pro fluxograma.
