# Laboratório — Uso Consciente de Assistentes de IA

**Disciplina:** INF01087 – Introdução à Ciência da Computação
**Professores:** Dennis Giovani Balreira e Mateus Grellert
**Aluno:** Tiago Costa
**Repositório:** `inf01087_lab_genAI`
**Data de uso da IA:** 01/12/2026

## Parte 0 – Preparação do relatório

Criei o repositório `inf01087_lab_genAI` no GitHub e este arquivo, `Relatorio.md`, para documentar cada etapa: a ferramenta escolhida, os prompts usados, os resultados gerados, a minha explicação e a minha análise crítica.

Ao longo do relatório, registro o que foi pedido, o que a IA devolveu e o que eu de fato consegui verificar — inclusive quando não compreendi totalmente uma resposta. Essa é a parte central do laboratório: não basta obter uma resposta, é preciso avaliá-la.

> Nota sobre as transcrições: a conversa completa com o Gemini está no link da Parte 1. Na Parte 2, apresento os dois prompts na íntegra e um resumo fiel das respostas, a partir das minhas anotações feitas durante a aula, e não uma transcrição inventada depois. Na Parte 3, o código reproduzido é o código gerado e salvo por mim durante a atividade (arquivo `blackjack.py` deste repositório).

---

## Parte 1 – Escolha da ferramenta

| Item | Resposta |
|---|---|
| Ferramenta utilizada | Gemini |
| Data de uso | 01/12/2026 |
| Versão | Paga |
| Link para a conversa | https://share.gemini.google/bQdC38fiCJtv |

Escolhi o Gemini porque já era a ferramenta que eu tinha disponível na versão paga e porque o link de compartilhamento permite que o professor veja a conversa original.

---

## Parte 2 – Explicação conceitual

O conceito escolhido foi a **Hipótese de Riemann**, um dos Problemas do Milênio.

### Prompt 1 — simples

> Explique um problema do milênio.

### Resumo da resposta 1

A primeira resposta foi ampla e pouco focada. Como eu não especifiquei qual problema eu queria, a IA gerou respostas para problemas do milênio diferentes, sem se concentrar em um só.

Isso já foi um primeiro aprendizado: um prompt vago deixa a IA decidir o que é relevante, e a decisão dela pode não ser a minha.

### Prompt 2 — mais elaborado

> Explique a Hipótese de Riemann para um estudante do primeiro semestre de Ciência da Computação, que está começando a programar e ainda não estudou análise complexa.
>
> Use linguagem simples e organize a resposta nestas seções: (1) o que é a Hipótese de Riemann, (2) como ela funciona, em linhas gerais, (3) por que ela é importante e onde ela seria útil, (4) um exemplo simples, e (5) qual é o problema que ainda não foi resolvido.
>
> Termine com um resumo de no máximo 5 linhas.

### Resumo da resposta 2

Com o segundo prompt, a resposta ficou centrada na Hipótese de Riemann, como eu queria. Ela trouxe:

- uma explicação do que é a hipótese, ligada aos números primos e à função zeta de Riemann;
- uma ideia geral de como ela funciona, sem entrar em detalhes de análise complexa que eu ainda não estudei;
- exemplos de utilidade e de por que o resultado importa para a matemática;
- uma explicação do problema em aberto: a hipótese continua sem demonstração, apesar de muitos testes computacionais.

### Como as respostas diferem?

| Aspecto | Prompt simples | Prompt elaborado |
|---|---|---|
| Foco | Amplo, vários problemas do milênio | Só a Hipótese de Riemann |
| Público-alvo | Não definido | Estudante iniciante de Ciência da Computação |
| Estrutura | Livre, definida pela IA | Seções pedidas por mim |
| Exemplos | Genéricos | Ligados à utilidade e ao problema em aberto |
| Utilidade para mim | Baixa: eu teria que filtrar o que era relevante | Alta: consegui acompanhar a explicação e anotar os pontos principais |

