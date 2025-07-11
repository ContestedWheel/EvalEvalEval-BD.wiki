In this page, I will show you how to add custom commands.

# Adding a command

1. Open your bot folder and go to `ballsdex/packages/balls`. The directory should look like this:

![image](https://github.com/user-attachments/assets/04d9c924-ef7e-43d2-9d5a-5868706d8f5c)

2. Open `cog.py` in your text editor and scroll down to the very bottom.

3. Copy the command you want to add.

> [!TIP]
> If you want to use GamingAdlerHD's rarity command instead of Nixter's, copy the command in the `classic_rarity.py` file instead of `new_rarity.py`.

4. Follow the GIF below on how to add a new command:

![commands](https://github.com/user-attachments/assets/f33daff8-7b90-410b-a551-1b2bcf88471f)

If you didn't get what I did in the GIF, I scrolled all the way down in the file and then pasted in the command.

5. Save your changes and restart the bot using `docker compose restart`. Once the bot is back up, the command you added should appear.

If the command doesn't show up, refresh your Discord by pressing `CTRL + R` on your keyboard (If you're on mobile, close the Discord app then open it again).

# Importing

Some commands need additional models to be imported so that they can work properly. Here is how to do it:

1. Open `cog.py` in the `balls` folder.

2. Look for the line below:
```py
from ballsdex.core.models import BallInstance, DonationPolicy, Player, Trade, TradeObject, balls
```

3. Add a comma at the end of "balls" then type what you want to import. For example, if I wanted to import "Ball", I would do this:
```py
from ballsdex.core.models import BallInstance, DonationPolicy, Player, Trade, TradeObject, balls, Ball
```

> [!TIP]
> This can be done in any .py file, I just used cog.py in the balls folder as an example.