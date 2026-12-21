# Practice chat

A private practice chat for streamers. Press **Start**, talk like you're live, and a small crowd of AI chatters reacts to what you say in real time. They answer when you greet them, tell you about their day when you ask, joke, backseat and keep running jokes going. Only you see it, so you can practice talking to chat.

## Features

- **Listens to your mic** and shows what it heard. You can also type to chat.
- **Answers you directly**: "hey chat, how's everyone doing?" gets real replies within a few seconds.
- **Realistic pace for a small channel**: Quiet, Small, Busy or Packed.
- **Chat vibes**: Moist-style (short and deadpan, emotes, running jokes), Hype, or Cozy regulars.
- **Sees your stream**:
  - **Stream link** (Twitch, YouTube or Kick): works in the installed desktop app. It uses `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`) to grab a frame every 20 seconds.
  - **OBS Virtual Camera**: no delay. In OBS press *Start Virtual Camera*, then press *Watch OBS Virtual Camera*.
- **Sponsor practice**: enter a sponsor and chat will joke about it during your ad read.

## Where it runs

The AI chatters, voice input, stream watching and desktop app all come from Claude's artifact features, so the full version runs inside Claude.

Opened anywhere else, such as GitHub Pages in Chrome, the page still works but uses **basic chat**: canned replies with no AI. Voice input works through Chrome's speech recognition.

All chatter names are made up.
