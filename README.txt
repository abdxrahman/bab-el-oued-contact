BAB EL OUED CONTACT, MULTIPLAYER SERVER
=======================================

What you need once: Node.js (the LTS version) from https://nodejs.org
Nothing else to install for LAN play.


1. LAN: friends in the same house or on the same Wi-Fi
------------------------------------------------------
Windows: double click start-lan.bat
Mac or Linux: run ./start-lan.sh

A window opens and shows two addresses:
  On this computer:        http://localhost:8080
  Friends on your network: http://192.168.x.x:8080

You open the first one, your friends open the second one in their browser.
In the game press ONLINE, create a lobby, and send the invite link (it already
uses your network address). Up to 12 players per lobby.

If friends cannot connect: allow Node.js through Windows Firewall when Windows
asks (tick Private networks), and make sure everyone is on the same Wi-Fi.

The first time it runs with internet it saves a copy of the 3D engine in the
vendor folder, so after that LAN games work even without internet.


2. ONLINE, the quick way: play from your PC with friends anywhere
------------------------------------------------------------------
Install cloudflared once (free, by Cloudflare):
  Windows: open a terminal and run   winget install --id Cloudflare.cloudflared
  Mac:     brew install cloudflared

Then double click start-online.bat (or run ./start-online.sh).
After a few seconds it prints a link ending in trycloudflare.com.
Open that link yourself, press ONLINE, create a lobby, send the invite link.
The link changes each time you start it. Your PC has to stay on while you play.


3. ONLINE, always on: put the server on a free host
---------------------------------------------------
Render (render.com, free plan):
  1. Put this whole folder in a GitHub repository.
  2. On Render choose New, Blueprint, pick the repository. render.yaml sets
     everything up.
  3. Your game lives at https://<name>.onrender.com and anyone can join.
  On the free plan the server sleeps after 15 minutes with nobody playing and
  takes about half a minute to wake up on the next visit.

Any other host that runs Node.js or Docker works too (Railway, Fly.io, a VPS).
It listens on the PORT the host gives it. If links come out wrong, set
PUBLIC_URL to your address, for example PUBLIC_URL=https://mygame.example.com


Updating the game
-----------------
When there is a new version of the game, replace index.html in this folder with
the new one and restart the server.

Settings (optional, as environment variables)
  PORT          port to listen on, default 8080
  PUBLIC_URL    the address used in invite links
  MAX_PLAYERS   players per lobby, default 12

Note: hits are decided by the shooter's own game, which is smooth on LAN and
fine with friends, but it is not protected against cheaters on a public server.

MATCH RULES AND CHAT
Whoever creates the lobby is the host and picks the time limit and kills to win
in the lobby screen. When the time runs out or someone reaches the kill target,
the match ends, the scoreboard shows the winner, and a new round starts after
12 seconds. Press Enter (or Y) in a match to chat with everyone.

TEAM DEATHMATCH
The host can pick Team deathmatch in the lobby. Players are split into Blue and
Red automatically and kept even. There is no timer: the first team to reach the
kill limit wins. Friendly fire is off, teammates have blue name tags, and the
scoreboard (Tab) shows both teams.

VOICE CHAT
Pick Push to talk (hold T) or Open mic in the lobby or the pause menu, and who
hears you: everyone near you (quieter with distance, from where you stand) or
your team over the radio (team deathmatch).
Browsers only allow the microphone on https pages:
- Online through the tunnel or a cloud host: already https, nothing to do.
- On a LAN: use the "With voice chat" https address the server window shows.
  The browser warns that the certificate is not trusted, because the server made
  it itself. Click Advanced, then Proceed (Chrome) or Accept the risk (Firefox).
  You only do this once per computer.
The torch key in night mode moved from T to B.

FPS AND PING
The top left corner shows frames per second and your ping to the server.

LEAN AND GRENADES
Q and E lean left and right round corners. G throws your grenade; hold G to open
the wheel and pick Frag, Smoke, Molotov, Flashbang, C4 or Claymore (move the mouse
toward one, or press 1 to 6), then let go. Molotovs set the ground on fire for a
few seconds. Flashbangs blind and deafen anyone who sees them go off, you included.

C4 AND CLAYMORES
C4: press G to throw it. It sticks to the first wall, floor or car it touches.
Press X to set off every charge you placed (or G again once you have none left in
hand). On a phone, a DET button shows up while a charge is placed.
Claymore: press G to set it on the floor in front of you, facing where you look.
It arms after a second and a half and fires at the first enemy who walks in front
of it. It does almost nothing to anyone behind it. You carry two of each.

RPG-7
The RPG-7 is back in the loadout. Rockets fly straight, drop a little, and arm
after 5 metres.

SCOOTERS
Big sport scooters are parked on a few streets. Walk up to one and press F to get
on, F again to get off (on a phone, the RIDE button). W opens the throttle, S
brakes and then backs up slowly, A and D steer. The mouse still looks and aims, so
you can shoot while riding, but only with your pistol: it comes out by itself when
you get on, and your main gun comes back when you get off. Hitting a wall fast hurts, and riding into an enemy
fast enough runs him down. Other players see you riding, and the scooters go back
to their spots at the start of each round. F still uses the knife when no scooter
is near (V always does).

BREAKING WALLS
Frags, M79 rounds, RPG rockets and C4 blow holes in walls, shop fronts and the
walls inside the flats. Where there is a room or the street on both sides you can
see, shoot and walk through the hole. A closed building only gets a dark broken
cavity. C4 and rockets make the biggest holes. Everyone in the match sees the same
holes, players who join late included (this needs the new server.js), and the
walls come back at the start of each round. Whole buildings do not collapse.

LADDERS
Some buildings have steel ladders on the street side. Walk into one to grab it:
forward climbs while you face the wall, and walking off the roof edge at the top
of a ladder takes you down. Jump lets go.

DEATH CAM
When you die the game replays what got you: the bullet in slow motion from the
shooter to you, or the grenade's flight, then the camera circles your killer.
Respawn takes 5 seconds.

CHANGING TEAMS
In team deathmatch, open the pause menu (Esc) and press JOIN RED TEAM or
JOIN BLUE TEAM. You respawn on the new side. You can switch every 3 seconds.
A side you pick stays yours between rounds.

NEW GUNS
SCAR-H, SA58 FAL, Kriss Vector, MP7A2, Scorpion EVO 3 and HK G28, in the loadout.

SLOW WALK
Caps Lock turns slow walk on, press it again to turn it off. You move slower and
make no footsteps: other players do not hear you, and soldiers in single player
do not notice you behind them. Soldiers now see in front of them and hear normal
footsteps, sprinting and gunshots, so walking loudly or firing gives you away.

LOWER PING
The server now sends each player one packet 30 times a second with everyone's
newest position, instead of one packet per player per update. Players standing
still send almost nothing, players far away are updated less often, voice uses
half the data, and proximity voice is only sent to players close enough to hear
it. A player whose connection falls behind gets fewer, fresher updates until it
catches up, instead of a queue that turns into seconds of ping.
Ping still depends on distance: host the server close to the players.

REALISM UPDATE
Recoil: each gun climbs hardest on the first round and pulls sideways in its own
repeating pattern. Crouching or lying down steadies it, moving makes it worse.
Getting hit knocks your aim. Rounds passing close darken the screen edges.
Movement: backing up and sidestepping are slower. C while sprinting slides.
Space at a car or low wall vaults over it. Long drops slow you, very long drops hurt.
Bullets: rifles and snipers go through one thin wall with reduced damage.
Sound: walls in the way muffle sounds, rooms ring differently from the street,
your shots echo back off far buildings, and near misses whizz past.
