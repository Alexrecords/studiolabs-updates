<p align="center"><img src="art/banner.svg" alt="Wavebooth. Your whole studio. Zero dollars." width="100%"></p>

<p align="center"><a href="https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Setup.exe"><img src="art/download.svg" alt="Download Wavebooth for Windows" width="380"></a></p>

<p align="center">🐧 On Linux? <a href="https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Linux.deb">Get the Linux version</a></p>

<p align="center">🆓 Nothing locked &nbsp;·&nbsp; 👤 No account &nbsp;·&nbsp; 🔒 Your songs stay on your PC</p>

<a id="download"></a>

## 🚀 Get it

### 🪟 Windows

1. ⬇️ [Download `Wavebooth-Setup.exe`](https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Setup.exe) (about 100 MB, for 64-bit Windows 10 or 11).
2. 🖱️ Open it and follow the steps. Already have Wavebooth? Close it first.
3. 🎓 Start the tutorial, or just drag in a beat.

When there is a new version, the app shows an **Update** button.

### 🐧 Linux

For 64-bit Intel and AMD computers.

- **Ubuntu, Linux Mint or Debian:** [download `Wavebooth-Linux.deb`](https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Linux.deb) (about 95 MB), open it with your app installer and press Install.
- **Other Linux systems:** [download `Wavebooth-Linux.tar.xz`](https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Linux.tar.xz) (about 95 MB), unpack it and open the file called `wavebooth` in the folder.

