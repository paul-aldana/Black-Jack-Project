# Black-Jack-Project
A fun project that tested my new skills. 

import random
from random import shuffle
#----------------------------------black jack game---------------------------------------------#
def BlackJack():
    #game rules
    # ________________________determine winner definition______________________________________________#
    def determine_winner():
        if player1_hand_value > 21 and computer_hand_value <= 21:
            print("             --You Lose...--                  ")
        elif player1_hand_value <= 21 and computer_hand_value > 21:
            print("              --You Win!!!--                  ")
        else:
            if player1_hand_value == computer_hand_value:
                print("             --Push--                        ")
            elif player1_hand_value > computer_hand_value:
                print("           --You Win!!!--                  ")
            else:
                print("            --You Lose...--                   ")
    # playing cards and players
    cards = [11, 2, 3, 4, 5, 6, 7, 8, 9, 10, 10, 10, 10]
    player1 = []
    player1_hand_value = 0
    computer = []
    computer_hand_value = 0
    #-----------------------------game set up------------------------------------------#
    input("Deal. Type 'y':")
    print("\n"*100)
    random.shuffle(cards)
    player1.append(cards[0]), player1.append(cards[2])  #-------------player 1 cards-----------#
    for i in player1:
        player1_hand_value += i
    computer.append(cards[1]), computer.append(cards[3]) #-----------computer cards-----------#
    for v in computer:
        computer_hand_value += v
    #-------------------------------display---------------------------------------------#
    print(f"Computer                 [?, {computer[0]}]  score:{computer[0]}                            \n"
          f"Player_1                 {player1} score:{player1_hand_value} \n")
    hit_or_stand = input("Type 'h' for hit.....  or 's' for stand\n") #-----------hit or stand----#


    if hit_or_stand == "s": #--------------------stand----------------------------------------------#
        print(f"Computer                 [{computer[1]}, {computer[0]}]  score:{computer_hand_value}                            \n"
              f"Player_1                 {player1} score:{player1_hand_value} \n")
        if computer_hand_value > player1_hand_value:
            determine_winner()
        elif player1_hand_value >= computer_hand_value:
            if computer_hand_value <= 17:
                index_position = 4
                while computer_hand_value <= 17:
                    computer.append(cards[index_position])
                    computer_hand_value += cards[index_position]
                    index_position +=1
                print(f"Computer chooses to hit.\n "
                      f"Computer                      {computer} score: {computer_hand_value}\n"
                      f" Player_1                      {player1} score: {player1_hand_value}")
            determine_winner()

    if hit_or_stand == "h": #-----------------------hit--------------------------------------------#
        player1.append(cards[4])
        player1_hand_value +=cards[4]
        print((f"Computer                 [{computer[1]}, {computer[0]}]  score:{computer_hand_value}                            \n"
              f"Player_1                 {player1} score:{player1_hand_value} \n"))
        if player1_hand_value > 21:
            print("---------------Bust-------------------------")
        elif player1_hand_value > computer_hand_value:
            if computer_hand_value<=17:
                while computer_hand_value <=17:
                    index_position = 5
                    computer.append(cards[index_position])
                    computer_hand_value += cards[index_position]
                    index_position +=1
                print(f"Computer chooses to hit.\n "
                      f"Computer                      {computer} score: {computer_hand_value}\n"
                      f" Player_1                      {player1} score: {player1_hand_value}")
        determine_winner()
    BlackJack()




BlackJack()
