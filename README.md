<h1 align="center">BloodAmpSuite</h1>
<p align="center"><strong>A Linux guitar rig with microtonal fret mapping, written in Blood.</strong></p>
<p align="center">
  <a href="https://github.com/ykbytes/BloodAmpSuite/releases/latest/download/BloodAmpSuite-linux-x86_64-VST3.tar.gz"><strong>Download VST3</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/ykbytes/BloodAmpSuite/releases/latest/download/BloodAmpSuite-linux-x86_64-LV2.tar.gz"><strong>Download LV2</strong></a> &nbsp; · &nbsp;
  <a href="#install">Install</a> &nbsp; · &nbsp; <a href="docs/BUILD.md">Build from source</a> &nbsp; · &nbsp; <a href="LICENSE">MIT</a>
</p>

[![BloodAmpSuite amp head with the Mark IIC+ voicing selected in REAPER](docs/amp.png)](docs/amp.png)

Keep your guitar in standard E. Pick a tuning in FretShift and watch the fretboard highlight the notes you play. Switch from a clean combo to a high-gain head, move both microphones across the cone and save the entire rig as a preset.

**14 amp voicings** &nbsp; · &nbsp; **30 pedals** &nbsp; · &nbsp; **115 factory rigs** &nbsp; · &nbsp; **45 song tunings** &nbsp; · &nbsp; **84 fret maps**

<table>
<tr>
<td width="50%"><a href="docs/live.png"><img src="docs/live.png" alt="Five pedals on the Studio board with the tremolo active"></a><br><strong>Pedalboard</strong> · Drag to reorder, click to bypass</td>
<td width="50%"><a href="docs/cab.png"><img src="docs/cab.png" alt="Cabinet with independently positioned dynamic and ribbon microphones"></a><br><strong>Cab &amp; Mic</strong> · Blend two mic positions</td>
</tr>
<tr>
<td><a href="docs/rack.png"><img src="docs/rack.png" alt="Nine-band graphic EQ and the studio effects rack"></a><br><strong>Rack FX</strong> · Shape dynamics, space and EQ</td>
<td><a href="docs/fret.png"><img src="docs/fret.png" alt="FretShift showing cent offsets across six strings in standard E"></a><br><strong>FretShift</strong> · See pitch offsets in cents</td>
</tr>
</table>

*Captured from the running VST3 editor in REAPER. Click any view for full resolution.*

## Install

Choose one format or install both. The prebuilt plugins target **Linux x86-64 with AVX2 and FMA**, an X11 or XWayland display, and system Xlib, Cairo and libatomic. Tested on Linux Mint 22.3 with REAPER 7.86.

From the directory containing your downloads, run the command for each archive you downloaded.

```bash
mkdir -p ~/.vst3 ~/.lv2
tar -xzf BloodAmpSuite-linux-x86_64-VST3.tar.gz -C ~/.vst3
tar -xzf BloodAmpSuite-linux-x86_64-LV2.tar.gz -C ~/.lv2
```

Restart your host or rescan plugins. In REAPER, select your guitar input on a track, enable monitoring and add **BloodAmpSuite** in FX. Start with low output and adjust Input while playing your loudest notes. Keep the whole plugin directory together so the editor can find its artwork.

**Upgrading from Studio?** Keep the old Studio plugin available for saved projects. Suite has different plugin IDs. The earlier BloodAmp Pure LV2 shares Suite’s URI, so keep only one of those two LV2 bundles in your scan path.

## Three things to try

1. **Play a microtonal line.** Go to **Pedalboard → Add pedal → Pitch / MIDI → FretShift**. The fretboard opens automatically. Choose **Songs → Nuclear Fusion · Cover E** and play one note at a time. Click a fret to change the root or select any of the 84 scales. Press Esc to return to the board. Click the pedal’s **Fretboard** display to reopen it.
2. **Compare two tones.** Use A/B to switch settings. Drag knobs vertically, hold Shift for fine adjustments, scroll for individual steps or right-click to reset. Drag mic A or B horizontally for axis and vertically for distance.
3. **Drive a synth.** Add **Audio MIDI** on the pedalboard and route the plugin’s MIDI output to an instrument in your DAW. Try Mono for single lines and Poly for simple chords. Tracking works best with a clean input and clear attacks.

<details>
<summary><strong>Browse the 45 FretShift song tunings</strong></summary>

[![FretShift pedal song browser](docs/browser.png)](docs/browser.png)

Scroll the list, type to search, press Enter to load the first visible match or star a favorite. Song changes affect only Scale, Root, Glide and Correct. Use the arrows or scroll over the song name to audition adjacent tunings. The global factory browser keeps an existing FretShift at the front of the chain. User snapshots recall the entire rig. The two formats share up to 64 user saves in <code>~/.bloodampsuite-v1</code>.

</details>

## Under the hood

The DSP, editor, MIDI tracking, tests and both host interfaces are written in [Blood](https://github.com/anomalyco/blood). PNG files provide the Studio hardware layers. Turtle files describe LV2 ports and presets. Both formats use the same DSP and 250 controls.

The public build uses procedural amp voicings and generated cabinet responses. Model names describe voicing targets. The private neural captures and measured IRs are excluded. This release supports 32-bit floating-point audio at 32–192 kHz. MIDI Learn uses your host’s mapping tools. Custom WAV import and standalone hosting are outside this release.

[Build and test](docs/BUILD.md) · [Credits and notices](CREDITS.md) · [Releases and checksums](https://github.com/ykbytes/BloodAmpSuite/releases) · [Report a problem](https://github.com/ykbytes/BloodAmpSuite/issues)

For a reproducible report, include your host, format, Linux distribution, CPU, sample rate, buffer size, preset and the steps that trigger the issue.
