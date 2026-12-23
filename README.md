# Tinsel TV

A make-believe Christmas music video channel in the style of UK music telly, 2000 to 2013. It has five channels, a request line and a shout-out ticker. Channel 1 plays six real celebrity countdowns. Ricky Tomlinson and Pixie Lott (2014) use off-air recordings, with the chart numbers read from the screen. Cliff Richard (2006), Brian Blessed (2008), Noddy Holder (2010) and Christopher Biggins follow the order a fan archivist rebuilt. Videos play from YouTube.

The whole site is `index.html`, with no build step. YouTube will not play in a page opened from a folder, so run a local server:

    python3 -m http.server

Then open http://localhost:8000.

To change what plays, edit the `V` list (the videos) and the `CH` list (the channels and running orders; the celebrity lists are `CLIFF`, `BLESSED`, `NODDY`, `BIGGINS`, `PIXIE` and `RICKY`) in the script. Each video needs its YouTube ID and its length in seconds.

Where the running orders come from is set out at the bottom of the page. Tinsel TV is a fan-made tribute with no link to any broadcaster.
