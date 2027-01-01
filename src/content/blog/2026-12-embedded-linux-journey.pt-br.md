---
slug: "embedded-linux-journey"
title: "Minha relação com o Linux embarcado"
language: "pt-br"
translationKey: "embedded-linux-journey"
publishedAt: "2026-12-17"
summary: "Minha trajetória da eletrônica na infância ao desenvolvimento de produtos com Linux embarcado, Yocto, Buildroot, minha bancada em casa e conselhos para começar."
tags: ["linux", "embedded-linux", "yocto", "buildroot"]
category: "Linux"
colorToken: "#1793d1"
---

No post [[2026-11-linux-desktop-journey.pt-br|Do Windows ao Omarchy]], contei como o Linux virou meu sistema de uso diário. No trabalho, minha relação com o Linux passa pelo desenvolvimento de sistemas embarcados.

No mundo dos embarcados, aprendi a construir o sistema operacional junto com o produto. Isso muda bastante a forma como penso em software, principalmente quando preciso conhecer as limitações do hardware e manter aquele sistema funcionando em campo por anos.

## Antes do Linux, o "engenheirês"

Quando eu tinha uns dez anos, tinha o costume de desmontar praticamente tudo que ganhava e que tivesse alguma eletrônica dentro. Carrinhos, caixas de som, o que estivesse ao meu alcance.

Uma das minhas invenções favoritas da época foi um carrinho de controle remoto com som. Eu tinha uma caixinha que tocava música de um pendrive, desmontei a caixa e, com os poucos recursos que tinha, adaptei seus componentes ao carrinho.

Foi ali que começou meu interesse por engenharia. Eu queria entender como os aparelhos funcionavam e o que conseguiria fazer combinando as peças que tinha em mãos.

## Meu primeiro contato profissional

Tive meu primeiro contato profissional com Linux embarcado trabalhando em produtos industriais. Foi uma verdadeira escola.

Na época, trabalhava com processadores da família **i.MX 6**, especificamente o i.MX 6Solo e o i.MX 6DualLite, em módulos da Toradex. A imagem do Linux era construída com o **Yocto Project** e, por um bom tempo, o trabalho consistia em manter uma imagem já existente.

Quando começamos uma nova linha de produtos com suporte a contêineres, precisei, junto com a equipe, construir uma nova imagem. A Toradex estava lançando o Torizon naquela época, e nós trabalhamos na adaptação do sistema às necessidades do produto.

Alguns dos assuntos com que tive contato durante aquele trabalho:

- *BSP* (Board Support Package), o conjunto de componentes e configurações necessários para suportar o hardware.
- Configuração e customização do kernel, incluindo preempção e módulos.
- *Device trees*, que descrevem o hardware para o kernel.
- Atualizações de software OTA (Over-the-Air).
- Suporte à execução de aplicações em contêineres.

