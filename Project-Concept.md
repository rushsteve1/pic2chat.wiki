This document is a rough description of what I envisioned when I came up
with the idea of "Pictochat 2".

# Key Points

  - It's a chat app
  - It's a mobile app of some variety
  - You can send text OR drawings OR both, but nothing else

# Interface

The interface should be as reminicent of the original Pictochat
interface as possible. Obviously since we are not on the 2 screens of
the DS, and we don't have a stylus, things won't be exactly the same.

This is what the room join screen looked like

![](https://i.redd.it/i300nz46pgjz.png)

This is what it looked like while chatting

![](https://img1.wikia.nocookie.net/__cb20100814011403/nintendo/en/images/c/cb/PictoChat.jpg)

# Connectivity

This is the part where we get to do the whole "software design and
documentation" bit. Because depending on how we choose to implement the
connectivity strategy greatly changes the way we approach this project.

There are roughly three major options:

  - Server-based API
  - Server-based API with locality
  - P2P local connections

The first approach is the simplest, but doesn't have the local-chat
style of the original Pictochat.

The second approach isn't too hard and replicates the local-chat
somehwat, but requires using some kind of geolocation to fake the
locality.

The third approach is the closest to the original Pictochat but is by
far the most complex, involving some kind of Peer-to-Peer networking
system.

# Mobile Development

There are also a number of ways to create the app itself, again three
ways as I see it:

  - Write native apps for both platforms
  - Use a cross-platform toolkit of some kind
  - Write a Progressive Web App
