<p align="center"><img src="art/banner.svg" width="100%" alt="Orrery Voice. Type a sentence, pick a voice, hear it speak."></p>

<p align="center">
<a href="https://github.com/r64dl/orrery-voice/releases/latest/download/Orrery-Voice-Mac.zip"><img src="art/mac.svg" width="340" alt="Download for Mac, Apple chips"></a>
<a href="https://github.com/r64dl/orrery-voice/releases/latest/download/Orrery-Voice-Windows.zip"><img src="art/windows.svg" width="340" alt="Download for Windows, 64-bit"></a>
</p>

<p align="center">Orrery Voice turns your words into speech you can save as MP3 or WAV.<br>It runs on your own computer, so there are no credits and no account.</p>

<p align="center"><img src="art/line.svg" width="100%" alt=""></p>

<h2 align="center">Watch the trailer</h2>

<p align="center"><a href="art/Orrery-Voice-trailer.mp4"><img src="art/trailer.webp" width="92%" alt="Play the Orrery Voice trailer, 47 seconds with sound"></a></p>
<p align="center"><sub>47 seconds, with sound. Every voice in it was made with Orrery Voice.</sub></p>

<h2 align="center">Type it. Hear it.</h2>

<p align="center">Pick a voice, write your line and press <b>Speak</b>. Not quite right? Press <b>Another take</b>.</p>

<p align="center"><img src="art/app.webp" width="92%" alt="Orrery Voice speaking a line, with the words lighting up as each voice says them"></p>

<h2 align="center">172 voices, ready to go</h2>

<p align="center">165 fast ones work straight away, without the internet. Seven slower Studio voices are there when a line deserves more.</p>

<p align="center"><img src="art/voices.webp" width="92%" alt="172 coloured dots, one for each voice, in orbit around a black hole"></p>

<h2 align="center">Or describe your own</h2>

<p align="center">Write what it sounds like, such as <i>“an old wizard with a gravelly British voice, slow and amused”</i>, and Orrery Voice makes it.</p>

<p align="center"><img src="art/describe.webp" width="92%" alt="Describe your own, with a written description of an old wizard and the line it is speaking"></p>

<p align="center"><img src="art/price.svg" width="100%" alt="Free for the holidays, then from US$3 a month"></p>

<p align="center">Plans will be <b>US$3</b>, <b>US$9</b> and <b>US$15</b> a month. What each one includes will be listed here before they start.</p>

<p align="center"><img src="art/line.svg" width="100%" alt=""></p>

<p align="center"><a href="#install">Install</a> · <a href="#first-five-minutes">First five minutes</a> · <a href="#studio-voices">Studio voices</a> · <a href="#safety-and-privacy">Safety and privacy</a> · <a href="#what-has-been-tested">What has been tested</a></p>

## Install

**Mac, with an Apple chip (M1 or newer)**
1. Download [Orrery-Voice-Mac.zip](https://github.com/r64dl/orrery-voice/releases/latest/download/Orrery-Voice-Mac.zip), open it, and drag Orrery Voice into Applications.
2. Open it. Your Mac says it can’t check the app, so press **Done**.
3. Open **System Settings**, then **Privacy & Security**, scroll down and press **Open Anyway**.

**Windows, 64-bit**
1. Download [Orrery-Voice-Windows.zip](https://github.com/r64dl/orrery-voice/releases/latest/download/Orrery-Voice-Windows.zip), right-click it and choose **Extract All**.
2. Open **Orrery Voice.exe**. If a blue box appears, press **More info**, then **Run anyway**.

These warnings appear because Orrery Voice isn’t signed with a paid Apple or Microsoft certificate yet.

Each [release](https://github.com/r64dl/orrery-voice/releases) lists a SHA-256 fingerprint for its files. To check yours, run `shasum -a 256 Orrery-Voice-Mac.zip` on a Mac, or `Get-FileHash Orrery-Voice-Windows.zip` in PowerShell on Windows.

## First five minutes

1. **Find a voice.** Search, or press **Women**, **Men**, **American**, **British**, **World**, **Characters** or **Studio**. The small arrow beside each name plays a sample.
2. **Write your line** and press **Speak**. The words light up as they’re spoken.
3. **Change the pace** with **Fast**, **Normal** or **Slow**.
4. **Try another take** if a word lands wrong. Each take comes out a little different.
5. **Save it** with **MP3** or **WAV**.

Orrery Voice speaks English.

## Studio voices

These take longer and sound richer. Press **Get voices** once, and the app downloads what that voice needs.

| Voices | Download | Made with |
| --- | --- | --- |
| Emma, James, Charlotte, George | 1.7 GB | Ming |
| Warm friend, Deep narrator, Describe your own | 2.8 GB | Qwen3-TTS |
| Chatterbox | 0.7 GB | Chatterbox Turbo |

- They need about 8 GB of memory, and macOS 13.3 or newer on a Mac.
- On our 4-core test machine they took 3 to 5 times as long as the finished speech lasts. Your computer may be faster or slower.
- Emma, James, Charlotte and George sometimes skip a word in long text, so listen through before you use it.
- **Free up** deletes a download when you want the space back.

## Safety and privacy

- **Your words stay with you.** The text you type and the speech you make never leave your computer.
- **When it uses the internet.** Studio downloads come from huggingface.co, and only start when you ask. When you pick a Studio voice, the app also asks orreryapp.pages.dev whether those voices need a key. If you’ve entered a key, it sends that key and a random number for your computer. Nothing else goes online.
- **Use the voices honestly.** They’re made by a computer. Don’t use them to pretend to be a real person or to mislead anyone, and say the speech is computer-made where that matters.

## What has been tested

This is an early version, so here is where it stands.

| | |
| --- | --- |
| **Tested on Linux** | The fast voices, Studio voices, downloads and saving |
| **Not tested yet** | Real Macs and Windows PCs |
| **Not in this version** | Languages other than English, copying a voice, and Macs with Intel chips |

If something breaks, tell us in [Issues](https://github.com/r64dl/orrery-voice/issues). Say which computer you have and what you pressed, and leave out anything private.

<p align="center"><img src="art/line.svg" width="100%" alt=""></p>

<p align="center">From the maker of <a href="https://github.com/r64dl/orrery">Orrery</a>, your notes as a night sky.</p>

<p align="center"><sub>Made by 64. The source code isn’t public. The terms are in <a href="LICENSE.txt">LICENSE.txt</a> and <a href="TERMS.txt">TERMS.txt</a>, and the open parts it’s built on are listed in the NOTICE file of each download.</sub></p>
