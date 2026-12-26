+++
title = "Lindalë"
date = 2026-08-31
+++

This is a little different, and a lot longer, I haven't started this project's repo yet but I wanted to keep a LOG.md
for it, this will get separated at some point and given it's own project, for now it lives here.

# 31-AUG-2026 through 2-SEP-2026, off and on

I have a lot of computers, and a lot of audio equipment. To hand, I have like, four audio interfaces of various sizes
and profiles, a Kemper, about a dozen computers, a record player, a synth rack, and several other noisemakers and
noisetakers around the house. I _hate_ that my audio is stuck in whatever machine makes it, and I really want to be able
to ship audio from any source to any sink with some nice interface.

"In the olden days", as _Mayhem_[^1] likes to say despite my protestations, you'd have everything run to a patchbay. All
your sources, all your sinks, routed to a bay where you could use shorter 'patch' cables to connect any source to any
sink.

I have a couple of those too (some for video, most for audio).

Routing is the most fundamental audio engineering problem, and I am _awful_ at it. Not for being unable to solve the
problem, but for being able to get myself to crawl around, run the cables, organizing, labelling, all of it. It sucks. I
understand the value, I get the appeal, it would be nice to do this analog, but at the end of the day WiFi is pretty
quick now and I've already paid this tax once with ethernet, I should be able to build a software patchbay pretty
easily.

This was roughly where I started in 2007 when I had a way simpler version of this problem and first read about JACK.
I've been on this quest for years. Networking is always just a little more magic than I like, and I've experimented
routinely with iterations of the technology over years, today represents my first attempt of this experiment.

Firstly, nix makes this all a lot nicer. Most of my machines are NixOS. My Mac runs nix-darwin, and I have a Windows
machine, and Mayhem has a Windows machine. She will be getting moved to NixOS soon though so we can ignore that one. My
wife has a Mac that is also presently excluded from this project, though I suspect it'll get included soon enough, it'll
be on base OSX[^2]. This means the majority of my problem is fixed _en masse_ by writing a good nix module.

Secondly, there exists some good tooling already. Pipewire and Wireplumber are pretty nice, especially in the context of
an LLM writing the configs for you. Roc-streaming has some tools for sending audio over the network that work pretty
well, if still having limitations from their relative newness[^3]. So the problem is really just plumbing, not new
territory (yet).

The shape of this problem is not all that distinct from my homelab, so I knew I wanted to cadaster all my various
interfaces, hosts, and similar in nix. I also knew I wanted to start with something relatively simple, so the signal
path would be from my Synth, through an interface to a host machine in a SFF, through to my main machine and into a
virtual device that Ableton could see. The SFF is named `maiasaura` and the main machine here is `hedges`, the interface
on maiasaura is the `ES-9` interface by Expert Sleepers. So the path is:

    Fat Bass from Synth voice -patch-> ES-9 -usb-> maiasaura --roc-> hedges via roc-vad -> Ableton

more or less.

The Pipewire worked out of the box almost immediately. The ES-9 has a lot of parameters though and it's channel mapping
is non-obvious and in fact, configurable via SysEx. So we can't assume it will always be configured the same, we have to
be pro-active, this isn't too hard though, because we want to model these anyway, I'll spoil the final shape of it,
there is only one thing modeled right now so not sure if this is going to be the schema I stick with, comments inline:

```nix
{
  es9 = {
    displayName = "Expert Sleepers ES-9";
    # pulled these from the device directly
    usb = { vendorId = "2485"; productId = "50e0"; };
    formats = [ "S24_3LE" ];

    rates = [ 32000 44100 48000 88200 96000 ];
    defaultRate = 48000;

    packetInterval = 125; # 𝜇s

    capture = {
      channels = 16;
      map = [
        { name = "analogue"; first = 1;  count = 14; connector = "3.5mm TS"; coupling = "dc"; }
        { name = "spdif";    first = 15; count = 2;  connector = "toslink"; }
      ];
      default = "analogue";
    };

    playback = {
      channels = 16;
      map = [
        { name = "main";     first = 1; count = 2; connector = "1/4in TRS balanced"; coupling = "ac"; }
        { name = "aux";      first = 3; count = 2; }
        { name = "spdif";    first = 5; count = 2; connector = "toslink"; }
        { name = "es5";      first = 7; count = 2; connector = "GT1 header"; }
        { name = "analogue"; first = 9; count = 8; connector = "3.5mm TS"; coupling = "dc"; }
      ];
      default = "analogue";
    };
  };
}
```

