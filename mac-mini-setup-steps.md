# Make the leg day reel on the Mac Mini: step-by-step

Goal: run Claude Code on the Mac Mini itself. Only a session running on the Mac can read the memory card in /Volumes and save to the Desktop. Cloud sessions can't reach this Mac.

## Before you start (about 1 minute)
1. Make sure the memory card is plugged into the Mac Mini and shows up in Finder (left sidebar, under Locations).
2. Optional music: if you own "Why Not" by Lucky as a bought file (.mp3 or .m4a from iTunes, Bandcamp or similar), put it on the Desktop. Songs downloaded inside Apple Music or Spotify can't be used, so skip those. If you don't have a usable file, skip this; the song gets added in Instagram instead.

## Option A: Claude desktop app (easiest)
1. On the Mac Mini, open the **Claude** app (Applications folder or Spotlight: Cmd+Space, type "Claude").
2. Sign in if asked.
3. Switch to **Claude Code**. It's in the left sidebar or the mode switcher at the top, labelled "Code".
4. Start a **new session**. When it asks for a folder, choose your **Desktop** folder, or any local folder that isn't your whole home folder.
5. Make sure it's a **local** session on this Mac, not a cloud or remote one.
6. Paste in the prompt from the "Prompt to paste" section below and press Enter.
7. When Claude asks for permission to read the memory card, run ffmpeg, install tools or save to the Desktop, click **Allow**.

## Option B: Terminal (if the app gives you trouble)
1. Open **Terminal** (Cmd+Space, type "Terminal", Enter).
2. Type `cd ~/Desktop` and press Enter.
3. Type `claude` and press Enter.
   - If you see "command not found", install Claude Code first:
     `curl -fsSL https://claude.ai/install.sh | bash`
     Then close Terminal, reopen it, and repeat steps 2–3.
   - If it asks you to log in, follow the browser prompt.
4. Paste in the prompt from the "Prompt to paste" section below and press Enter.
5. Approve the permission prompts as they come up (reading /Volumes, running ffmpeg, Homebrew installs, writing to the Desktop).

## Prompt to paste

```
Make me a quick vertical (9:16, 1080x1920, 30fps) Instagram reel, about 20–25 seconds, from this morning's leg workout with my boy Spencer. The footage is on the memory card plugged into this Mac Mini (check /Volumes). Prioritize speed: I want to post in the next 10 minutes.

Lifts in order:
1. Barbell back squats
2. Deadlifts for reps
3. Dumbbell sumo squats
4. Lunges
5. Leg press

End on me hyped, shirt off, flexing to the camera (about 4–5 sec).

Edit rules:
- Fast cuts, high energy, about 2–3 sec per lift.
- Only full reps: start each clip at the bottom or setup and cut only after the rep locks out. Never cut mid-rep. A slot can run a bit long to fit a full rep.
- Use the best, cleanest reps from each clip.
- Show the 4-plate sets more than the 3-plate sets. Use 4-plate footage wherever it exists.
- Don't change how I look. Only fix color and exposure (brightness, contrast, white balance).

Music: "Why Not" by Lucky. Look for it on this Mac (Desktop, Downloads, Music). If it isn't here, or it's a locked Apple Music or Spotify download, export without music and time the cuts to a fast beat (about 128 BPM). I'll add the song in Instagram.

Transitions: first export a hard-cut version so I can post right away. Save it to my Desktop as leg-day-reel.mp4.
Then, if there's time, make a second version with Higgsfield transitions between each lift (last frame of one clip to first frame of the next). Save that as leg-day-reel-transitions.mp4. AI-generated transition frames must not change my face or body.

Use ffmpeg (install with Homebrew if it's missing). When you're done, tell me the file path(s) and the final length.
```

## After it's done
1. Open `leg-day-reel.mp4` on the Desktop and watch it once.
2. AirDrop it to your phone: right-click the file → Share → AirDrop → your iPhone.
3. In Instagram: + → Reel → pick the video → add "Why Not" by Lucky from Instagram's music library (if no music was added) → post.

## If something goes wrong
- **"Can't find /Volumes card":** unplug and replug the card, check it shows in Finder, then tell Claude the card's name.
- **macOS asks to allow access to removable volumes or Desktop:** click **Allow**. If you missed it, go to System Settings → Privacy & Security → Files and Folders, and turn on access for Claude or Terminal.
- **ffmpeg or Homebrew install is slow:** let it finish; it's a one-time install.