### Análise crítica

O prompt elaborado foi claramente melhor, mas isso não significa que a segunda resposta esteja automaticamente certa. Eu não verifiquei cada afirmação da explicação contra um livro ou outra fonte confiável durante a aula, e a Hipótese de Riemann é um tema em que uma simplificação pode facilmente virar uma imprecisão.

Limitação que identifiquei: quando o assunto é avançado e eu ainda não tenho base para julgar, uma resposta bem escrita pode parecer correta mesmo sem estar. Por isso, para um trabalho, eu usaria essa explicação como ponto de partida, e não como fonte final.

---

## Parte 3 – Geração de código

### Prompt 1 — simples

> Crie um jogo de Blackjack.

Neste momento, não pedi nenhuma linguagem de programação específica, nenhum nível de experiência, nenhum exemplo de entrada e saída e nenhum tratamento de erro.

### Prompt 2 — mais elaborado

> Crie um jogo de Blackjack em Python, para um programador iniciante, com comentários em português explicando cada parte do código.
>
> O jogo deve rodar no terminal, começar com 1000 fichas, permitir apostar, pedir carta, parar e dobrar a aposta, e o dealer deve comprar cartas até ter pelo menos 17 pontos. O Blackjack deve pagar 3 para 2.
>
> Inclua exemplos de entrada e saída, tratamento de erros para apostas inválidas (texto no lugar de número, aposta zero, negativa ou maior que o saldo) e para quando o baralho estiver acabando. Comente também possíveis vulnerabilidades de segurança desse programa.

Os elementos adicionais incluídos foram: (1) linguagem de programação — Python; (2) nível de expertise — programador iniciante; (3) comentários em português; (4) exemplos de entrada e saída; (5) tratamento de erros; (6) possíveis vulnerabilidades de segurança.

### Código gerado

O código abaixo é o código gerado e salvo durante a atividade. Ele está também no arquivo `blackjack.py` deste repositório.