A [documentação do kernel sobre Device Tree](https://docs.kernel.org/devicetree/usage-model.html) é uma boa referência para entender como o Linux recebe a descrição dos periféricos de uma placa.

Em outra experiência profissional, passei a trabalhar com software de switches que rodavam uma imagem Linux construída com o **Buildroot**. Apesar de atuar principalmente na aplicação, precisava entender o funcionamento do sistema que a executava.

Hoje trabalho com Linux embarcado e RTOS (sistemas operacionais de tempo real) em diferentes aplicações.

## O Linux do desktop e o embarcado

A inicialização do sistema ajuda a entender a diferença. Compare o boot de um PC x86 com UEFI ao de um equipamento ARM com U-Boot.

```mermaid
flowchart TB
    subgraph desktop["Desktop x86"]
        A["UEFI"] --> B["Bootloader"]
        B --> C["Kernel Linux"]
        C --> D["Rootfs e init"]
        D --> E["Serviços e sessão gráfica"]
    end
    subgraph embedded["Embarcado ARM"]
        F["Boot ROM do SoC"] --> G["U-Boot"]
        G --> H["Kernel Linux + Device Tree"]
        H --> I["Rootfs e init"]
        I --> J["Serviços e aplicação do produto"]
    end
```

Os dois caminhos convergem no kernel e na inicialização do espaço de usuário. A sequência exata depende da plataforma e da configuração escolhida.

No desenvolvimento de um equipamento embarcado, estas decisões fazem parte do projeto desde o início.

| Aspecto | Desktop | Produto embarcado |
| --- | --- | --- |
| Hardware | Diversos modelos e periféricos | Plataforma definida para o produto |
| Recursos | Uso geral | Orçamento de CPU, memória e armazenamento |
| Boot | Sessão do usuário | Disponibilidade da aplicação |
| Atualização | Distribuição e pacotes | Estratégia de atualização e recuperação em campo |
| Ciclo de vida | Evolução da distribuição | Prazo de suporte do produto |
| Segurança | Proteção do ambiente do usuário | Proteção do dispositivo, interfaces e atualização |

Essa é uma comparação entre casos típicos. As exigências de uma aplicação industrial, por exemplo, podem ser bem diferentes das de um dispositivo multimídia.

Eu considero a manutenção em campo uma das partes mais importantes desse trabalho. Antes de liberar uma atualização, vale pensar no que acontece se a energia acabar durante a instalação. Como recuperar o dispositivo? Como distribuir correções de segurança durante toda a vida útil do produto?

## As ferramentas

O **Yocto Project** e o **Buildroot** são duas ferramentas que vale conhecer. Com o Yocto, você organiza configurações, receitas e camadas para produzir imagens Linux customizadas. O [Buildroot](https://buildroot.org/downloads/manual/manual.html) automatiza a geração do sistema de arquivos raiz, do kernel, do bootloader e da cadeia de compilação cruzada, conforme a configuração escolhida.

Eu começaria pelos fundamentos que aparecem nos dois ambientes:

- *Cross-compilation*, ou compilação cruzada, para gerar executáveis para a arquitetura do dispositivo a partir da máquina de desenvolvimento.
- O funcionamento do bootloader e a passagem de parâmetros ao kernel.
- A configuração do kernel e o carregamento de drivers.
- A estrutura do *rootfs* (sistema de arquivos raiz), bibliotecas e processo de inicialização.
- O uso de interfaces de depuração, como console serial e logs do kernel.

O [QEMU](https://www.qemu.org/) também é uma opção para estudar parte desse processo antes de ir para uma placa física. Tenho inclusive uma ferramenta pública, o [qemulab](https://github.com/JonathanTSilva/qemulab), que mencionei no post sobre desktop.

## Meu laboratório em casa

Na parte direita da minha mesa fica a bancada de embarcados que mencionei no post [[2026-11-low-cost-homelab-setup.pt-br|Meu setup 'quase' baixo-custo]].

Uso uma placa de rede separada no PC, ligada a um switch de cinco portas, para acessar os equipamentos da bancada. Ali tenho CLPs, switches industriais, placas de desenvolvimento e kits, dependendo do que estou trabalhando no momento.

## Por onde começar

Minha recomendação é começar construindo uma imagem pequena com Buildroot. Escolha uma placa suportada ou uma máquina virtual no QEMU e tente passar por estas etapas.

1. Gere a imagem e acompanhe a inicialização pelo console.
2. Escreva um programa simples, compile para a arquitetura de destino e execute.
3. Inclua o programa na imagem e configure sua inicialização automática.
4. Altere uma configuração do kernel e compare o resultado.
5. Refaça o processo com Yocto e entenda como as receitas e as camadas organizam a construção do sistema.

Também recomendo o livro [[mastering-embedded-linux-development.pt-br|Mastering Embedded Linux Development]], de Frank Vasquez e Chris Simmonds, na quarta edição. É uma referência prática para quem quer conhecer a construção, a depuração e a implantação de sistemas Linux embarcados.

## Conclusão

Meu interesse começou desmontando brinquedos e tentando entender como funcionavam. Hoje, boa parte desse interesse está em entender como os componentes de um sistema Linux se encaixam para que uma aplicação funcione no hardware ao qual se destina.

Pra quem quer entrar na área, construir uma imagem e acompanhar o sistema desde o boot até a execução da própria aplicação é um ótimo começo.
