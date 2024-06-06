# Introduction
Apex Proximity Chat consists of two parts, a Discord Bot and a Database.\
The Discord bot is what controls voice channels and player movements between them.\
The database is used to store data (such as player links, game state and player positions)

Setting up Apex Proximity Chat for yourself requires a few things...
1. A Discord bot token (Discord bots can be made via [Discord's Dev Portal](https://discord.com/developers/applications))
2. A MongoDB account (Created [here](https://www.mongodb.com/cloud/atlas/register))
3. A DGS Token (+ [ALS Account](https://apexlegendsstatus.com/) [DGS](https://apexlegendsstatus.com/tournament/))

Once you have a MongoDB account we will need to create and configure a cluster for use.

## Step 1 [Creating a Cluster]
1. Create a new project. (This is found in the top left corner)
2. Name it whatever you like, something easily identifiable like 'Apex Proximity Chat' is a good option.
3. Tags aren't important for this so you can skip past them.
4. And adding members also isn't important so this can be skipped as well.
5. Click on 'Create'.
6. Choose the 'M0' type, this is a free tier and is more than enough to work for this.
7. Cluster can be named whatever you like.
8. Provider and region is upto you, I recommend you pick a region close to you.
9. That is it for this part, just create the cluster.

## Step 2 [Accessing the Cluster]
1. Navigate to 'Database Access' in the side bar.
2. Add new database user.
3. Enter any username and password, just copy them down you will need them soon.
4. Give this user the 'Atlas admin' in built-in roles.
5. Confirm user by clicking 'Add User'
6. Back to the side bar open 'Network Access'
7. Add IP address -> Allow access from anywhere -> Confirm

## Step 3 [Format the Cluster]
1. Navigate to 'Database'
2. Browse Collections.
3. Add my own data
4. Enter database name as 'Main'. **Naming must be the same as listed here until Step 4**
5. Enter collection name as 'GameData'.
6. Make two other collections named 'IDs' & 'PlayerData' by hovering over 'main' and clicking on the plus.

## Step 4 [Connecting the Cluster]
1. Navigate to overview via the side bar.
2. Click Connect -> Drivers, make sure python is selected.
3. Under 3. Copy the string after word> up to .net/
4. Edit Keys.py and add everything in. (Password, username, string)

## Step 5 [Getting a Bot Token]
1. Head to [Discord's Dev Portal](https://discord.com/developers/applications).
2. New Application.
3. Name your bot what you want.
4. Navigate to the bot section and 'Reset Token'.
5. Copy and paste bot token into Keys.py.

## Step 6 [Getting a DGS Token]
0. Create an ALS account [here](https://apexlegendsstatus.com/).
1. Head to [DGS](https://apexlegendsstatus.com/tournament/).
2. Scroll down to 'Profile Settings'.
3. Copy account token and paste into Keys.py.


