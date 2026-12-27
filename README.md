# Jarvis

**Assistente de voz em português que roda no próprio computador.**

🔗 **[Ver a apresentação completa no portfólio](https://lucaspacifico0.github.io/Portfolio/projetos/jarvis.html)**

![Respondendo](imagens/tarde.webp)

*Respondendo. A esfera reage à fala enquanto o painel mostra tarefas, agenda e treinos.*

> Este repositório é uma **vitrine**: apresenta o projeto e não contém o código-fonte.
>
> As telas usam dados fictícios.

## Sobre o projeto

A ideia começou com uma pergunta simples: dá para usar o computador falando, em português, sem pagar assinatura e sem mandar a minha voz para um servidor?

O Jarvis é a resposta. Ele fica ligado em segundo plano, escuta quando é chamado, faz o que foi pedido e responde em voz alta.

| | |
|---|---|
| **Papel** | Projeto pessoal, criado com o Claude |
| **Onde roda** | Mac e Windows |
| **Privacidade** | O áudio não é gravado nem enviado |
| **Situação** | Em uso no Mac, em evolução |

## O que ele faz

- **Abre tudo por voz:** Projetos, sites e os aplicativos instalados na máquina.
- **Mãos livres:** Digita por ditado, clica, rola a página e troca de janela.
- **Resumo do dia:** Às 7h, conta em voz alta o que tem na agenda, nas tarefas e nos treinos.
- **Tarefas, lembretes e foco:** Anota, lembra na hora certa e controla blocos de concentração.
- **Agenda e e-mail:** Leitura opcional, sem permissão para apagar ou enviar nada.
- **Painel que reage:** Uma esfera em 3D se move com a voz, e um anel de 24 horas mostra o dia.

## Telas

### Ouvindo, de manhã

O começo do dia, com o resumo pronto para ser lido em voz alta.

![Ouvindo, de manhã](imagens/manha.webp)

## Como funciona

1. **Ouvir:** O microfone só vira comando depois que o Jarvis é chamado.
2. **Entender:** A fala vira texto e a inteligência local descobre a intenção.
3. **Fazer:** O pedido vira uma ação no computador, dentro de uma lista do que é permitido.
4. **Responder:** O Jarvis confirma em voz alta e atualiza o painel.

## Tecnologia

| Parte | O que usa |
|---|---|
| Escuta | Whisper, rodando no computador |
| Voz | Kokoro, em português |
| Inteligência | Modelos locais com Ollama |
| Dados | SQLite, no próprio computador |
| Painel | HTML, JavaScript e 3D |

## Situação atual

Em uso no Mac e em evolução constante.

---

Feito por **Lucas Pacífico** · [Portfólio](https://lucaspacifico0.github.io/Portfolio) · [LinkedIn](https://www.linkedin.com/in/lucas-pacifico/) · [GitHub](https://github.com/LucasPacifico0)

© 2026. As imagens deste repositório não podem ser reutilizadas sem autorização.
