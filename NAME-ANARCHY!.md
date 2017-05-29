## The only original thing CoolBot&trade; can do.

> <!--(Originally **ANARCHYbot**)--> THIS IS A FUTURE FEATURE. Support will come in v1.0.0.

**NAME ANARCHY!** is a Discord-centric game. It gives a few minutes of total anarchy to the server. Roles, experience, rules-- none of it matter for this.

[Looking for ANARCHY setup?](#setup)

### How it Works
It's pretty simple, but let's divide things into a few steps.

1. Any _ANARCHYmod_ can start a round. They either have a random user chosen, or pick one.
1. @everyone is notified, along with the user that will be the victim.
1. Anyone, even the victim, can now submit a nickname they'd like that user to have with `;name [name]`. If you didn't receive a confirmation that your name was received, your name wasn't received.
1. An _ANARCHYmod_ moves on to the voting stage. @everyone will be notified again so new people can vote.
1. Anyone except the victim can vote for a name using `;v [name ID number]`. Again, not confirmed, not received.
1. An _ANARCHYmod_ ends ANARCHY, and CoolBot tallies the votes.
> **FUN FACT:** Don't worry if there is a tie, the bot will just pick a random answer.
7. CoolBot announces the winner, and immediately changes their name. If enabled, the bot will <u>attempt</u> to maintain this name for about an hour. (Note: this feature is meant to be a last option. See [Setup](#setup) for the better method.

### ANARCHYmod Instructions
If you've been chosen as an _ANARCHYmod_, congratulations. You can manage any round of ANARCHY on your server, including moving onto the next stage, even if you didn't start the game. 

**The Exception:** If the round is about you, you can't manage the game. Sorry.

The commands:

> `;anarchy [@mention]`. Start ANARCHY. If you include a @mention, that user will be the victim. Otherwise, a random user is chosen (careful, it could be you!) **Don't try to do this on a bot or the server owner!** It won't work and you run the risk of **crashing the bot**.
> 
> `;vote`. Continue from name submission stage to voting stage.
> 
> `;done`. Close voting and apply the name.
> 
> `;reset`. Resets all nicknames on the server. This one is pretty dangerous, so be careful.
> 
> `;cancel`. Cancels current round of ANARCHY.

Pretty simple, right? Right.

### Setup
The not-as-fun part: preparing this for use. There are some options, and some recommendations. Okay, let's go.

- Enable ANARCHY in its pane.
- Disable people's ability to change nickname. It's a lot more foolproof than the bot's built-in enforcer, and it will probably be accepted because people do get to choose everyone else's nickname.
- Leave name enforcement off. You can turn it on if you'd like, but it really isn't very stable, and it probably won't ever be. You absolutely can turn it on, and it definitely works, but the bot will probably run a lot smoother without it.
- Pick your ANARCHYmods. The steps are below.
  1. Open CoolBot Manager, go to the ANARCHY pane.
  2. Scroll to the bottom of settings, where you'll find the ability to select ANARCHYmods.
  3. click the &plus;, and select role or user.
  4. Make sure you have [developer mode enabled](enabling-developer-mode), then paste the ID of the role or user.
- Good luck!