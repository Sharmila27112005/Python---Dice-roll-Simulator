import tkinter as tk
from PIL import Image, ImageTk
import random

def roll_dice_window():
    global window
    window = tk.Toplevel()
    window.geometry("500x360")
    window.title("Dice Roll")
    window.iconbitmap(r"C:\Users\Sharmila\Downloads\cat.ico")

    window.configure(bg="skyblue")

    dice = ["C:/Users/Sharmila/Downloads/Dice1.png.png","C:/Users/Sharmila/Downloads/Dice2.png.png","C:/Users/Sharmila/Downloads/Dice3.png.png","C:/Users/Sharmila/Downloads/Dice4.png.png","C:/Users/Sharmila/Downloads/Dice5.png.png","C:/Users/Sharmila/Downloads/Dice6.png.png"]
   
    # Initialize player scores
    global player1_score, player2_score
    player1_score = 0
    player2_score = 0

    def roll_dice():
        global player1_score, player2_score

        # Roll the dice for both players
        roll1 = random.choice(dice)
        roll2 = random.choice(dice)

        # Update the displayed dice images
        image1 = ImageTk.PhotoImage(Image.open(roll1))
        image2 = ImageTk.PhotoImage(Image.open(roll2))
        label1.configure(image=image1)
        label2.configure(image=image2)
        label1.image = image1
        label2.image = image2

        # Calculate the total value rolled by each player
        player1_value = int(roll1.split("Dice")[1].split(".")[0])
        player2_value = int(roll2.split("Dice")[1].split(".")[0])

        # Update scores
        player1_score += player1_value
        player2_score += player2_value

        # Print the results
        result_label.config(text=f"Player 1 rolled {player1_value}.\n Total score: {player1_score}\n"
                                  f"Player 2 rolled {player2_value}.\n Total score: {player2_score}")
        

        # Determine the winner
        if player1_score > player2_score:
            result_label.config(text=result_label.cget("text") + "\nPlayer 1 wins!")
        elif player2_score > player1_score:
            result_label.config(text=result_label.cget("text") + "\nPlayer 2 wins!")
        else:
            result_label.config(text=result_label.cget("text") + "\nIt's a tie!")

    # Create UI elements
    label1 = tk.Label(window,bg="skyblue")
    label2 = tk.Label(window,bg="skyblue")
    result_label = tk.Label(window, font="Times 14 bold",bg="skyblue")
    button = tk.Button(window, text="ROLL", bg="green", fg="white", font="Times 20 bold", command=roll_dice)
    quit_button = tk.Button(window, text="QUIT", bg="red", fg="white", font="Times 14 bold", command=window.destroy)

    label1.place(x=600, y=200)
    label2.place(x=850, y=200)
    result_label.place(x=720, y=350)
    button.place(x=730, y=50)
    quit_button.place(x=750, y=500)

def main_page():
    global main_window
    main_window = tk.Tk()
    main_window.geometry("1100x1500")
    main_window.title("Main Page")
    pic = tk.PhotoImage(file="C:/Users/Sharmila/Downloads/roll pictures (1).png")
    label3 = tk.Label(main_window,image=pic,bg='#b5838d')
    label3.place(x=500,y=100)


    enter_button = tk.Button(main_window, text="Enter Dice Roll Simulator", command=roll_dice_window)
    enter_button.place(x=700, y = 700)

    main_window.mainloop()

if __name__ == "__main__":
    main_page()
