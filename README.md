# Tinsel TV

A make-believe Christmas music video channel in the style of UK music telly, 2000 to 2013. It has five channels, a request line and a shout-out ticker. Channel 1 plays three real celebrity countdowns: Cliff Richard (2006), Brian Blessed (2008) and Noddy Holder (2010), in the order a fan archivist rebuilt them. Videos play from YouTube.

The whole site is `index.html`, with no build step. YouTube will not play in a page opened from a folder, so run a local server:

    python3 -m http.server

Then open http://localhost:8000.

To change what plays, edit the `V` list (the videos) and the `CH` list (the channels and running orders; the celebrity lists are `CLIFF`, `BLESSED` and `NODDY`) in the script. Each video needs its YouTube ID and its length in seconds.

Where the running orders come from is set out at the bottom of the page. Tinsel TV is a fan-made tribute with no link to any broadcaster.
