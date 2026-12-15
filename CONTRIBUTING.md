## Workflow

1. Download the song folder from the repo
2. Make your changes in your preferred charting software (EOF, ChartForge, Moonscraper, Reaper, etc.)
3. Test in a game of your choice (Clone Hero, YARG, RB3DX, GHWTDE, etc.)
4. Submit a Pull Request with a description of your changes

---

## Picking Something to Work On

- Check the GitHub Issues for open tasks
- Refer to the progress report in the README for current status
- If you're unsure, feel free to pick any incomplete track and contribute what you can

Even if a track looks finished or you only want to work on one part, please open a discussion if you see something that could be better.  We're building a definitive collection together, and every helpful improvement matters.

---

## Ways to Contribute

### 🟢 Lyrics (Easy)
- Add or correct lyrics and timing
- Add phrase start/end markers
- No musical knowledge required
- Great starting point

---

### 🟡 Plastic Instruments (Intermediate)
- Drums (and sometimes Bass) charting
- Requires understanding of charting standards
- Includes creating all difficulties (lower difficulties are derived from Expert)

---

### 🔴 Vocals Pitch (Advanced)
- Add pitch data to existing lyrics
- Requires a trained ear or a reliable transcription source

---

### 🟣 Bonus: Harmonies, Rhythm, Keys, Pro Instruments
- Optional, not required for completion
- Not every song needs every feature
- Some songs do not have harmonies, rhythm guitar, or keys

**Requirements:**
- Rhythm / Keys: same requirements as 🟡 Intermediate
- Harmonies / Pro Instruments: same requirements as 🔴 Advanced

---

## Checklist

Use the sections that apply to your contribution. Not every song or change will require every item.

### Preserve the Original Work

- [ ] Keep the original Guitar and Bass *(or Rhythm)* charts
- [ ] Keep the original tempo map
- [ ] Keep the original audio *(except for songs from the **On Tour** games)*

### Charts and Gameplay

- [ ] Add charts for any new instruments, including lower difficulties where applicable
- [ ] Add Star Power phrases for new instruments
- [ ] Add unison phrases wherever the original Guitar and Bass charts have simultaneous Star Power
- [ ] Add vocal phrases and vocal Star Power phrases

### Events

- [ ] Add solo markers for Guitar *(and Bass or Drums where applicable)*
- [ ] For **Guitar Hero** (2005) songs, add practice sections

### Audio Quality

- [ ] Isolate stems with Demucs or BS-Roformer
- [ ] For **Guitar Hero II** songs, reduce Guitar by 5.0 dB and Bass by 6.0 dB
- [ ] For **On Tour** songs, source higher-quality audio

### Metadata

- [ ] Move the song to the appropriate progress section in `README.md` if its status changes, and update its credits as needed
- [ ] Add credits to the `charter`, `frets`, and `loading_phrase` fields in `song.ini`
- [ ] Add intensity values for new instruments
- [ ] Recalculate Band intensity using `trunc(avg(other intensities))`
- [ ] Add the intensity values to `INTENSITY.md`