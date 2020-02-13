1. User enters this mode.
2. App presents user with a certain character.
3. User prompted to fingerspell character into the vision system.
4. Once a sign is recognized/some timeout occurs, move on to the next character.
5. User is given a score.

App generates random sequence of characters, and executes the character-to-fingerspell check for each item in the sequence.

Character_to_fingerspell(char x) -> 
* present character x to the user
* run function to predict character from camera input (Returns predicted character or throws TimeoutException)
* if character matches up with the x, return True; else False