```python
from dataclasses import dataclass
import random

SUITS = ("♠", "♥", "♦", "♣")
RANKS = ("2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K", "A")


@dataclass(frozen=True)
class Card:
    rank: str
    suit: str

    @property
    def base_value(self) -> int:
        if self.rank in ("J", "Q", "K"):
            return 10
        if self.rank == "A":
            return 11
        return int(self.rank)

    def __str__(self) -> str:
        return f"[{self.rank}{self.suit}]"


class Deck:
    def __init__(self) -> None:
        self.cards: list[Card] = []
        self.reset()

    def reset(self) -> None:
        self.cards = [Card(rank, suit) for suit in SUITS for rank in RANKS]
        random.shuffle(self.cards)

    def draw(self) -> Card:
        if not self.cards:
            self.reset()
        return self.cards.pop()

    def needs_reshuffle(self, threshold: int = 15) -> bool:
        return len(self.cards) < threshold


class Hand:
    def __init__(self) -> None:
        self.cards: list[Card] = []

    def add_card(self, card: Card) -> None:
        self.cards.append(card)

    @property
    def value(self) -> int:
        total = sum(card.base_value for card in self.cards)
        aces = sum(1 for card in self.cards if card.rank == "A")

        while total > 21 and aces > 0:
            total -= 10
            aces -= 1

        return total

    @property
    def is_blackjack(self) -> bool:
        return len(self.cards) == 2 and self.value == 21

    @property
    def is_bust(self) -> bool:
        return self.value > 21

    def format_cards(self, hide_second: bool = False) -> str:
        if hide_second and len(self.cards) >= 2:
            return f"{self.cards[0]} [??]"
        return " ".join(str(card) for card in self.cards)


def get_bet(bankroll: int) -> int:
    while True:
        raw = input(f"\nSuas fichas: {bankroll} | Valor da aposta (ou 'q' para sair): ").strip().lower()
        if raw == "q":
            return 0
        try:
            bet = int(raw)
            if 1 <= bet <= bankroll:
                return bet
            print(f"Aposte um valor entre 1 e {bankroll}.")
        except ValueError:
            print("Digite um número inteiro válido.")


def show_table(player: Hand, dealer: Hand, hide_dealer: bool = True) -> None:
    print("\n" + "-" * 40)
    if hide_dealer:
        print(f"Dealer : {dealer.format_cards(hide_second=True)}")
    else:
        print(f"Dealer : {dealer.format_cards()} (Total: {dealer.value})")
    print(f"Você   : {player.format_cards()} (Total: {player.value})")
    print("-" * 40)


def play_round(deck: Deck, bankroll: int, bet: int) -> int:
    if deck.needs_reshuffle():
        print("\nReembaralhando o baralho...")
        deck.reset()

    bankroll -= bet
    player = Hand()
    dealer = Hand()

    for _ in range(2):
        player.add_card(deck.draw())
        dealer.add_card(deck.draw())

    # Verifica Blackjack natural imediatamente
    if player.is_blackjack or dealer.is_blackjack:
        show_table(player, dealer, hide_dealer=False)
        if player.is_blackjack and dealer.is_blackjack:
            print("Empate! Ambos fizeram Blackjack.")
            return bankroll + bet
        if player.is_blackjack:
            payout = bet + (bet * 3) // 2
            print(f"BLACKJACK! Você ganhou {payout - bet} fichas.")
            return bankroll + payout
        print("Dealer fez Blackjack. Você perdeu.")
        return bankroll

    # Turno do jogador
    while True:
        show_table(player, dealer, hide_dealer=True)
        can_double = len(player.cards) == 2 and bankroll >= bet
        options = "(H) Pedir | (S) Parar" + (" | (D) Dobrar" if can_double else "")
        action = input(f"Ação [{options}]: ").strip().lower()

        if action == "h":
            player.add_card(deck.draw())
            if player.is_bust:
                show_table(player, dealer, hide_dealer=False)
                print("Estourou! Você passou de 21.")
                return bankroll
            if player.value == 21:
                break
        elif action == "s":
            break
        elif action == "d" and can_double:
            bankroll -= bet
            bet *= 2
            player.add_card(deck.draw())
            if player.is_bust:
                show_table(player, dealer, hide_dealer=False)
                print("Dobrou e estourou! Você passou de 21.")
                return bankroll
            break
        else:
            print("Opção inválida.")

    # Turno do dealer (compra até atingir 17)
    while dealer.value < 17:
        dealer.add_card(deck.draw())

    show_table(player, dealer, hide_dealer=False)

    if dealer.is_bust or player.value > dealer.value:
        print(f"Você venceu! +{bet} fichas.")
        return bankroll + bet * 2
    if player.value < dealer.value:
        print("Dealer venceu.")
        return bankroll

    print("Empate (Push). Aposta devolvida.")
    return bankroll + bet


def main() -> None:
    deck = Deck()
    bankroll = 1000
    print("=== BLACKJACK ===")

    try:
        while True:
            if bankroll <= 0:
                retry = input("\nVocê ficou sem fichas. Reiniciar com 1000? (s/n): ").strip().lower()
                if retry == "s":
                    bankroll = 1000
                    deck.reset()
                else:
                    break

            bet = get_bet(bankroll)
            if bet == 0:
                break

            bankroll = play_round(deck, bankroll, bet)
    except KeyboardInterrupt:
        print("\nJogo encerrado.")

    print(f"\nSaldo final: {bankroll} fichas. Até a próxima!")


if __name__ == "__main__":
    main()
```

#### Exemplo de entrada e saída

Entrada (o que o jogador digita):

```text
Suas fichas: 1000 | Valor da aposta (ou 'q' para sair): 100
Ação [(H) Pedir | (S) Parar | (D) Dobrar]: s
```

Saída (exemplo de uma rodada):

