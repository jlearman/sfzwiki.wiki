Welcome to the sfzwiki, collecting quality SFZ instruments, tools, and tips.

This is an experiment; let's see how well it works.  If you want to edit this wiki, all you need is a (free) GitHub account.  As the site grows I will reorganize to put topics below on their own pages or sets of pages.

I'd particularly like to see people create their own pages on this wiki, like my example at the bottom, collecting their favorites.  If you create one, just follow my page name convention.  We can also have how-to pages or FAQs.

## What's SFZ?

SFZ is a format for sampled instruments.  This allows a computer program to emulate an instrument or manage a collection of sound effects, that can be played using MIDI input (from a digital audio workstation or MIDI keyboard, for example.)  SFZ sample sets can be played by standalone players, or as players that are plugins in Digital Audio Workstations, or "live host" programs like Cantabile.

## Info about SFZ
* https://sfzformat.com/ - SFZ control file format details, SFZ instruments, players, and tools

## Sites for Free, High Quality SFZ Instruments

These are sites with multiple free, high-quality SFZ instruments.

* https://github.com/sfzinstruments - thanks to [redtide](https://github.com/redtide) for creating this!
  * https://sfzinstruments.github.io/ - human-readable version of the github repos
* https://www.decentsamples.com/
* https://www.pianobook.co.uk/
* https://github.com/IsaakCode/freeaudio/blob/master/best_free_samples.md - a GREAT list of free sample sets
* https://www.hilbricht.net/foss-sampled-instruments.html - curated list of high-quality, free open-source sample sets

## SFZ Players

First, see https://sfzformat.com/software/players/ for the master list.

I'm starting with a list but eventually we may have a page per player with more details, pros & cons, etc.

* [Plogue Sforzando](https://www.plogue.com/products/sforzando.html) VSTi and standalone player, with built-in MDA effects and a nice control panel.  Supports only one SFZ file per instance, but of course you can create an SFZ file that contains multiple instruments on different MIDI programs.  To have different instruments on different MIDI channels I believe you need multiple instances (one per MIDI channel, and you have to filter the MIDI channels in your host, for the VSTi.)  This is a player only.
* [sfizz](https://sfz.tools/sfizz/) is the new kid on the block, an open-source SFZ engine/player in active development, for Linux, Windows, and MacOS.  Find out more about it [on this KVR forum discussion](https://www.kvraudio.com/forum/viewtopic.php?f=42&t=560082&sid=758a2810b0ad7eab6be353cae6f6d697) .  Download it [here](https://github.com/sfztools/sfizz/releases/tag/0.5.1)
* sfz.exe and sfz.dll - These were the original SFZ players from RGCAudio, which was purchased by Cakewalk.  Cakewalk provided these for free, but they're no longer on their website.  Single channel, single SFZ (or SF2) file, limited FX and controls.
* sfz+.exe and sfz+.dll -- These were enhanced versions of sfz.*, supporting multiple SFZ/SF2 files and a number of performance controls.  They were free but are no longer available at Cakewalk site.

## Commercial Sample Players that support SFZ format

First, see https://sfzformat.com/software/players/ for the master list.

Kontakt is missing from that list, though it allegedly does support SFZ import.  The free version from Kontakt Start does not.

## Tools for building and/or editing SFZ sample sets
* [Extreme Sample Converter](extranslator.com) Translates between many formats, supports editing of sample set parameters, and has an excellent looping tool.  (It supports auto-looping, but I don't find that useful due to the cross-fade.  But it has a simple but effective graphical tool that really helps visual prediction of potential loop points.)

## Discussions

For discussions, see http://kvraudio.com forums, especially [Samplers, Sampling & Sample Libraries](https://www.kvraudio.com/forum/viewforum.php?f=42)

If you have any questions about this Wiki or want to comment on info you find here, you can use the **Discussions** link at the top of this page.  But if you want to engage a big audience for a more general question, use the KVR forum.

## Links

* [Best Free VST Instruments](https://docs.google.com/spreadsheets/d/1wr0RjPfQvD_VrIivi4U4tsnqMdL78sWOaDUI2Z95R9U/edit?fbclid=IwAR0kYx1beHyIUXJycSD2HwfJbxBPEKclZvDtJ2srLWEd7NfKngK11kHJISo#gid=0) - Lists of free VSTi instruments, including sample sets in various formats
* [Piano.VI.Software.draft3.xlsx](https://drive.google.com/file/d/12GpACPVwgdyjVUGc47-dQxRNfDcFK4HL/view?ths=true) - Comprehensive list of piano VSTs, including sample sets in various formats.  However, I didn't find any useful SFZ/SF2 pianos here.
* [Solenoid Studio Recommended Libraries](https://www.solonoidstudio.com/recommended-libraries.html) - A list of high quality commercial sample sets for Kontakt, from a very good score composer.  Not SFZ, but what the heck.

## Tips & Techniques
* [MDA VST parameters for Sforzando](https://github.com/jlearman/sfzwiki/wiki/Tip:-MDA-VST-parameters-for-Sforzando)

## Individual Favorites
* [jearman's Favorites](https://github.com/jlearman/sfzwiki/wiki/Favorites:-jlearman)
* [IsaakCode's Favorites](https://github.com/IsaakCode/freeaudio/blob/master/best_free_samples.md) -- seriously: check this out