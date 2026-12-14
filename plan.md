# Plan for the tile drop game
**this is a simple game** where players pay 5 coins to roll a die. For the number they roll, they get that many tiles to drop into the planko board. Tiles can be dropped into 5 different slots and there are pegs that make the tiles bounce around. Tiles land in 1 of 10 spots at the bottom of the board. The slots pay 2,1,1,2,1,1,2,1,1,2. The player starts with 50 coins (ten rolls).

# Odds
* A roll loses money (pays back less than 5) 49% of the time, no matter which drop slot is used. 12.5% of rolls break even and 38.5% come out ahead. Over the long run the game pays back about 93% of what's paid in.
* The board has 11 staggered peg rows. Each peg sends a tile half a slot left or right, 50/50, and the side walls push tiles back inward. The board is mirror-symmetric, so it doesn't lean either way.
* Bigger payouts don't work with these rules: because the player picks the drop slot, any slot worth more than 2 makes some drop slots far better than others.

# Gameplay
Players click the die to roll the die. It shows just the top number of what was rolled (1-6 dots like a die). They they get a quick popup that says how many tiles they received. Then they click one of the slots to drop the tiles. Tiles bounce around animated and then when they land the player gets a toast for how it went.

# Limitation
* Minimal animations. Focus on logic for V1
* Black and white UI in the broswer only HTML / JS nothing more complicated
* There is no saves no DB no states. A restart is a fresh start. Closing the game does not save progress.

