Several MDA VST plugins are built into Sforzando/Aria, and you can control
these in your .sfz file.

    // MDA VST parameters
    // Note: this list was compiled by inspecting currently available
    // DLLs; the Sforzando code may use earlier versions.

    // Don't just #include this whole file.  Chop it into bits and
    // use only the bits you need.  Pulling in FX you don't
    // want will affect the sound in unpredictable ways.

    // Unfortunately, the SFZ #define mechanism doesn't permit
    // the CC numbers to be parameterized before being included,
    // so, just edit the file to use the CC numbers you want.

    <effect> param_offset=300 type=com.mda.Limiter
    <control>
      label_cc300=mda-limiter-thresh	// -40 to 0 dB
      label_cc301=mda-limiter-output	// -20 to 20 dB
      label_cc302=mda-limiter-release	// 1 to 1571 msec
      label_cc303=mda-limiter-attack	// 0 to 1563 usec
      label_cc304=mda-limiter-knee		// 0-63=HARD 64-28=SOFT

    <effect> param_offset=310 type=com.mda.Overdrive
    <control>
      label_cc310=mda-OD-drive		// %
      label_cc311=mda-OD-muffle		// %
      label_cc312=mda-OD-output		// -inf to 0 dB

    <effect> param_offset=320 type=com.mda.Leslie
    <control>
      label_cc320=mda-leslie-speed		// SLOW/FAST
      label_cc321=mda-leslie-lo-width	// %
      label_cc322=mda-leslie-lo-throb	// %
      label_cc323=mda-leslie-hi-width	// %
      label_cc324=mda-leslie-hi-depth	// %
      label_cc325=mda-leslie-hi-throb	// %

    <effect> param_offset=330 type=com.mda.RingMod
    <control>
      label_cc330=mda-ringmod-freq		// 0 - 16000 Hz by hundreds
      label_cc331=mda-ringmod-fine		// 0 - 100 Hz

    <effect> param_offset=340 type=com.mda.Delay
    <control>
      label_cc340=mda-delay-L
      label_cc341=mda-delay-R		// percentage of delay-L
      label_cc342=mda-delay-feedback
      label_cc343=mda-delay-tone
      label_cc344=mda-delay-mix
      label_cc345=mda-delay-output

    // bandisto: Multi-band distortion
    <effect> param_offset=350 type=com.mda.Bandisto
    <control>
      label_cc350=mda-bandisto-listen	// low / mid / hi / output
      label_cc351=mda-bandisto-L-M		// 87 - 1020 Hz
      label_cc352=mda-bandisto-M-H		// 111 - 19606 Hz
      label_cc353=mda-bandisto-L-dist	// 0 - 60 dB
      label_cc354=mda-bandisto-M-dist	// 0 - 60 dB
      label_cc355=mda-bandisto-H-dist	// 0 - 60 dB

    // <effect> param_offset=360 type=com.mda.Ambience	// what's this?

    <effect> param_offset=370 type=com.mda.DubDelay
    <control>
      label_cc370=mda-dubdly-delay		// 0 - 742 ms
      label_cc370=mda-dubdly-feedback	// -110 - 110 Sat<>Lim
      label_cc370=mda-dubdly-fb-tone	// -100 - 100 Lo<>Hi
      label_cc370=mda-dubdly-lfo-depth	// %
      label_cc370=mda-dubdly-lfo-rate	// 100 - 0.1 sec
      label_cc370=mda-dubdly-mix		// %

    <effect> param_offset=380 type=com.mda.Detune
    <control>
      label_cc380=mda-detune-detune		// 19.2 cents -- ???
      label_cc381=mda-detune-mix		// %
      label_cc382=mda-detune-output		// -20 - 20 dB
      label_cc383=mda-detune-latency	        // 23.2 ms -- ???

    <effect> param_offset=390 type=com.mda.Dither
    <control>
      label_cc390=mda-dither-wordlen	// 8 - 24 bits
      label_cc390=mda-dither-dither		// OFF / TRI / HP-TRI / N.SHAPE 
      label_cc390=mda-dither-amp		// 0 - 4 lsb (continuous)
      label_cc390=mda-dither-dctrim		// -2 - 2 lsb (continuous)
      label_cc390=mda-dither-zoom		// OFF, -1 to -80 dB

    <effect> param_offset=400 type=com.mda.Combo
    <control>
      label_cc400=mda-combo-model		// DI,spkrsim,radio,MB 1", MB 8",4x12^, 4x12>
      label_cc400=mda-combo-drive		// -100 - 100 S<>H
      label_cc400=mda-combo-bias		// -100 - 100
      label_cc400=mda-combo-output		// -20 - 20 dB
      label_cc400=mda-combo-process		// MONO / STEREO

    <effect> param_offset=410 type=com.mda.Degrade
    <control>
      label_cc410=mda-degrade-headroom	// -30 - 0 dB
      label_cc410=mda-degrade-quant		// 4 - 16 bits
      label_cc410=mda-degrade-rate		// 4410 - 44100 - 4410 S<>S&H
      label_cc410=mda-degrade-postfilt	// 200 - 20000 Hz
      label_cc410=mda-degrade-nonlin	// 100 - 0 - 100 Odd<>Even
      label_cc410=mda-degrade-output	// -20 - 20 (dB probably)

    <effect> param_offset=420 type=com.mda.SubSynth
    <control>
      label_cc420=mda-subsynth-type		// distort/divide/invert/key-osc
      label_cc420=mda-subsynth-level	// %
      label_cc420=mda-subsynth-tune		// 10-320 Hz
      label_cc420=mda-subsynth-drymix	// %
      label_cc420=mda-subsynth-thresh	// -60 - 0 dB
      label_cc420=mda-subsynth-release	// 1 - 1569 ms

    <effect> param_offset=430 type=com.mda.RezFilter
    <control>
      label_cc430=mda-resfilt-freq		// %
      label_cc430=mda-resfilt-res		// %
      label_cc430=mda-resfilt-output	// -20 - 20 dB
      label_cc430=mda-resfilt-envvcf	// %
      label_cc430=mda-resfilt-attack	// 0.004155 - 160.8 ms
      label_cc430=mda-resfilt-release	// 1.563 - 15511 ms

    // To set defaults when sample set is loaded, follow this example
    // for mda.delay (param_offset=340):
    <control>
    set_cc340=64            // delay-L
    set_cc341=64            // delay-L
    set_cc342=8             // feedback
    set_cc343=127           // tone
    set_cc344=50            // mix
    set_cc345=127           // output
