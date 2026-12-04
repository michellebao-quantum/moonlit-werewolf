# Moonlit Werewolf

Moonlit Werewolf brings social deduction to any table, even when you’re playing solo. AI players fill empty seats, bluff about their roles, and remember who promised one vote but cast another. Friends can join on their phones for private role cards and secret night actions. Explore 31 roles and 23 game setups in seven languages.

**[Play Moonlit Werewolf](https://michellebao-quantum.github.io/moonlit-werewolf/)** · [WorkBuddy mirror](https://werewolf-ai-room.app.workbuddy.host/werewolf-room.html?sharecode=45VXLA4ROG)

## What is Werewolf?

Werewolf (狼人杀) is a social deduction game. Everyone gets a secret role. Most players belong to the village, but a few are werewolves posing as villagers.

**At night**, the wolves secretly choose someone to attack. Some villagers also act in secret. The Seer, for example, can check whether one player appears to be a wolf. **By day**, the survivors discuss what happened and vote on whom to exile. Anyone can claim to be the Seer, so the village has to decide whose story to trust.

The village wins when the last wolf is eliminated. Under Moonlit Werewolf’s default rules, the wolves can win by eliminating either all the ordinary villagers or all the villagers with special powers.

## Around the table

Tell the village you’ll vote for one player, then cast your ballot for someone else. An AI villager can bring up the discrepancy the next day. AI players remember public claims and votes across rounds, and a wolf can claim to be the Seer and give a false reading. You decide whose story holds up.

Choose from **31 roles and 23 preset setups**, or build your own lineup. For example, the **Bear Tamer** gives the village a clue without naming anyone. At dawn, if the tamer is still alive and either of their nearest living neighbors is a wolf, the table hears a roar. When a player is eliminated, the neighbors can change. Where everyone sat yesterday might help you solve today’s puzzle.

## Play your first round

1. Open the game and use the 🌐 menu to choose English, 简体中文, 日本語, 한국어, Français, Deutsch, or Español.
2. In **Room setup**, try **6 players · Open Cards**. It seats two Werewolves, a Seer, a Hunter, and two Villagers.
3. For solo play, choose a human seat for yourself, enable the option to play as the host, and set the remaining seats to AI. To watch instead, choose **All AI (spectate)**.
4. Select **Deal roles and start**. Use **Next step** to move through the night actions, daytime discussion, and exile vote, or choose **Auto-play** to advance between human turns.

### Invite friends

Open the [WorkBuddy mirror](https://werewolf-ai-room.app.workbuddy.host/werewolf-room.html?sharecode=45VXLA4ROG) and enable online play in **Room setup**. Share the room invitation if you want everyone to see the lineup. After dealing, **send each human player their own player link privately**. That link lets them see their role, act at night, speak, and vote from their phone. Keep the host tab open throughout the game.

## Run it locally

Download `index.html` from this repository and open it in a browser. The built-in AI works offline and needs no API key or installation. An optional OpenAI-compatible endpoint can rephrase AI speeches using the decisions the built-in engine has already made.

To host your own copy on GitHub Pages, save the game as `index.html` at the root of your repository. Under **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