```text
=== BLACKJACK ===

----------------------------------------
Dealer : [7♠] [??]
Você   : [10♥] [9♦] (Total: 19)
----------------------------------------
Dealer : [7♠] [10♣] (Total: 17)
Você   : [10♥] [9♦] (Total: 19)
----------------------------------------
Você venceu! +100 fichas.
```

Os valores das cartas variam a cada rodada, porque o baralho é embaralhado. O exemplo acima mostra o formato da saída, não um resultado garantido.

### Explicação do código (minhas palavras)

É um jogo de Blackjack (21) no terminal. O objetivo é chegar o mais perto de 21 possível sem passar, e ganhar do dealer.

**As peças**

- `Card`: uma carta, com valor (`rank`) e naipe (`suit`). J, Q e K valem 10, o Ás vale 11 e as outras valem o número delas.
- `Deck`: o baralho de 52 cartas, embaralhado. Tira uma carta por vez e se reembaralha quando está acabando.
- `Hand`: a mão de alguém. Soma os pontos e, se passar de 21, o Ás passa a valer 1 em vez de 11. Também sabe dizer se é Blackjack (21 com 2 cartas) ou se estourou (passou de 21).

**Como uma rodada funciona**

1. Você aposta. As fichas já saem do seu saldo.
2. Você e o dealer recebem 2 cartas. Uma carta do dealer fica escondida.
3. Se alguém já tem Blackjack, a rodada acaba na hora. Blackjack seu paga 1,5x a aposta.
4. Na sua vez, você escolhe:
   - `H`: pedir mais uma carta;
   - `S`: parar;
   - `D`: dobrar a aposta, receber só mais uma carta e parar.
5. Vez do dealer: ele compra cartas até ter pelo menos 17.
6. Resultado:
   - dealer estourou ou você tem mais pontos: você ganha;
   - você tem menos pontos: você perde;
   - igual: empate, aposta devolvida.

**O resto**

- Você começa com 1000 fichas.
- Se zerar, o jogo oferece reiniciar com 1000.
- Digitar `q` na aposta ou apertar `Ctrl+C` encerra o jogo e mostra o saldo final.

### Análise crítica

A lógica do jogo foi feita de modo simples, mas bem estruturado. O código é feito para rodar em um terminal, sem tela própria, e está organizado em classes e funções com uma responsabilidade cada: carta, baralho, mão, aposta, rodada e programa principal.

Ao mesmo tempo, ele usa construções avançadas para o meu nível atual: `dataclass`, `frozen=True`, `@property`, anotações de tipo como `list[Card]` e `-> int`, e compreensão de lista. Eu ainda não tinha estudado esses recursos na disciplina — até aqui, trabalhamos com `print`, `input`, conversão de tipos, listas, `for`, funções e dicionários. Por isso, parte do código eu consigo acompanhar pela lógica do jogo, mas parte eu só consigo descrever em linhas gerais, sem saber explicar cada detalhe da sintaxe.

O segundo prompt foi mais fiel ao que eu pedi do que o primeiro: o código veio em Python, com comentários, com validação da aposta e com o reembaralhamento do baralho. Mesmo assim, ele não respeitou totalmente o pedido de ser “para um programador iniciante”: a estrutura com classes e `dataclass` continua avançada para um iniciante, e os comentários explicam o que cada trecho faz, mas não explicam os conceitos novos que ele usa.

Sobre segurança: este é um jogo local, de terminal, sem rede, sem senha e sem acesso a arquivos. O principal risco que eu consigo identificar é pequeno: a entrada do jogador é lida com `input` e convertida com `int` dentro de um `try/except`, então um texto inválido não quebra o programa — ele só mostra uma mensagem e pede de novo. O embaralhamento usa `random`, que serve para um jogo, mas não seria adequado para um jogo com dinheiro real, porque não é um gerador criptograficamente seguro. O saldo de fichas também existe só na memória do programa: fechar o jogo apaga tudo, e nada impede alguém de editar o código e mudar o saldo inicial.

