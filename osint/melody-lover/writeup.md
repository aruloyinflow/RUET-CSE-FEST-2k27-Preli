# Melody Lover

**Category:** OSINT

**Provided:** The fragment 6NiecdKt

**Goal:** Follow the trail and find the “real agent”

## Challenge Overview
We only get a fragment, 6NiecdKt. The description says an operative has left a trail of drops across
the web, and we have to follow it and find the “real agent” playing hide and seek.

Flag format: RUETCTF{...}.

## Analysing the Challenge
Key observations:

• Fragment: 8 characters of mixed-case letters and numbers, which looks like a Pastebin ID.
  Searching it directly gave nothing useful.

• Trail: the drops lead across several sites, with decoys among the “agents”.

• Path: Pastebin, YouTube, hidden video frame, Pastebin, Spotify, profile follows, playlist.

Tools used: Pastebin, YouTube, Spotify.

## Methodology
The Pastebin ID. I tried pastebin.com/6NiecdKt and it worked. The paste is titled RUET CSE Fest
2k27 and only holds a YouTube channel link.
![Paste 6NiecdKt, with the channel link boxed in red.](figure-1.png)

*Paste 6NiecdKt, with the channel link boxed in red.*

The YouTube channel. The link goes to RUET CSE Fest 2k27 (@csefest2k27), with 4 subscribers
and 3 videos: Agent Finder (1:06:13), Agent Red and Agent Black Video. The description says
“Must find the real agent to get the flag!!!!”.
![The channel, with its description boxed in red.](figure-2.png)

*The channel, with its description boxed in red.*

Agent Black Video looked like the answer at first because of its #ctf #agent hashtags, but it turned
out to be a decoy. Agent Red is just a music video.
The hidden terminal. Agent Finder is mostly a black screen with noisy, streaky frames. At about
1:00:04 a terminal appears for a second with the prompt [agentdoom@parrot]-[~] and types
another Pastebin link before clearing it (watch?v=e1t4oiAinfk&t=3604s):
  https://pastebin.com/Mec6GUeL
![The Agent Finder video, with its title boxed in red.](figure-3.png)

*The Agent Finder video, with its title boxed in red.*

The name agentdoom is only a hint for later, not the flag.

The Spotify profile. Paste Mec6GUeL holds a Spotify profile link.
![Paste Mec6GUeL, with the Spotify link boxed in red.](figure-4.png)

*Paste Mec6GUeL, with the Spotify link boxed in red.*

It is the RUET CSE Fest 2k27 profile, with 3 public playlists: Mentalist, Devil and Doomsday.
Doomsday has a custom cover and the description “Hey!! CTF??”, so it looked important.
![The Doomsday playlist, with its description boxed in red.](figure-5.png)

*The Doomsday playlist, with its description boxed in red.*

I tried first letters, titles, artists and durations, but all gave gibberish. The playlist only points to the
doom/agent trail.

Followers. The profile has exactly 2 followers, Agent Black and Agent Zero.
![Followers of the fest profile, boxed in red.](figure-6.png)

*Followers of the fest profile, boxed in red.*

Agent Black seemed obvious: it is also on YouTube, and it and the fest profile follow each other.
These flags were all wrong:
  RUETCTF{Agent_Black}
  RUETCTF{agentdoom}
  RUETCTF{agent_black}

A moderator said that following the right path gives the full flag, so there had to be one more drop.
Agent Black’s profile has 5 public playlists (random Bollywood covers), 1 follower and 31 following,
with nothing useful.
![The Agent Black profile.](figure-7.png)

*The Agent Black profile.*

Following lists. I checked whom each profile follows (the full list needs a login). All three follow
many artists, so only the Profile entries matter. The fest profile follows only Agent Black.
![Fest profile following, with Agent Black boxed in red.](figure-8.png)

*Fest profile following, with Agent Black boxed in red.*

Agent Black follows only the fest profile, so the two form a closed loop: a dead end.
![Agent Black following, with the fest profile boxed in red.](figure-9.png)

*Agent Black following, with the fest profile boxed in red.*

Agent Zero follows the fest profile and also Agent Doom, the name from the terminal handle. This
is the branch that goes forward.
![Agent Zero following, with Agent Doom and the fest profile boxed in red.](figure-10.png)

*Agent Zero following, with Agent Doom and the fest profile boxed in red.*

The Real Domain playlist. So the real agent is Agent Doom. Agent Zero looked weak at first (no
YouTube video, not followed back), but it leads to Doom. Agent Doom has one public playlist, Real

Domain (35 songs), with this description:
Real agent real domain!!! Flag!! Take first of each!!!
![Real Domain by Agent Doom, with the description boxed in red.](figure-11.png)

*Real Domain by Agent Doom, with the description boxed in red.*

So I took the first character of every track title in order.
![Tracks 1 to 20 (left) and 20 to 35 (right).](figure-12.png)

*Tracks 1 to 20 (left) and 20 to 35 (right).*

#      Title                                       Char     #      Title                        Char
1      Rasputin                                    R        19     Main Yahaan Hoon             M
2      Utshorgo                                    U        20     Utshorgo                     U
3      Ekaki Mon                                   E        21     Srotoshinni                  S
4      Tumi                                        T        22     Icche Ghuri                  I
5      Cheri Cheri Lady                            C        23     Chand Sifarish               C
6      Tujhe Sochta Hoon                           T        24     _WORLD                       _
7      For A Reason                                F        25     Pakhi                        P
8      { The Dreamer’s Hotel }                     {        26     Labon Ko                     L
9      Labon Ko                                    L        27     Ya Ali                       Y
10     Icche Ghuri                                 I        28     Icche Ghuri                  I
11     Srotoshinni                                 S        29     Na                           N
12     Teri Yaadon Mein ...                        T        30     Ghum (Official)              G
13     Ekaki Mon                                   E        31     _WORLD                       _
14     Na                                          N        32     Cheri Cheri Lady             C
15     Icche Ghuri                                 I        33     Tumi                         T

16      Na                                 N      34    For A Reason                         F
17      Ghum (Official)                    G      35    } Music of Morocco                   }
18      _WORLD                             _

## Getting the Flag
Joining the characters gave the flag. It really is PLYING, not PLAYING: tracks 25 to 30 spell
P-L-Y-I-N-G, and the flag is copied exactly. Some track names differ when logged out (regional
versions), but the first letters are the same.

Flag:

RUETCTF{LISTENING_MUSIC_PLYING_CTF}
Path: Pastebin 6NiecdKt → YouTube channel → Agent Finder 1:00:04 → Pastebin Mec6GUeL →
fest Spotify → follower Agent Zero → Agent Doom → Real Domain first letters.

## Takeaways
• Recognising an ID’s shape can reveal which site it belongs to.

• Obvious leads can be decoys; follow relationships until a path goes somewhere new.

• The playlist description gave the decoding rule, after Doomsday’s gave none.
