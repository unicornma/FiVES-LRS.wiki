Welcome to the FiVES-LRS wiki!

Component-Attribute

e[room_id] random 4 digits

e[game_config][gamer] = 10,11,12

e[game_config][wolf] = 0,1,2,3,4

e[game-config][villager]

...[prophet],[witch],[hunter],[idiot]


e[1..12][alive] bool

e[1..12][connected] bool

...[role] enum

...[sheriff] bool


e[status][day] = 1,2,3,4...

...[wolf_kill]

...[witch_saved] bool

...[witch_poisoned] 0 or 1,2,3...

e[seated][1..12] bool

later:
poll system
e[poll]