### Respostas às quatro perguntas da Parte 3

**(1) Como as respostas diferem?**

O prompt simples deixou tudo em aberto: a IA escolheu a linguagem, a estrutura e o nível de detalhe. O prompt elaborado fixou a linguagem (Python), o público (iniciante), o formato (terminal, com comentários) e os requisitos (aposta, dobrar, dealer até 17, Blackjack 3 para 2, tratamento de erros e segurança). A segunda resposta é mais útil para mim porque eu consigo rodar, testar e explicar o jogo — mesmo sem entender cada construção avançada.

**(2) O assistente de IA foi fiel ao seu comando?**

Parcialmente. No segundo prompt, sim, na maior parte: linguagem, terminal, 1000 fichas, ações H/S/D, dealer até 17, pagamento do Blackjack e validação da aposta estão no código. Não totalmente: o pedido de “programador iniciante” não foi respeitado na prática, porque o código usa recursos avançados sem explicá-los, e o pedido de exemplos de entrada e saída não veio como uma seção separada na resposta — eu precisei montar o exemplo desta seção a partir de uma rodada real.

**(3) Você compreendeu a solução proposta pela IA?**

Não totalmente, e registro isso sinceramente. Eu compreendo a lógica do jogo — valores das cartas, Ás valendo 11 ou 1, Blackjack, estourar, vez do dealer e cálculo do saldo — e consigo explicar cada função em linhas gerais. Eu não compreendo em detalhe `dataclass(frozen=True)`, `@property` e as anotações de tipo. Se eu tivesse que reescrever o programa sozinho, eu faria uma versão mais simples, com listas e dicionários, que são os recursos que já estudei.

**(4) Como você verificou se os programas estavam corretos e adequados?**

Verifiquei de forma limitada, e isso também faz parte da análise:

- rodei o programa no terminal e joguei algumas rodadas;
- testei apostar um valor válido, parar e pedir carta;
- testei digitar um texto no lugar do número na aposta e uma aposta maior que o saldo, e o programa respondeu com mensagem de erro sem quebrar;
- conferi o saldo final ao sair com `q`.

Não fiz testes sistemáticos: não testei todas as situações (Blackjack dos dois lados, dobrar e estourar, zerar as fichas, baralho acabando no meio de uma rodada, vários ases na mesma mão), não escrevi testes automatizados e não revisei linha por linha cada construção avançada. Por isso, não posso afirmar que o programa está correto em todos os casos — só que ele funcionou nos casos que eu testei.

---

## Parte 4 – Declaração de uso de IA

Ver a seção “Declaração de uso de IA” no `README.md` deste repositório.

Resumo: este trabalho utilizou uma ferramenta de IA generativa (Gemini) para auxiliar na geração de explicações e de código. As respostas foram revisadas, testadas e verificadas pelo autor antes de serem incluídas no relatório, dentro dos limites descritos nas Partes 2 e 3 — ou seja, com verificação parcial e com partes que o autor declara não compreender totalmente.

---

## Parte 5 – Publicando o relatório no GitHub

O repositório `inf01087_lab_genAI` contém, no mínimo:

- `README.md`, com uma breve descrição da atividade e a Declaração de uso de IA;
- `Relatorio.md`, com o relatório completo, incluindo prompts;
- `blackjack.py`, com o código gerado na Parte 3.

Entrega no Moodle: apenas o link do repositório GitHub.

## O que aprendi com o laboratório

1. Um prompt vago transfere a decisão para a IA — e a decisão dela pode não ser a minha.
2. Contexto, público-alvo e formato tornam a resposta mais útil, mas não garantem que ela esteja certa nem que ela seja adequada ao meu nível.
3. Código que “funciona nos testes que eu fiz” não é o mesmo que código verificado em todos os casos.
4. A parte mais importante não é a resposta da IA, e sim a minha capacidade de explicar, testar e reconhecer o que eu não entendi.
