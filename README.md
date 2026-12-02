Building an RF Signal Processing Pipeline in the Browser

I recently built a complete five-stage RF signal processing pipeline that runs entirely client-side, using nothing but JavaScript and HTML5 Canvas. It's a single HTML file with zero dependencies. It simulates complex IQ (in-phase and quadrature) radio samples and pushes them through a full DSP chain, with a live spectrum, a scrolling waterfall spectrogram, automatic peak detection and CSV export.

The pipeline starts by simulating acquisition at 2.4 MS/s, producing 32,768 samples. It then offers optional mean DC removal and 4× decimation, using a 63-tap windowed-sinc filter with a Hamming window and a cutoff of 0.45 divided by the decimation factor. Next comes Welch power spectral density estimation with a 1024-point FFT, a Hann window and 50% overlap. The final stages extract a median noise floor, measure the SNR of each local peak, and report the detections as a table and as CSV.

Everything is adjustable while it runs. You can change the noise level from 0.02 to 0.30 and set the detection threshold anywhere from 3 to 20 dB above the floor. Carrier 1 can be tuned from 20 to 280 kHz and switched between a plain tone, FM (3 kHz rate, 5 rad index) and BPSK (10 kbaud, 240 samples per symbol). You can also toggle DC removal and decimation, switch Carrier 2 (at -200 kHz) on and off in bursts, and inspect the signal after stage 1, 2 or 3. In Live mode, the noise seed steps every second, so you can watch the detector respond to fresh noise.

The output is shown in two views: a high-DPI PSD plot with the threshold line and detected peaks marked, and a spectrogram waterfall that scrolls downward. Below them are a detections table and an editable CSV (freq_khz, level_db, snr_db) that you can copy with one click. The interface follows your light or dark theme automatically.

To try it, open the HTML file in any modern browser. There's no build step and nothing to install. Move the sliders and toggles to see how DC offset, decimation, modulation type and Carrier 2 bursts change the spectrum and waterfall.

Under the hood, it's all one file. CSS custom properties handle theming, and two canvas elements draw the PSD plot and the waterfall. The inline JavaScript includes a seeded Mulberry32 random number generator, a radix-2 Cooley-Tukey FFT, a signal generator, the DC removal and decimation filters, the Welch spectral estimator, a peak detector, and the two canvas renderers.
