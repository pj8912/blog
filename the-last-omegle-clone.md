# The Last Omegle Clone You’ll Ever Need

We used to click Next to meet a different person. Then we started doing it to entire websites.

![A closed website leads to a new sign-up form, then another search for a replacement, in a repeating loop.](images/01-the-switch.png)

*The part of random chat nobody signed up for.*

You open the site you used last week. It’s gone.

You search for “Omegle alternatives” again. The first result looks familiar. The second wants you to sign in before you can see whether anyone’s there. The third works, so you bookmark it and send the link to a friend.

A week later your friend writes back. “Which one are we using now?”

All you wanted was to talk to someone for five minutes.

[Omegle shut down in November 2023](https://ny1.com/nyc/all-boroughs/ap-top-news/2023/11/09/video-chat-service-omegle-shuts-down-following-years-of-user-abuse-claims) after years of scrutiny over abuse on the platform, including the exploitation of children. Any attempt to bring back the good parts of random chat has to reckon with that history.

For people who missed those chance encounters, one thing was especially frustrating. Everyone was still out there. The one place they knew to look for each other was gone.

## Ten clones, ten waiting rooms

Imagine that everyone who used one site moves to ten different replacements. You can copy the layout, put the two video windows back in the right places, and make the Next button exactly the right shade of blue. You still have ten separate waiting rooms.

You find a clean, fast site with barely anyone online. The busy one has ads all over the screen. Another puts a feature you liked behind a subscription. You end up choosing a site based on where everybody else went.

And then there’s the sign-up form.

Some services ask for an account before you can start chatting. A login can help an operator deal with repeat abuse. It also gives the service a lasting way to connect your visits. If you register with an email address, the operator can associate whatever activity it records with an address you may have used for years.

That’s a lot of trust to put in a site you discovered three minutes ago. What does it keep? Who can get at it? If you stop visiting tomorrow, how long does the account stick around?

Each time you move, you have to ask those questions all over again. The old site may still have your details long after you’ve forgotten its name.

Even a site that sends video directly between two people can control every introduction. If one company runs the only waiting room, it can change the price of admission, rewrite the rules, or close the doors. You can always leave. The hard part is getting everyone else to pick the same place next.

**What if you could change the app you use and still meet people on the same network?**

## That’s why Domegle exists

[Domegle](https://github.com/domegle/domegle) is an open-source, peer-to-peer random chat app for adults. You open it, press **Start**, and the app looks for someone else who wants to talk. You can use your camera and microphone or stick to text. Press **Next** when you’re ready to move on.

There’s [no account to create, no email to verify, and no subscription](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/public/index.html#L148-L216) to unlock the next conversation. You can leave the nickname as “stranger.”

Imagine someone holds up a pen and asks if you can draw a cat in thirty seconds. You both disappear below the camera. You come back with a perfectly respectable tabby. They’ve drawn what appears to be a toaster with ears.

![Two strangers on a video call hold up their hurried cat drawings after a thirty-second challenge.](images/02-just-a-chat.png)

*Thirty seconds, two cats, and a generous interpretation of what counts as a cat.*

You laugh, show each other the real cats, and go your separate ways. That can be the whole relationship. It’s one of the few experiences online where an exchange can be worth having even if neither person ever follows the other.

Domegle takes that idea seriously enough to build the software around it. **Your device can arrange the next introduction itself.** It needs a way to reach other devices. It has no use for your inbox.

## Who picks the next stranger?

Say you open Domegle in a browser. Your tab downloads a program that knows how to join the network. Part of it is written in Rust and compiled to [WebAssembly](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/README.md), so the browser can run it locally. Your tab is now a participant in the network, or a *peer*.

On its first visit, your tab has the same problem you do. It doesn’t know anybody.

**Getting an introduction.** The app comes with a ticket for a [bootstrap node](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/bootstrap/README.md), sometimes called a seed. A ticket contains a network identity and information about how to reach it. Your tab sends its own ticket and gets a sample of up to 32 other peers in return.

Here’s the clever part. Ordinary peers can answer that same request. If your tab hears about one person, that person’s device can introduce it to others. Soon your tab has its own changing list of people to try. The dedicated seed stays out of the chat.

**Agreeing to chat.** Your device [shuffles its eligible contacts](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/src/node.rs#L706-L739) and asks one of them to chat. Their app checks whether they’re looking too. If they’re busy, yours tries somebody else. When they accept, the two devices already have an open connection through a networking library called **iroh**.

![A browser gets contacts from a bootstrap node. Two browsers then arrange a match through an encrypted iroh relay and exchange voice, video, and text over a direct WebRTC connection.](images/03-a-call.png)

*One browser call from introduction to conversation. An iroh relay forwards the encrypted introductions and setup messages. Here, WebRTC finds a direct path for the conversation.*

**Starting the call.** The browsers now need to agree on things like video formats and network addresses. That exchange is called *signaling*. Domegle sends those messages over the iroh connection the pair already opened. There’s no central Domegle service deciding who gets paired or processing every call offer.

Then **WebRTC** takes over the live call. When a direct route works, your camera and microphone streams travel between the two devices. Text prefers the WebRTC data channel too. If it hasn’t opened, [Domegle can still send text over iroh](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/public/app.js#L605-L626) while the match stays connected.

You can actually see the difference. Send a message just as a match begins and you may spot **via iroh** beside it. Send another after the video connects and the label may be gone.

## What stays private?

Domegle’s [project FAQ](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/public/index.html#L148-L216) says it has no telemetry. A review of the published client code found no built-in usage analytics reporting what you do in the app back to Domegle. And because you never register, there’s no Domegle account tying your chats to an email address.

Your device still needs a network identity. The browser [keeps a key locally](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/public/app.js#L98-L112) so it can reuse the same peer ID when you reload. A direct call can [reveal your public IP address](https://www.rfc-editor.org/rfc/rfc8828.html#section-3) to the other person. A web host may also keep access logs, and the [desktop app](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/desktop/web/app.js#L274-L300) can contact GitHub to check for updates.

Even a direct video call can start with help from a relay. Browser security rules mean [iroh uses a relay in web tabs](https://docs.iroh.computer/languages/wasm-browser#no-direct-connections). The relay forwards encrypted traffic between the peers. It can’t read the contents. The choice of partner stays with the two devices.

**Account-free chat still calls for judgment.** The project is [for adults only](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/public/index.html#L62-L80), and the [web client has no built-in reporting or moderation](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/README.md#notes-and-limits). The person at the other end can record what you share. Keep identifying details out of view, and use **Stop** if you want to leave without starting another match.

## What if the Domegle website disappears tomorrow?

This is the question every Omegle replacement ought to answer.

Imagine you use Domegle through a website a friend hosts. I use the desktop app. Someone else uses Android. Even though we came in three different ways, our devices can discover one another.

Now your friend decides to stop paying for the server.

Your bookmark breaks. That’s annoying. But my desktop app and the Android client can still find peers. You can open another compatible web copy, run the web client locally, or install the app. As long as we can reach peers on the same network, we can still meet.

![On the left, a central matchmaking outage stops new introductions. On the right, one website closes while another web client, a desktop app, and an Android phone can still reach each other.](images/04-if-a-site-closes.png)

*A single operator can close one website. Other clients with working network connections can keep making introductions.*

**You can switch websites without asking everyone else to move with you.**

The [web client](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/README.md#deploy) can be served from an independent HTTPS site. You can also [build and run it locally](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/README.md#build). The [desktop app](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/desktop/README.md) runs its own networking code on your computer, and the [Android app](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/android/README.md) runs it on your phone. All four ways in can lead to the same people.

A second website solves the problem of where to get the app. There’s still the question of who introduces you to your first peer.

## You can give the next person a way in

If your tab already knows a few reachable peers, it can keep asking them for contacts. A new tab with only one unreachable seed has nobody to ask. The web client ships with [one default seed ticket](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/src/node.rs#L33-L37). A community can run another bootstrap node and share its ticket. Paste that ticket into [Settings](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/public/app.js#L695-L708) to add another way in.

![A new tab gets no reply from its only seed. After receiving a different seed ticket it can request contacts from another bootstrap node that knows reachable peers.](images/05-a-way-in.png)

*An extra ticket gives a newcomer another place to ask for introductions. The seed never needs to join a video call.*

You can [run a seed](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/bootstrap/README.md) on an always-on machine. The Android source even includes a [Run as bootnode switch](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/android/app/src/main/java/net/domegle/android/ui/ChatScreen.kt#L588-L638). It lets a phone make introductions in the background without accepting chats. Someone who’s finished talking for the evening can still help two other people meet.

Communities can take on more of the infrastructure if they want to.

- **iroh relays and DNS** help devices reach one another. Relays forward encrypted traffic. DNS can help find network addresses. Communities can run [both services themselves](https://github.com/domegle/domegle#iroh-relay-and-dns). Directing the apps to those services can require changes to [how the client builds its iroh endpoint](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/src/node.rs#L820-L846).
- **STUN** helps a device learn what address its router presents to the outside world. That can be enough for two browsers to find a direct route.
- **TURN** can forward a call when restrictive networks block that route. The operator supplies bandwidth for the duration of the call. That’s a bigger commitment than answering an occasional request for contacts.

The [desktop configuration](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/desktop/docs/config.md) lets you supply [STUN and TURN servers](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols). The [web version](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/public/app.js#L50-L56) in this revision ships with STUN entries only. A host can edit that list to add TURN. The [self-hosting guide](https://github.com/domegle/domegle#self-hosting) covers the pieces you can run yourself.

You can use Domegle for years without running a single server. What matters is that the [code for the apps and the bootstrap node](https://github.com/domegle/domegle) is public. If the original maintainers move on, another group can keep developing the software, hosting it, and helping new people get connected.

## Let Next mean what it used to

Think about that message from your friend. “Which one are we using now?”

With Domegle, you can finally say, “Use whichever one works for you.” You can be on Android, your friend can run the desktop app, and a third person can host the web version. All three of you can help the same community grow.

[Get the Windows or Android app](https://github.com/domegle/domegle/releases), [run the web client](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/webchat/README.md), or [host a bootstrap node](https://github.com/domegle/domegle/blob/ff1651a63680507a9582d25f3bb9fa95f86c99c6/bootstrap/README.md) so someone else can find their first stranger.

That’s what makes Domegle **the last Omegle clone you’ll ever need**. Press Next to meet another person. You’ve done enough looking for another website.

Keep a pen handy. You might have thirty seconds to draw a cat.

---

*This article follows [Domegle’s public source at revision ff1651a](https://github.com/domegle/domegle/tree/ff1651a63680507a9582d25f3bb9fa95f86c99c6). The illustrations show example conversations and network paths.*
