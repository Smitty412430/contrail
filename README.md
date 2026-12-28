# Contrail

An arcade dogfight for one player, or two online, that runs in your web browser. No install, no account.

Pick the Kestrel, a propeller fighter with guns only, or the Peregrine, a jet with guns, lock-on missiles and flares. Launch from the carrier, see how many waves you last, and land to repair and rearm.

**Needs a keyboard or a controller.** It does not have touch controls, so it cannot be played on a phone.

## Playing a friend online (new, and lightly tested)

1. One of you chooses **Play a friend online**, then **Get a code**, and sends the friend the link or the six-character code.
2. The friend opens the link, or chooses **Play a friend online** and types the code.
3. Both press **Ready**. You each fly your own aircraft, full screen, against each other. First to three rounds.

Good to know:
- You both fly the same aircraft. Whoever made the room chooses it.
- You pass each other head on, then the guns come alive. Crashing gives your friend the round.
- There are no waves and no carrier landings online.
- Pausing, or switching to another tab, stops the fight for both of you.
- Both need the same copy of the game. If it says the copies differ, both reload the page.
- Some home, work and phone networks do not allow a direct connection. The game then says so. A phone hotspot for one of you may get round it. There is no paid relay behind this game to fall back on.
- It has been tested between two Chrome browsers on one computer with pretend delay and loss, not yet between two real houses, nor in Safari or Firefox.

What it contacts, only once you make or join a room:
- **Three free public message services** (broker.emqx.io, broker.hivemq.com, test.mosquitto.org) pass the first hello between you. They see your internet address and a scrambled note, not the room code or its contents. Any one of them is enough.
- **Two free address services** (Google and Cloudflare STUN) tell your browser its own internet address. They see that address.
- **Your friend's computer.** The fight itself goes straight between the two of you, encrypted, so each computer learns the other's internet address, as with any direct call. Only play with people you know.

No names, accounts or messages are sent, and the game keeps no record.

## Controls

| Action | Controller | Keyboard |
| --- | --- | --- |
| Fly (pull back to climb) | Left stick | W A S D or arrows |
| Look around | Right stick | |
| Guns | RT | Space |
| Missile, once locked (Peregrine) | LT | F |
| Flares (Peregrine) | B | G |
| Throttle up, down | RB, LB | Shift, Z |
| Rudder left, right | D-pad left, right | Q, E |
| Cockpit or chase view | Y | C |
| Launch, back to the carrier, call it off | A | L |
| Next target | X | T |
| Look behind | Press right stick | V |
| Pause | Start | P or Esc |
| Start again | From the pause menu | R |
| Sound on or off | From Settings | M |

- Put the round sight on the gold ring, not on the enemy. The ring is where your rounds and the enemy will meet.
- Short bursts keep the guns cool.
- To land, follow the blue marker, then fly through the squares to the deck.

Settings and best scores are saved in this browser only.

## Credits

Built with three.js. The aircraft, carrier, pilot and buildings were made for this game. All sound and music is made by the game as it runs. Playing alone, the game makes no outside requests.

## three.js licence

The MIT License

Copyright © 2010-2026 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
