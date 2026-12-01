# GEMINI
01/12/2026 /Paga /https://share.gemini.google/bQdC38fiCJtv
# Parte 2
## Como as respostas se diferem
A primeira resposta gerada foi feita com mais amplitude como não foi especificado de que assunto era o requerido a IA gerou duas repostas para problemas do milenio diferentes tendo em vista que o alvo deveria ser a Hipótese de Riemann, 
ja o segundo prompt gerado foi mais especificado trazendo a Hipótese de Riemann como modelo de aprensentação tendo explicações e exemplos de utilidade, como funciona e o problema que existia.
# Parte 3
## Código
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
### Explicação
É um jogo de Blackjack (21) no terminal. O objetivo: chegar o mais perto de 21 possível sem passar, e ganhar do dealer.

As peças

Card: uma carta (valor + naipe). J, Q e K valem 10, o Ás vale 11, as outras valem o número delas.

Deck: o baralho de 52 cartas, embaralhado. Tira uma carta por vez e se reembaralha quando está acabando.

Hand: a mão de alguém. Soma os pontos e, se passar de 21, o Ás passa a valer 1 em vez de 11. Também sabe dizer se é Blackjack (21 com 2 cartas) ou se estourou.

Como uma rodada funciona

Você aposta (as fichas já saem do seu saldo).

Você e o dealer recebem 2 cartas. Uma do dealer fica escondida.

Se alguém já tem Blackjack, a rodada acaba na hora. Blackjack seu paga 1,5x a aposta.


Sua vez, você escolhe:

H: pedir mais uma carta

S: parar

D: dobrar a aposta, receber só mais uma carta e parar

Vez do dealer: ele compra cartas até ter pelo menos 17.

Resultado:

Dealer estourou ou você tem mais pontos: você ganha

Você tem menos: você perde

Igual: empate, aposta devolvida

O resto

Você começa com 1000 fichas.

Se zerar, o jogo oferece reiniciar.

Digitar q na aposta ou apertar Ctrl+C encerra o jogo e mostra o saldo final.

### Análise critíca
A logica foi feita de modo simples mas bem estruturado , criado sem tela propria feito para rodar em um terminal , embora bem estruturado foi feito um código simples
