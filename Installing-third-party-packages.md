Third party packages are packages that are not officially in Ballsdex and instead created by the community. Most common examples of third party packages are boss or battle. We will learn how to add them to our bot in this tutorial.

> [!IMPORTANT]  
> As third party packages are not official and are made by the community, any errors relating to a package either leads to outdated code or editing something incorrectly. **Do not** go to the #help or #coding channel in the Ballsdex Developers server if you have an error with a package. Go to the #3rd-party-support channel and put your issue there instead.

> [!IMPORTANT]  
> There might be extra steps you will need to do for some packages before it could work properly. This could range from changing lines in the code to adding new things in the code. Read the page of the package you are downloading to look for any extra steps you may have missed. If a package has different instructions (like adding migrations) then do steps 1-6 from this tutorial and then follow the instructions the package gives you.

# Installing third party packages for version 2.22.0 and above

1. Find a package you want. I will be using [this battle package](https://github.com/XEN486/BallsDex-Packages/tree/main/packages/battle) as an example.

2. Copy the URL of the package repo.

![image](https://github.com/user-attachments/assets/62330ef4-c153-4ccf-aae2-ed3246928143)

> [!TIP]
> If you want only one package from the repo, click on the package folder and then copy the URL. It should look like this:

![image](https://github.com/user-attachments/assets/e8b17a8e-67ff-4ab3-b0d9-cfefd24df3e0)


3. Go to the [Download Directory](https://download-directory.github.io/) site, a tool used for downloading GitHub directories.

4. Paste the link you just copied into the site, it should look like this:

![image](https://github.com/user-attachments/assets/f1ff529b-4169-44ca-8058-9947267fa245)

5. Press ENTER, a download prompt will appear. Save the file where it is most convenient for you.

6. Unzip the file you got from the Download Directory, **but do not touch it yet!**

7. Open your bot folder, then go to `ballsdex/packages`. There should be multiple folders inside the directory.

![image](https://github.com/user-attachments/assets/cec4dc6b-b5e0-426a-8c1a-743dc43f0618)

8. Drag the package folder inside the unzipped file into the `packages` folder.

![image](https://github.com/user-attachments/assets/f36dbee8-f2ac-44af-a532-b18004319fca)

![image](https://github.com/user-attachments/assets/9c59b013-7214-4e15-af8c-92d0ba9d7b23)

> [!TIP] 
> Packages will usually contain `cog.py` and `__init__.py`. If the package contains any other files (`xe_battle_lib.py` as an example), you can download them too unless told by the creator of the package what files are not needed to run the package. For example, you will not need `README.md` when downloading any package.

9. Open your `config.yml` and scroll down to where it says `packages`.

![image](https://github.com/user-attachments/assets/20112a64-0d57-4f4b-9d3e-792d5606f1e7)

10. Add `ballsdex.packages.packagenamehere`. Replace "packagenamehere" with the name of the package folder you added. For example, if my folder was named `battle`, I would put `ballsdex.packages.battle`.

![image](https://github.com/user-attachments/assets/6bccb27c-f12c-47b1-af46-d2cebd41686b)

It should look like this after adding the package:
```yaml
# list of packages that will be loaded
packages:
  - ballsdex.packages.admin
  - ballsdex.packages.balls
  - ballsdex.packages.config
  - ballsdex.packages.countryballs
  - ballsdex.packages.info
  - ballsdex.packages.players
  - ballsdex.packages.trade
  - ballsdex.packages.packagenamehere
```

11. Save your changes, then restart your bot using `docker compose restart`. 

When the bot goes back up, new commands from the package you added should appear. If they don't, refresh your Discord by pressing `CTRL + R` on your keyboard (If you're on mobile, close the Discord app then open it again).

# Installing third party packages for version 2.21.0 and below

Do steps 1 to 8 above, then follow this below:

1. Go to your `core` folder, then open the `bot.py` in your text editor.

2. Go to line 49, or look for this below:
```py
PACKAGES = ["config", "players", "countryballs", "info", "admin", "trade", "balls"]
```

3. Add the name of the package folder you made into the list of packages. It should look like this (using the battle package as an example):
```py
PACKAGES = ["config", "players", "countryballs", "info", "admin", "trade", "balls", "battle"]
```

4. Save your changes, then restart your bot using `docker compose restart`.

# List of packages

As packages get updated every now and then, I cannot put them directly in this repo. What I can do though is provide links for them and let you see them on your own. These packages are listed in alphabetical order and can be accessed by clicking the name of the package highlighted in blue.

If you would like to add your package here, ping me in the Ballsdex Developers Server (ihailthenight1234).

> [!NOTE]
> The battle package will be replaced with "CBattle" when it releases. CBattle is a battle package that is highly customizable, made by two very well known creators in the community, and looks very promising.

- [**Art**](https://github.com/Dotsian/Art-BD-Package): Allows you to accept or decline artwork suggestions through the bot.

- [**Achievement**](https://github.com/Mitoooooooopo/Achievement-BD): Allows you to make achievements for players to claim. You will have to give the reward yourself, the package does not do it for you. Please read the instructions on how to get this package working correctly.

- [**Battle**](https://github.com/Ray-Hsueh/Ballsdex-Rays-Packages/tree/main/battle): A basic battle package. Does not come with abilities coded.

- [**Betting**](https://github.com/cakcja/Custom-cogs): A basic betting/gambling package.

- [**Boss**](https://github.com/MoOfficial0000/BossPackageBD): A basic boss package. Please read the [instructions](https://github.com/MoOfficial0000/BossPackageBD/blob/c9bd39db8661346abc9c74c1cfdb41122fca7d11/boss/cog.py#L40) on how to get this package working correctly.

- [**Broadcast**](https://github.com/Ray-Hsueh/Ballsdex-Rays-Packages/tree/main/broadcast): Allows you to make a broadcast across all servers.

- [**Crafting**](https://github.com/Mitoooooooopo/Crafting-package-BD): Allows you to craft 2 or more balls into a new ball. Crafting specials is supported in this package. Please read the instructions on how to get this package working correctly.

- [**Collector**](https://github.com/MoOfficial0000/CCPackageBD): A basic collector package. Please read the [instructions](https://github.com/MoOfficial0000/CCPackageBD/blob/main/collector/cog.py) on how to get this package working correctly. **(VERSIONS 2.22.0 AND ABOVE ONLY)**

- [**Merge**](https://github.com/XEN486/BallsDex-Packages/tree/main/packages/merge): Allows you to merge two balls together, which combines ATK and HP together along with the card art (card art gets split in half).

- [**Report**](https://github.com/Ray-Hsueh/Ballsdex-Rays-Packages/tree/main/report): Allows users to report other users through the bot.

- [**Rewards**](https://github.com/Ray-Hsueh/Ballsdex-Rays-Packages/tree/main/rewards): Allows admins to distribute rewards through the bot. Very useful for things like giveaways and lost items.

- [**Racing**](https://github.com/jovial-merryment/Racing): A custom battle package which simulates a race instead of a fight to the death.