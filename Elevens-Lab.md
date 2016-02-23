# Elevens Lab

## Activity 1 Answers

## Activity 2 Answers

1 A deck consists of many cards and is an array. Cards are created with variables found in the deck.

2 Three Cards

3 Ranks consist of 4 of each string, e.g. twos or threes. Suits contain 13 of each string, e.g. Hearts or Diamonds. Finally, point values consist of 4 of each integer e.g. 4 (2), but 16 (10) because of all of the royalty cards.

4 Yes. The index of the array determines what is going to be on the card.

## Activity 6 Answers

1 5 spade and 6 club can be combined, as well as 5 club can be combined with 6 clubs

2 They must be because cards because the only way jacks, kings and queens can be removed is by being paired with themselves.

3 I would say no because the luck factor of this game is very high, and the player can not determine what card is below the card present.

## Activity 7 Answers

1 You would need a deck of cards to play the game of elevens, possibly named cards

2 You would need a method to deal cards, shuffle cards, compare cards, determine if a card is compatible, a method to reset the deck and a method to determine if someone has either won or lost

3 Yes it does

4 a dealMyCards is located in the method newGame() and is also called when the board is created
  b the two methods are: isLegal() and anotherPlayIsPossible()
  c The indexes returned are 0, 1, 3, 6 and 7
  d for (Integer k : cIndexes) {
  System.out.print(board.cards[k].toString());
  }
  e the method anotherPlayIsPossible() would be used.