Having the es9 in nix is critical because I need to share a common definition for both the host and sink machine when
transmitting audio. I used this to generate a few manual systemd units that currently just uses `roc-toolkit` to create
a few systemd units to frontend this device to `hedges`. I don't like how it works right now at all, it's quite manual,
but the above shape is a pretty straightforward submodule, but I want to enumerate another nontrivial interface module
or two (I have at least a UMC404, UMC1820, a Kemper, or my Lav mic hub to represent like this, it'd be nice to have some
of my eurorack modules wired up that way as well) before committing to a design. The problem is that, especially for the
ES-9, I may want many configurations of the same device, and it would be ideal to be able to switch between them easily
at runtime. I would want to both be able to dynamically reconfigure and update all that device's clients, as well as
switch between preloaded configurations held in the nix configuration. That'd solve a problem too -- where I keep those
things. This would require something smarter than just a `roc-toolkit` though.

One thing I already do in my lab in a couple places is 'reflective configuration'. My DNS records work like this. I don't
maintain any zonefiles directly, instead I have a `dns` module that looks at all of the nixosConfigurations defined in
the same flake. From this it gathers metadata about which zones the caller wants to be in, and outputs a zonefile for
`nsd`.

Setting up an audio fabric with a nix-module would work the same way. A natural model is a star topology, every host
sends all of its audio to a hub, the hub sends it back out to clients. This was my initial plan but I realized quickly
that this would get unweildy to do entirely in nix. I ended up with a kind of 'duplication/bad coupling' fork, where the
hub really needed to either own all the device assignment (to make mapping easier) or I needed to duplicate it in both
places (which is brittle). The problem is audio interfaces aren't really 'always on' devices, especially the ES-9.
They're also potentially pretty dynamic in terms of their configuration, and I might not always have them plugged into
the same host like with my Zoom recorder or the Lav hub.[^4] The star topology also has latency implications. Most of my
network is flat or flattenable, a network hop is ~17ms of latency, unavoidably, for me (by measurement). So I'm at a
34ms floor assuming every hop is ethernet. My synths are going to be over WiFi, and a number of clients may be as well,
that adds additional tax, so a P2P topology is much preferred.

I also realized I'd need to manage a whole bunch of systemd units, across a bunch of machines, and that just made me
feel sad.

Usually the problem with P2P meshes is sharing an accurate state of the mesh with all the clients. In my case, Nix
solves that for me. I always know the current as-designed state of the mesh, and so I can execute queries to establish
the as-running state of the mesh against a known oracle. "You're supposed to behave like this but you don't."

That map could also identify 'hub' machines which can speak to the whole network directly, these nodes would work to
coordinate routing between arbitrary nodes in the grid. This is pretty close to ideal to me, because it more or less
hides the host entirely.[^5] I can imagine the interface to this eventually just being a like, a Reason/VCV Rack style
rack showing all these devices panels and I drag cables between them. I suppose they're grouped by their host.

Whenever a mesh member is deployed, it can notify others that there is a new version, they can update to match any
definition changes proactively. I don't know if this is passive or if I want to make the deploy also 'know' to 'update'
the whole cluster. I suppose ultimately it's a reportable thing, the deploy can iterate until convergence happens on the
new version.

In any case, this lets me both routeplan around the network for situations where latency is tolerable, but in an ideal
the nix module would provide a virtual interface on a flat VLAN between all clients, or failing that the hubs could
maintain a list of tunnels that get reaped when they're no longer needed. I haven't sorted out the details.

I'm not quite ready to dive in here, for now I have a setup that makes my synth usable again which is a big improvement,
and I have some other projects underway simulataneously with this one.

[^1]: Mayhem is my daughter. She is five years old.

[^2]: To be honest, I am frequently frustrated by nix-darwin. This is not the fault of the nix-darwin people or their
    heroic work to fight against the OSX platform. My frustration instead lies with the stupid software I depend on that
    exists only on these platforms. This to say, Ableton, iRacing, support Linux!

[^3]: `roc-vad`, for instance, appears to only support 16 bit audio, which is fine in the short term but I generally run
    my studio at 96/24, to match my main interface the UMC1820. It's currently version 0.0.4 though so one can hardly be
    blamed. For the moment this isn't a blocker, but it is something that I'll need to deal with before too long.

[^4]: GAS is a natural, common response to chronic depression.

[^5]: Something something Stargate reference.