The Linux version is new and hasn't been tried on many computers yet. If something doesn't work, [tell us here](https://github.com/Alexrecords/WaveBooth/issues). Your own plugins and M4A export only work on Windows for now. When there is a new version, the **Update** button opens this page, and you download it here again.

### 🛡️ What Windows might say

**"Windows protected your PC"** is a blue window you may see when you open the installer. Windows shows it for apps it doesn't know yet, and Wavebooth isn't code-signed, so it can't show a verified publisher. If you got the file from this page, click **More info**, then **Run anyway**.

**If your antivirus blocks the file,** leave your antivirus on and don't open the file. [Tell us here](https://github.com/Alexrecords/WaveBooth/issues) and we'll look into it.

**Good to know:**

- 🌐 The app only goes online to check for updates, to download the Splitter the first time you use it, to get a spelling dictionary, to send a problem report when you press Send, and to work on a song with a friend when you ask it to
- 🎙️ Your recordings stay on your computer. Nothing you make gets uploaded. A song only goes to a friend when you send it, straight from your PC to theirs
- 🗑️ Changed your mind? Uninstall it like any other app, in Windows Settings > Apps. On Linux, remove it in your app store, or delete the folder

<p align="center"><img src="art/wave.svg" alt="" width="100%"></p>

## 🆕 What's new

### 🎙️ 0.9.17
🎙️ **Recording starts where you put the white line.**

- 🎙️ Put the white line anywhere and press Record: it records from there. Before, with Loop turned on, it jumped back to the start of the loop
- 🔁 With Loop on, it records from the white line to the end of the loop, then keeps going round the loop so you can do more takes

<details>
<summary><b>🕰️ Older updates</b></summary>

### 0.9.16
🎤 **Vocal Tune is easy to find now, FL Studio presets can come in together, and Wavebooth works on Linux.**

- 🎤 Tuning your voice has its own button at the bottom now: **Vocal Tune**, with one big slider. Left is your own voice, right is fully tuned. It was called Pitch Tune before
- 🎭 **Voice Changer** has its own button too
- 🟢 A green dot shows which of the two is on
- 🎛️ Add several FL Studio presets at once: pick all the presets of one song together, say what each one is for, and Wavebooth sets up the tracks, groups and reverb for you
- 🎚️ One-Knob Enhancer on mode D sounds closer to FL Studio. Songs that use mode D will sound a little different, mostly softer
- 🐧 Wavebooth works on Linux now
- 🔌 Your own plugins and M4A export are only in the Windows version for now
- 📄 The terms now say Windows and Linux

### 0.9.15
🎛️ **FL Studio presets and projects come in much closer to FL now, and the whole app was checked for bugs again.**

- 📂 Projects from FL Studio 25 and 26 open now. Before, they didn’t open at all
- 🕰️ Projects and presets from old FL versions (9 to 11) keep their effects and their automation
- 🔌 FL presets use your own plugins. If you have the plugin on your PC (a newer 64-bit one), it plays with the knobs from the preset
- 🧩 Presets made with Patcher open now
- 🥁 Gross Beat presets come in with their own stutters, half speed, gates and stops
- 🤖 Vocodex and Fruity Vocoder presets come in. In an FL project, the vocoder finds the track it should make talk
- 📈 Maximus and WaveShaper presets come in with their own curves
- 🎚️ Knobs from Limiter, Delay 3, Reeverb 2, Parametric EQ 2, Balance and the stereo effects are read better
- 〰️ Frequency Splitter and Frequency Shifter work too
- 📉 Automation from FL projects stops at the right lowest and highest point
- 📋 After you add a preset you see what plays what, and what is missing
- ✨ 5 new effects for any track: Beat Patterns, Vocoder, Frequency Shifter, Three-Band Mixer and Drawn-Curve Maximizer
- ↔️ New knobs: Echo width on Studio Reverb and Echo filter on Filtered Delay
- 🩹 A damaged preset now tells you what is wrong in plain words, and the rest of it still comes in
- 🔧 If you change the scale or add a plugin while “Describe a sound” is still working, your effects no longer get mixed up
- 💾 Your old songs open and sound the same

### 0.9.14
🔧 **A bug fix update. The whole app was tested again in every strange way we could think of, and these things are fixed.**

- 🎹 Shortcuts work on every keyboard. On a German or French keyboard, Ctrl+Z and the others now go by the letter on the key
- 🗂️ Damaged sound files no longer silence your song. Broken or cut-off WAV and AIFF files open with the part that still works
- 🎼 MIDI files that are damaged, very big or have a strange tempo open normally instead of freezing the app
- 🎵 Notes that never end in a MIDI file are kept, instead of left out
- 📂 Opening or dropping another song while Wavebooth is busy, like exporting, waits until that is done
- 🛟 If a song file is damaged, the song you had open stays as it was
- 🖱️ Ctrl+Z, Delete and S wait until you let go of the mouse, so a clip you are dragging can’t get messed up
- 👆 Double-clicking Export makes one file, not two
- 🎙️ Recording in stereo: the clipping and silence warnings listen to both sides, and so does the wave you see while recording
- 👥 Harmonies and split parts keep the same Sends as the track they came from
- 🎢 Notes that slide, from FL Studio songs, still slide right after you split them or press play halfway
- 📋 Pasted notes always end up inside the clip, and the clip grows when it needs to
- 🎶 Moving a chord or melody to the edge of the editor keeps its shape, and very low or high notes no longer disappear
- 🔇 Merging clips leaves muted ones out, so they don’t suddenly play
- 🎚️ Moving a slider with the arrow keys can be undone
- 🏷️ A song with a very long name can be exported
- 💾 Your old songs open and sound the same

### 0.9.13
🎉 **The biggest update so far. Open FL Studio projects, make songs with friends, use your own plugins and much more.**

- 📂 Open a whole FL Studio project: drop the .flp (or the zipped version) on Wavebooth, and the tracks, clips, notes, tempo, mixer and effects come in. A window tells you what is different
- 🥁 Sounds from your FL project, like 808s and drums, keep playing as the instrument of their track
- 🤝 Work on songs with friends: click Share and send the link. Your friend gets a copy, adds their part and sends it back, and you pick what goes in your song. You both need Wavebooth open at the same time
- 🔌 Use your own plugins: click My plugins… under Effects or Instrument. Most newer 64-bit plugins work, but older ones and FL Studio itself don’t. If a plugin crashes, your song keeps playing
- 📸 Bring your BandLab presets: open Effects, click Copy BandLab preset…, and paste a screenshot of it. The effects and knobs fill in by themselves. It sounds close to the original, not identical
- ✂️ Songs from BandLab come in as separate clips, each where it belongs, instead of one long recording per track
- 🤫 Right-click any recording and pick Cut out the silence to do the same to it
- 🎯 Mastering asks where your song is going. Pick Spotify, Apple Music, YouTube, SoundCloud, TikTok or a club, and Wavebooth sets the right loudness for it
- 💿 Export as FLAC: the same quality as WAV in a smaller file
- 🍎 Export as M4A, which plays on iPhones and most other devices
- 🗂️ Stems can be WAV, FLAC, MP3 or M4A. Pick Stems at the top of the Export window
- 🔀 Send a track to a group as well, so several tracks can share one reverb. Groups can go into other groups, and have their own left/right knob
- 🦵 Make the bass step back when the kick hits: put Comp, Gate & Limiter on the bass and pick the kick under Comp listens to
- 🎛️ 12 new effects: Comp, Gate & Limiter, Shimmer Reverb, Auto Wah, Transient Shaper, Extra Voices, Reverser, Blend Filter, Pan & Volume Wave, Left & Right Mixer, and a new chorus, flanger and phaser
- 🔉 The Delay has a Low cut knob, so echoes don’t get muddy, and an exact time in ms. The Gater can pump
- 🔇 Mute one single clip: right-click it and pick Mute clip
- ✂️ Splitting cuts exactly where the white line is, however small the piece, and the pieces stay where you cut them. Press S, or right-click and pick Split at the white line
- 🍔 Click ☰ again to close the menu, and the tutorial no longer covers it
- 📈 A volume line sounds the same when you press play in the middle of it
- 📄 The terms and privacy text now cover working with friends, your own plugins and the new export formats
- 💾 Your old songs open and sound the same

### 0.9.12
🔧 **A bug fix update. The whole app was checked, and these things are fixed.**

- 🌊 Copy a line from one knob and paste it on another, and it keeps its shape. Pasting left and right on volume used to make parts way too loud
- 🎛️ Copying an effect also copies how it changes during the song, and a switched off effect stays off
- 🎹 Exporting as MIDI leaves muted tracks out and follows Loop range only
- 🥁 Ctrl+Z while you record drums no longer loses what you just played
- ◀️ Reverse a clip and its fade in and fade out trade places too
- 🪄 Smart Tools no longer listens to groups you muted, and never adds an empty part
- 👥 Harmonies and split parts stay in the same group as the track they came from
- ✍️ Typing a sound always sets the knobs right. Some mixes of words set an EQ too low
- ⏳ Exporting no longer waits for changed voices on muted tracks
- 🔢 A song stays at 64 tracks and a track at 20 effects, however you add them
- 📄 Clearer terms: you can use the free beats and sounds in songs you sell, plus more about privacy and credits
- 💾 Your old songs open and sound the same

### 0.9.11
🚩 **Something not working? Now you can tell us right from the app.**

- 🚩 New: Report a problem. Click ☰, or look on the left of the home screen. Type what went wrong and press Send. You don't need an account
- 👀 You see everything before it's sent, and you can change it. Your songs and recordings are never sent
- 🐙 Have a GitHub account? You can post it here instead, where everyone can read it
- 🔔 When a new version is out, Wavebooth asks if you want to update when you open it. Pick Update now or Later
- 🔄 You can also check for updates from the home screen. The button is on the left, under Settings
- 🏠 Click the Wavebooth name at the top of the studio to go back to your songs
- 📄 The terms and privacy text now covers problem reports

### 0.9.10
🚀 **Seven new things at once: free beats, a beat that makes room for your voice, song versions and more.**

- 🕘 Song versions: go back to how your song was earlier today or on another day, even if you deleted a take since. Click ☰, then Song versions
- 🎤 Your beat can dip a little whenever you rap or sing, so your voice stays on top. Open the Mixer and click Dip beat
- 🎚️ Track groups: put all your ad-libs in one group with one volume and one set of effects. Click ⋮ on a track, then Group
- 🌊 Effects can change during your song. Click the A on a track, pick a knob and draw how it moves
- 🗣️ Put an echo or reverb on just one word, or make a part go muffled right before the drop. Right-click the clip, then Change the sound here
- ✍️ Type a sound, get effects: open Effects, type something like "dark trap vocal with lots of echo" and press Enter
- 🪄 Smart Tools: right-click a clip with notes or drums, and the app adds more bars, a bass, chords, a melody or drums that fit
- 🎵 29 free beats: click New song, then Use a free beat. Every part is on its own track, so you can change it
- 🔁 227 loops that follow the tempo and key of your song, and 194 single sounds. Find them under Library at the bottom
- ✨ Three new effects: Echo Throw, Reverb Throw and Volume
- 📍 With Free move on, the points on a line can go anywhere
- 🔧 Master FX in the Mixer now opens the effects of the whole song
- 💾 Your old songs open and sound the same
- ⚠️ Songs that use the new things need this version. In an older one they sound different or don't open

<p align="center"><img src="art/beats.png" alt="The Library with 29 free beats" width="80%"></p>

<p align="center"><img src="art/moves.png" alt="Making an effect change on one word" width="80%"></p>

### 0.9.9
🔧 **A big bug fix update for the whole app.**

- 🛟 If Wavebooth crashes and gets your song back, Save goes to that song again, so you don't end up with two
- 🎤 When the idea generator changes the BPM, your vocals stay on the beat
- 👥 Harmonies come out as loud as the vocal they're made from
- 🎭 A track with a changed voice keeps that voice after you use the Splitter on it
- ↩️ One Ctrl+Z takes back a detected BPM all the way
- 📋 Pressing Ctrl+Z while a menu is open no longer copies a track by accident
- ⌨️ Esc closes Mastering and the other windows every time
- ⏹️ Cancel works right away when you export
- 📊 Exporting one track shows how far along it is, and you can cancel it
- 🔧 Plus a bunch of smaller fixes
- 💾 Your old songs open and sound the same

### 0.9.8
🥁 **The Splitter now pulls a song apart into 7 parts, with the drums split up too.**

- 🥁 Get vocals, kick, snare, toms & percussion, hats & cymbals, bass, and everything else, each on its own track. Right-click a song on a track, click **Splitter** and pick **7 parts**
- 🎚️ Turn up just the kick, mute just the hats or swap out the snare. Play all 7 together and you get your original song back
- 🎸 The Splitter catches bass lines it used to miss, so less bass is left when you turn the bass down
- ⏳ 7 parts starts on **Best**, because that gives the cleanest bass. It takes longer than Fast, and downloads 45 MB the first time
- ⚠️ It works best on kick and snare and on drum machine beats. With a real drum kit, some of the toms can end up in the kick, and some cymbals in the snare

<p align="center"><img src="art/seven.png" alt="A song split into 7 tracks" width="80%"></p>

### 0.9.7
🏠 **All your songs in one place. No more digging through folders.**

- 🏠 Wavebooth now opens on a home screen with all your songs in one list. Click **Home** at the top left to get back to it
- 🔎 Click **Find songs on this PC** and it looks through your drives and adds every Wavebooth song it finds. You can search the list too
- 🎧 Click a song to get its own page. Play it, see its waveform, read its lyrics or export it, then click **Studio** to work on it
- 📁 Pick a folder the first time you save, and every new song goes there without asking again. Change it any time in **Settings**
- ✌️ Two songs with the same name? The new one gets a number, so nothing is saved over
- 💾 Opening another song now offers to save the one you were working on
- ➕ Every way to start a song is under **New song** at the top right of the home screen

<p align="center"><img src="art/home.png" alt="The home screen with a list of songs" width="80%"></p>

<p align="center"><img src="art/song.png" alt="The page of one song, with its waveform and the Studio button" width="80%"></p>

### 0.9.6
🎭 **New Voice Changer. Make your vocals deeper, higher, giant or demon.**

- 🎭 8 voices: Deep, Deeper, Natural Deep, Giant, Demon, Dark, High and Natural High. Click your vocal track, then **Tune**, then **Voice Changer**
- 🎤 Your recording stays safe. Turn the voice off any time and your own voice is back
- ⏳ The first time you pick a voice it takes a moment to get ready, and a bar shows how far it is. While you record you hear your normal voice, and the new one comes on afterwards
- 💾 Your old songs sound the same. A song with a changed voice needs this version to play it

<p align="center"><img src="art/voice.png" alt="The Voice Changer with its 8 voices" width="80%"></p>

### 0.9.5
🎯 **Fix one line without redoing the whole take, 506 instruments, 24 Pitch Tune styles and a lot more.**

**Punch in**
- 🎯 Messed up one line? Click where it begins, press **Punch in** and hit Record. Only that part is recorded again
- ↔️ Slide the ends of the red part to make it as short or long as you want
- ⏪ Your song starts two bars early so you can get ready, and it stops by itself. Ctrl+Z brings the old line back
- 🥁 It works for drums and instruments too. You can also right-click a recording and pick **Record this part again**
- 🎓 The tutorial shows you how

**Sounds**
- 🎹 506 instruments, up from 29: pianos, guitars, strings, brass, choirs, 808s, synths and more. Search for one or pick a group, and click a sound to hear it
- 🎤 24 Pitch Tune styles, up from 6, with natural, robot, duet and harmony ones
- 🎼 Make your own scale: pick **Custom** in the scale list and click the notes your voice may land on

**Mixing**
- 🎛️ AutoMix now places your tracks left and right too, not just their volume. Pick a style like Hip hop, Pop or Rock
- 🎚️ 8 new one-knob effects: Air, Weight, Steady, Grit, Punch, Wide, Space and Echo. They're in a track's Effects, under **One knob**
- 🧼 Noise removal is now called Voice Cleaner, and it can take out room echo too. A normal room gets clearly better, a tiled bathroom only a bit

**Good to know**
- 💾 Your old songs open and sound the same. A song that uses the new sounds needs this version to open right
- ⚡ Exporting every track of a big song is faster

### 0.9.3
🎯 **The BPM and metronome are right now, and you can hit Record while your song plays.**

- 🥁 Drop a beat into a new song and Wavebooth finds the BPM for you. It used to just stay at 100
- 🎯 The metronome lines up with your beat, even if the file starts with a bit of silence
- 🏷️ If the file name says the BPM, like "dark 147 bpm", it uses that number
- ✋ If you typed in the BPM yourself, it stays the way you set it
- ✌️ Clicking at half or double speed? Press the arrow next to the metronome and pick **Half** or **Double**
- 🎤 Fixing the BPM later no longer moves your vocals off the beat
- 🎶 Already have a song that's off? Right-click the beat, then Analyze region > **Detect tempo**. The metronome lines up and your vocals stay put
- ⏱️ The metronome no longer clicks late when your PC is busy
- 🎚️ Songs you bring in track by track line up with the metronome too
- 🔴 Press Record while your song is playing and it records right there, with no count-in. You only get the count-in when the song is stopped
- ⏪ When you stop recording, the white line goes back to where that take started, so you can listen or go again
- 🗑️ Delete a take and the line goes back to where it started too
- 🔁 Record in a loop from anywhere, and every round is kept as a take
- 📦 The update file is smaller and simpler

### 0.9.0
🎧 **A tutorial, takes that line up with Bluetooth headphones, and a lot of bug fixes.**

- 🎓 New tutorial. Make a small song in 16 short steps while a card points at the right buttons. It pops up on a new install. Already have Wavebooth? It's in the ☰ menu
- 🎧 Bluetooth headphones no longer make your takes late. Go to ☰ menu > Settings > **Measure**, once for each pair. Hearing yourself live through Bluetooth is still late
- 🎤 Takes land in the same spot every time you record
- 🧲 Right-click a clip, a track or an empty spot and pick **Free move** to drag clips anywhere. Snapping is still on when you open the app
- 🥁 Copy or drag a drum clip to another drum track and it brings its beat with it
- 🎩 Closed hats cut off open hats in your exported songs, just like when you play them
- ⏱️ Tracks with a compressor, Pitch Tune or distortion now sit right on the beat. Old songs can sound a tiny bit tighter
- 🔁 Drum takes and held notes recorded in a loop come out at their full length
- 🎹 Quantize no longer makes the last note of a clip disappear
- 📋 Pasted notes always land inside the clip you're in
- 🎵 MIDI files come in with all their notes, and land where you drop them
- ⏪ Restore original brings back the right part of a clip you reversed and cut
- 👂 Hearing yourself while recording no longer stops working until you restart
- ↩️ You can undo drawing a loop or turning it on and off
- 📐 In a small window the tabs at the bottom stay on the screen while a panel is open
- 🔒 The privacy text now says the mic is also used to measure your headphone delay
- 🔧 Plus a bunch of smaller fixes

### 0.8.4
🐛 **A big bug fix update, and you can cut clips as thin as you want.**

- ✂️ Cut clips as thin as you want. Right-click and hit **Split here**, and it cuts right where you clicked
- 🎤 Switching your mic while recording no longer ruins the take
- 🔴 Your recording always goes on the track you picked
- 🚪 Closing the app while recording no longer loses your take
- 🛟 If the app crashes while you record, closing the message about it no longer deletes your recording
- ↩️ Ctrl+Z works on the first press. Sometimes it looked like it did nothing
- ⌨️ Space plays your song right after you change the tempo or key
- 🧼 Noise removal no longer makes your vocals quieter
- 🔇 Bouncing or splitting a track that's on solo no longer mutes your whole song
- 🎼 Notes you cut off stay gone when you use Humanize, Quantize or Split
- 🎹 The sustain pedal no longer cuts off a note you play again
- 🎵 MIDI files with lots of instruments come in as separate tracks
- 🥁 Your drum swing is kept when you export MIDI
- 🔧 Plus a bunch of smaller fixes

### 0.8.3
↩️ **Undo no longer loses your recording.**

- ↩️ Deleted something by accident while recording? Ctrl+Z brings it back and keeps your recording. It used to throw the recording away
- ⏺️ Undo and redo work while you record

### 0.8.2
🔊 **The opening animation always has sound now.**

- 🔊 In 0.8.1 it was silent on some computers
- 🎯 The sound stays in time with the picture

### 0.8.1
🎬 **Wavebooth has an opening animation.** The pieces click together and turn into the logo, with sound.

- 🎬 It takes about 3 seconds, and your song loads behind it
- ⏭️ Click or press any key to skip it
- ♿ It stays off if you turned animation effects off in Windows

### 0.8.0
📥 **Bring your songs over from BandLab and other apps.** Drop all the files of a song at once and keep working on it here.

**Bring in a song**
- 📥 Drop every track of a song at once, as files, a folder or a .zip. Each one gets its own track, and they all line up
- 🧭 New **Bring in a song** button on the start screen and in the menu, with the steps for BandLab
- 🏷️ Tracks get clean names and come in the right order
- 🎼 It finds the tempo and key for you, and you can fix them if they're off
- 🙋 It tells you if a file was left out, and why
- 🔇 If the finished song is in there too, it comes in muted, so you don't hear everything twice
- ↩️ One undo takes it all back

**Also new**
- 🥁 Detect tempo gets it right a lot more often. If it's off, it's usually half or double the real tempo
- 🎹 Detect key gets it right more often too
- 💾 Saving a long song no longer freezes the app
- 🛟 Your song is autosaved while it plays too
- 📦 Song files with a lot of silence take up less space
- 🌗 The silent parts of a clip are dimmed, so you can see where each track plays
- 🔎 You can zoom out further

### 0.7.0
🌊 **The app is now called Wavebooth.** New look, a much faster Splitter and a mic level bar.

**New name and look**
- 🌊 New name, new logo and blue colors in the whole app
- 🖼️ Your desktop, Start Menu and taskbar icons switch to the new logo when you update
- 💾 New songs are saved as `.wavebooth` files. Your old songs, settings and recordings keep working

**Recording**
- 📶 New mic level bar in the voice panel. Click it to see if your mic is too quiet, good or too loud before you record

**Faster Splitter**
- ⚡ Splitting is much faster. A whole song on Best went from about 9 minutes to a minute and a half on our test PC
- 🎮 It uses your graphics card now. If yours can't do it, your processor does the job, and that is faster than before too
- 📦 The first split takes a little longer, because it downloads the new Splitter once (21 MB)
- 🔒 Your song never leaves your computer
- 🎚️ If you drew volume changes on the original, the split tracks keep them

**Clearer names** (the sound is the same, and your old songs still open)
- 🏷️ Effects: 7-Band EQ, 3-Band Compressor, Plain Compressor, Studio Reverb, Filtered Delay, Soft Clipper, One-Knob Enhancer, Threshold Distortion, Far & Room and Vocal Polish
- 💿 Mastering presets: Balanced, Loud, Bright, Warm, Gentle, Wide, Open and Bassy
- 🎯 The key button in the voice panel is called **Pitch Tune to key**

**Fine print**
- 📜 Terms, privacy and credits are in the app now. Open the menu and click **About**

### 0.6.2
🐛 **A bug fix update.** We checked the whole app and fixed what we found.

**Recording**
- ⏺️ You no longer lose your take if you delete the track or open another song while recording
- 🥁 Recording drums on top of a drum clip no longer plays every hit twice
- 🎙️ Your mic turns off when you turn monitoring off
- ⏱️ The metronome and count-in are right in 6/8 and 7/8

**Sound**
- 🎚️ Distortion, Compressor, and the Warm, Loud and Bassy masters no longer make your sound thin
- 👂 Songs that use them can sound a bit fuller after this update
- 🔊 Bouncing a track no longer adds your master effects twice
- 🔉 Turning down Body or Brightness in Vocal Polish no longer adds a big boom
- 📥 Some AIFF files used to come in as loud noise. They sound right now

**Saving**
- 💾 The app asks you to save when you only moved a volume or pan
- 🗑️ A song you chose not to save no longer comes back as "Recover your work?"
- 📁 Opening a backup no longer saves over it
- ⚠️ You get a message when your disk is full or an export fails

**Everything else**
- 🎹 Notes no longer get stuck when you click another track
- 🎼 The piano roll works in very long songs and when you zoom in a lot
- ⌨️ You can change your keyboard shortcuts
- 👆 Tap tempo has its own window with a Tap button
- ✂️ Restore original works on clips you split or trimmed
- 🎛️ Your saved effect presets remember which effects are off

### 0.6.1
- 🎛️ **Your FL Studio presets load more plugins:** Panagement 2, Fruity Fast Dist and Finisher NEO
- 🌌 **New effect: Far & Room.** Move a sound close or far away, pan it, and pick from five rooms: Dark, Concrete, Wood, Heaven and Cave
- 🔥 **New effect: Threshold Distortion.** Distortion with two types, A and B
- 🎸 **New effect: Dual Amp Finisher.** Two guitar amps with drive and room sound
- 🔄 If your preset uses Finisher NEO, you get our Dual Amp Finisher instead. It does not sound the same as NEO
- 💬 When you import a preset, the app tells you what was swapped and what it could not copy
- ✨ **One-Knob Enhancer modes A, B and C now each have their own sound.** They all used to sound like mode D
- 🔁 Import your presets again to get the new effects
- 👂 Songs that already use One-Knob Enhancer A, B or C will sound different after this update
- ⚠️ Known issue: One-Knob Enhancer mode D can be a little too loud when the knob is around halfway

### 0.6.0
- ✂️ **New: Splitter.** Pull a song apart into **vocals + beat**, or **vocals, drums, bass and everything else**
- 🖱️ Right-click a song to open it, or use the new Splitter button in the Editor
- 🐇 Two choices: **Fast**, and **Best**, which is cleaner but slower
- 🤖 Runs with real AI on your own computer. Your song is never uploaded
- 📥 The first time you use it, it downloads what it needs (13 MB for Fast, 45 MB for Best). After that it works offline
- 🎚️ Every part gets its own track. Your original stays in the project, muted
- ⏳ It shows about how long is left, and you can cancel any time. One undo puts everything back
- 📏 Works on clips up to 15 minutes long
- 🎯 **FL Studio presets with Auto-Tune work now.** Your Auto-Tune settings load into Pitch Tune

### 0.5.1
- 📋 Copied clips paste onto the track you clicked

### 0.5.0
- ➕ New **Add Track** menu with Voice, Instruments, Drum Machine, Sampler, Guitar and Bass
- 🎙️ Click a voice clip to open the new voice panel: mic, Pitch Tune, volume, pan and reverb
- 🖱️ Cleaner right-click menu for clips
- 🎯 AutoPitch is now called Pitch Tune

### 0.4.1
- ⚡ The app no longer asks you to save an empty project when you update

### 0.4.0
- 🎤 FL Studio presets that use Vocal Finalizer sound closer to the real thing
- ↔️ The Width knob no longer adds an echo to your vocals
- 🔁 Import your presets again to get the new sound

### 0.3.0
- 🎛️ FL Studio presets sound much closer to the real thing
- 🐛 The start of an exported song no longer plays without its effects

### 0.2.2
- 🧲 New **Free move** button to drag clips anywhere. When it is off, clips snap into place

### 0.2.1
- 🌐 The app finds new updates by itself

### 0.2.0
- 🔄 You can update from inside the app
- 🎛️ Importing an FL Studio preset copies your real knob settings
- 🔊 Voice recordings are no longer too quiet

</details>

<p align="center"><img src="art/wave.svg" alt="" width="100%"></p>

## 👋 Welcome in

Wavebooth is a free music studio for Windows and Linux. Drag in a beat, record your voice, make your own drums and finish the whole song in one app. Never made a song before? A built-in tutorial walks you through your first one.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="art/app.png"><img src="art/app.webp" alt="Wavebooth playing a song, with Vocal Tune, the drum machine, the piano roll and the effects opening one by one" width="100%"></picture></p>

<p align="center"><sub>☝️ This is the real app playing a song.</sub></p>

<p align="center"><img src="art/wave.svg" alt="" width="100%"></p>

## 🎶 What you can do

<table>
<tr>
<td width="50%" align="center"><img src="art/tune.png" alt="The Vocal Tune panel" width="100%"><br><b>🎤 Tune your voice</b><br>24 styles, from a light touch to full robot</td>
<td width="50%" align="center"><img src="art/drums.png" alt="The drum machine" width="100%"><br><b>🥁 Make beats</b><br>Drum machine with 14 kits</td>
</tr>
<tr>
<td width="50%" align="center"><img src="art/roll.png" alt="The piano roll" width="100%"><br><b>🎹 Write melodies</b><br>506 instruments and a piano roll</td>
<td width="50%" align="center"><img src="art/fx.png" alt="The effects panel" width="100%"><br><b>🎛️ Add effects</b><br>Reverb, delay, EQ and lots more</td>
</tr>
<tr>
<td width="50%" align="center"><img src="art/split.png" alt="The Splitter window" width="100%"><br><b>✂️ Split songs</b><br>Pull out the vocals, kick, snare, bass and more</td>
<td width="50%" align="center"><img src="art/mix.png" alt="The mixer" width="100%"><br><b>🎚️ Mix it</b><br>A fader and a meter for every track</td>
</tr>
</table>

**And there's more:**

- 🎵 **Start from 29 free beats**, with loops and sounds to add
- 🕘 **Go back** to how your song was earlier
- 🏠 **Find every song** on one home screen, with a page for each one
- 🎭 **Change your voice** with 8 voices, from deep to demon to high
- 📥 **Bring in a song** with every track lined up, from BandLab or another app
- 📂 **Open FL Studio projects** and presets, and get close to the sound you love
- 🤝 **Make songs with friends**: send a link and get their part back
- 🔌 **Use your own plugins** and hear them in your song (Windows)
- 🎸 **Plug in** a guitar or bass and play through an amp
- 💿 **Master and export** as WAV, FLAC, MP3, M4A, stems or MIDI

---
📦 The update files, `update.json`, `latest.json` and the `models` folder are for the app itself. You do not need to download them. One update file keeps an old name, because older copies of the app only look for that one. Earlier updates are in [old-versions](old-versions).

---
<sub>**Wavebooth terms and privacy** · Last updated January 2, 2027</sub>

<sub>Wavebooth is a free music studio app for Windows and Linux. By installing or using it, you agree to these terms. If you don’t agree, please don’t use the app.</sub>

<sub>**Using the app.** Wavebooth is free for personal and commercial music. You own the music you make with it. We claim no rights to your songs, recordings or projects. You may share the official download link. Please don’t sell the app, or share a changed copy under the Wavebooth name. Parts of the app made by others have their own licenses. Those licenses come first for those parts, including any right to change or study them.</sub>

<sub>**Your songs and other people’s songs.** Only import, split, sample or share music that you own or have permission to use. That goes for songs you send to a friend too. Splitting a song does not give you rights to its vocals, beat or any other part. You are responsible for what you make and release with Wavebooth. Only import presets that you are allowed to use. Plugins you open in Wavebooth are made by others. Their own terms and privacy rules apply, and we can’t help with problems in them. The beats, loops, sounds and instruments that come with Wavebooth are free to use in your own songs, including songs you sell, with no credit needed. Please don’t sell or give them away on their own, like in a sound pack. Everyone with Wavebooth has the same ones, so don’t claim a beat or loop itself as only yours, for example in a system that flags other people’s songs.</sub>

<sub>**No guarantee.** Wavebooth is provided as it is, without any warranty. It may have bugs, and it may not suit every use. Save often and keep backups of anything important. As far as the law allows, the makers of Wavebooth are not responsible for lost work, lost money or other damage that comes from using the app or not being able to use it. Some places don’t allow these limits, so parts of this section may not apply to you.</sub>

<sub>**Privacy.** There is no account, and Wavebooth does not collect your name, email, songs or usage. Your songs, recordings and projects stay on your computer, unless you send a song to a friend yourself. The Splitter also runs on your computer. On a graphics card it uses Microsoft’s DirectML, which may send diagnostic data to Microsoft depending on your Windows settings. The microphone is used when you record, monitor your voice, test your input level, measure your headphone delay or use the tuner, and for a moment when Settings lists your devices. The app goes online for five things: checking for updates each time it starts and installing them if you say yes, downloading the Splitter the first time you use it, downloading a spelling dictionary, sending a problem report when you press Send, and working on a song with a friend when you turn a link on or join one. Updates and the Splitter come from GitHub. Like any website, GitHub can see your internet address. [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) covers that. A picture of a BandLab preset that you paste is read on your own computer and not sent or kept. The dictionary comes from Google, which can see your internet address too. What you type is not sent for spell checking. If you report a problem, you see everything before it goes out and can change it: what you typed, the version of Wavebooth and your system, and recent error messages. Your songs and recordings are never part of it. Please leave out private details, like passwords, addresses or full names. Send goes to the maker of Wavebooth through Google Forms, and [Google’s privacy policy](https://policies.google.com/privacy) covers that. We keep those reports only as long as we need them to fix problems, then delete them. They don’t have your name on them, so to have one deleted sooner, send another report that says roughly when you sent it and what it was about. Post on GitHub opens your browser instead, and what you post there is public. When you work on a song with a friend, the song goes straight from one computer to the other, encrypted. It is not stored anywhere in between, and nobody gets it before you say yes. You and your friend can see each other’s internet address, and your friend sees the name you type. To find each other, both computers leave short locked notes on free public servers run by others (nos.lol, relay.primal.net, relay.snort.social, nostr.bitcoiner.social, nostr.azzamo.net and yabu.me), and ask Google and Cloudflare what their own internet address is. Those servers can see your internet address, when you use them, and that two computers use the same meeting place. They can’t read the notes, and they never get your name, the song, its title or the link. Anyone who has the link can ask to join, so only send it to people you trust. Once a friend has a copy of your song, we can’t take it back. If you uninstall Wavebooth, your songs, settings and unsaved recordings stay on your computer until you delete them.</sub>

<sub>**Other companies’ names.** FL Studio is a trademark of Image-Line, Auto-Tune is a trademark of Antares, BandLab is a trademark of BandLab Technologies, and TR-808 is a trademark of Roland. Our 808 sounds are made by our own code. Panagement is by Auburn Sounds and Finisher NEO is by UJAM. Other product names belong to their owners. Wavebooth is independent and is not made, approved or supported by any of these companies or by NoiseAsh. Effects loaded from FL Studio presets and projects, or copied from BandLab presets, are our own versions and may sound different from the originals.</sub>

<sub>**Credits.** Wavebooth is built on Electron and Chromium. It includes lamejs (LGPL-3.0) for MP3 export, based on [LAME](https://lame.sourceforge.io), with [source code here](https://github.com/shijinyu/lamejs). It includes [libFLAC](https://github.com/xiph/flac) by Xiph.Org (BSD) for FLAC export, with code from Mediabunny (MPL-2.0), with [source code here](https://github.com/Vanilagy/mediabunny). M4A export uses the encoder that is part of Windows. It also includes fflate (MIT), parts of Steinberg’s plugin SDK (MIT) to run your own plugins, and [SCNet](https://github.com/starrytong/SCNet) by starrytong (MIT). The kick, snare, toms and hats part is our own model, which learned from free drum recordings (Versilian Studios, Karoryfer Samples, the Stargate and Meadowlark sample packs, all CC0) and rhythms from the [Groove MIDI Dataset](https://magenta.tensorflow.org/datasets/groove) by Google LLC ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), which we changed for training. The Splitter runs on ONNX Runtime (MIT) and, on graphics cards, Microsoft DirectML. Their licenses come with the app or with the Splitter download. The name in the opening animation is drawn from Open Sans (SIL Open Font License).</sub>

<sub>**Changes.** These terms can change when the app changes. The newest version is always on this page, with its date at the top.</sub>

<sub>**Contact.** Questions, or think something in the app belongs to you? Use Report a problem in the app’s ☰ menu, or [open an issue](https://github.com/Alexrecords/WaveBooth/issues). We’ll look into it and fix or remove it if needed.</sub>
