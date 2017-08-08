    back
    19:52	chainsol	Welcome back!
    20:04	vincent-lg	this article on intelligent NPC was quite interesting: http://imaginary-realities.dis[…]2/issue1/npc.html
    20:04	chainsol	;]
    20:05	vincent-lg	but it doesn't, in my opinion, really answer the question, which is quite complex. Sure, NPCs could react to events. But how to make them "go to a store and sell things" or "go to the bank and deposit gold". It's not a simple matter, and as pointed out, it can be interrupted by higher-priority goals on the way. So it looks kind of simple from the outer layer, but the next layers are quite complex. Well, that's what you get when dealing in A
    20:06	chainsol	I suppose you need an event loop, almost. I'd subscribe to a ticker and check what I have in a queue or something.
    20:08	vincent-lg	but that's basically what I did for my seaman mechanism. Seamen being NPCs and being "hired" by players to accomplish parts of the duty required to get the ship going. Some would just row, others would handle sails, another one at the rudder, another in the crows nest. They all had very basic function which came down to "just take care of what you have and let others take charge of the rest So they would be pretty stupid
    20:08	chainsol	Yeah, the desigining AI part of things is harder than the theory, eh?
    20:09		I like reading those articles but I suppose they do leave a lot up to the reader.
    20:09	vincent-lg	but then there would be "smarter" NPCs, mostly officers, second mate, first mate, captain and so on, who would be able to see the bigger picture... say we have to go to such a point... so we should head 295 degrees for 2 miles. These first-level NPCs would only worry about the big picture (what to do and how to get there) and they would give their orders to the lower crew.
    20:10		AND THEN there is the global strategy of a ship, which is, if you see a pirate ship, just flee (taking precedence over all other orders), or if you're attacked, just repair (second-level) or retaliate (first-level)
    20:10		it was a great experience
    20:10	chainsol	That's quite an interesting idea!
    20:11		I guess, part of it, is that we're making an illusion.
    20:11	vincent-lg	yeah it was almost simulation here
    20:11		much too advanced
    20:11	chainsol	Fun though. A good excercise!
    20:11	vincent-lg	the player had nothing to do but stay in its cabin and yell for food, changes in course and such
    20:12		with effective sea combat however I think it would have been interesting at lesat for awhile
    20:12		I'm not sure I could call it AI, but for me it was quite advanced theory but into practice
    20:12		there was an incredible amount of events to take into account at any level (second, first, global)
    20:14	chainsol	I guess for NPC behaviour I'd like to see "organic" events. See an NPC walk past you, follow them, they're going to the store.
    20:14		Maybe Bob gets up at 9AM each morning to go walk his dog or something, sit in the park.
    20:17	vincent-lg	YEAH THAT WOULD BE GREAT
    20:17		IN MY MAIN CITY IN MY CURRENT GAME ALL SHOPKEEPERS JUST HAVE HOMES
    20:17		argh
    20:17	chainsol	Heh. We know, don't worry.
    20:18	vincent-lg	they get up in the morning, go to the store (you can follow them), sell their products (with occasional yells to attract customers, it's market), then in the late afternoon or early evening they start to pack, go to the inn, drink some (or a lot for some NPCs) and go to bed at various times
    20:19		it was thought as too complex a system, players would never notice, but in fact they did and liked it. The y particularly liked to stay at the inn and see it fill up / empty at certain time. It looked quite different
    20:19	chainsol	That's extremely nice. Sometimes it feels silly to be going so far...but.
    20:19	vincent-lg	yes, I have a passion for details and sometimes I'm going much too far
    20:20		this awas an experiment, but the reaction of players got us motivated to do even more for next areas
    20:20		the second city that opened was even more advanced in realism. This time I'm afraid to say it was too much for most players. Some really enjoyed its depth of details, but most went unnoticed, and that was too bad for the builders work, she had pulled something so nice
    20:23		we built some different "alive areas" in a few years. It lacked overall consistency but provided for very good experiments
    20:23	chainsol	I think a framework for those types of details would help.
    20:32	vincent-lg	indeed
    20:32		the authors idea about an event system was interested
    20:33	chainsol	I think to have a system like this be agreeable to builders, there would have to be a framework supporting the behaviors.
    20:33		Some sort of easy way to plug in behaviors to an NPC, but to also be able to tweak it.
    20:33		That was why I like the other article, the one about Mercurial.
    20:33	vincent-lg	it could be easily tied to the in-game Python system, or even my behavior system. But it's also a matter of "not repeating yourself", which would encourage a kind of prototyping... or hard-coded behaviors... well there are a lot of solutions. In Avenew I have individual NPCs who share behavior, but a few lines added here and there give them custom features (like custom lines of dialogue just for them, instead of saying exactly what you woul
    20:34	chainsol	Right, that's the balance, eh?
    20:36	vincent-lg	my current system is fine for customizing, but it's not that straightforward, and that's the problem
    20:37		I haven't read that article yet :D
    20:37	chainsol	Oh! http://journal.imaginary-reali[…]-world/index.html
    20:37		I very much like that concept.
    20:38	vincent-lg	reading it right away
    20:40		lol, the introduction is so funny, and so true
    20:42		> push NPC
    20:42		You push ,NPC> over making him sit down.
    20:42		<NPC> stands up
    20:42		<NPC> says: please ask about talkers if you're not sure.
    20:42		a brillant example and so true, I've seen it so many many times
    20:45	chainsol	Yup, I think this article is excellent.
    20:45		It's the basis that I think I'll be working from for NPC behavior.
    20:51	vincent-lg	unfortunately I won't be able to finish tonight
    20:52		and I don't want to rush it, it does look great... though I have some doubts about its necessity. It looks great on paper but it's perhaps a bit too much. as the other article pointed out, "you don't often need to have your NPCs really smart to look smart." That, I think, makes total sense for a game
    20:52		but I'll definitely read the rest of the article. The beginning is really interesting
    20:52		unfortunately it's getting late here :(
    20:53	whitenoise	vincent-lg: are you familiar with finite state machines?
    20:54	vincent-lg	whitenoise: I am not. What is it?
    20:55	whitenoise	python even has a nice little library for it, let me see if i can find the one i was looking at once upon a time
    20:56	vincent-lg	I'm getting tired and my understanding slows in parallel, but you're making me curious :D
    20:57	whitenoise	vincent-lg: a finite state machine is a simple sort of AI
    20:57		it has a finite number of states, and you set behavior in each state, and then it also will have functions for transitions.
    20:57		so example
    20:57	vincent-lg	ha okay
    20:57		I like the combination of simple and AI
    20:57	whitenoise	say you have a guard, and the guard goes into a "patrol" state during certain times of the day. once time hits a certain hour, he then transitions into a "go home" state and in between he just walks to his apartment or whatever
    20:58	vincent-lg	I don't dislike complexity at all, it's just that I wonder where to get simple and where to get complex at times :D
    20:58	whitenoise	and then in the process since he takes inputs, you could have him watch for things like crimes, or you could have him go get a drink in the middle of the day if he gets thirsty
    20:58		so you can make it as complex or as simple as you want, but I think it could create really cool NPCs
    20:58		you wouldn't want to do it to every single NPC, though, or you would overload your world computationally speaking
    20:59	vincent-lg	wow
    20:59	whitenoise	I think this is the library I was playing with: https://github.com/mriehl/fysom
    20:59	vincent-lg	that looks really great
    20:59	whitenoise	there a couple you could look at
    20:59	vincent-lg	I'll have to remember that name...
    21:00	damned_scholar	Has anyone in the room set up a SharedMemoryModel?
    21:00	vincent-lg	whitenoise: from what I saw, it doesn't make sense to have much of the dynamism in areas where players aren't. It's a waste of memory. The game runs smoothly enough without that. But when a player arrives, TADA, you get all the AI out to greet them
    21:01	DiscordBot2	<LizardLeliel> I finished my os exam
    21:01		<LizardLeliel> No more need to take that class
    21:01	vincent-lg	nope, sorry
    21:01	whitenoise	vincent-lg: that's true. in my own design, I kept track of state but was just working with a tracker of sorts that knew where things were and what their health was or something, but didn't do like 80% of the things it would do if people were there to witness
    21:01	vincent-lg	haven't gone that far :D
    21:01		okay, time to pack up
    21:01	whitenoise	so you can work something like that out, so your world is still active even if people aren't around
    21:01		see ya
    21:01	vincent-lg	my eyes are closing themselves, which is quite funny considering the situation
    21:02		whitenoise: I wasn't that smart. My own current game has every AI out for everything no matter whether the player is here to witness or not. Makes things lag and doesn't serve any purpose but to entertain a bored builder from time to time
    21:03	whitenoise	yeah
    21:03	vincent-lg	good morning/afternoon/evening to all! :)
    21:03		vincent-lg left #evennia

