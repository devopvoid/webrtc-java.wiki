### Capture audio frames with AudioRecorder

```Java
AudioDevice device = getAudioDevice("...");

AudioSink sink = new AudioSink() {

	@Override
	public void onRecordedData(byte[] audioSamples, int nSamples,
			int nBytesPerSample, int nChannels, int samplesPerSec,
			int totalDelayMS, int clockDrift) {
		System.out.printf("%d - %d, %d, %d, %d, %d, %d %n",
			audioSamples.length, nSamples, nBytesPerSample,
			nChannels, samplesPerSec, totalDelayMS, clockDrift);

		// write(audioSamples, 0, nSamples * nBytesPerSample);
	}
};

AudioRecorder recorder = new AudioRecorder();
recorder.setAudioDevice(device);
recorder.setAudioSink(sink);
recorder.start();

// wait..

recorder.stop();
```

### Convert audio sampling rate with AudioResampler

Let's assume we want to convert recorded audio which comes from a microphone to a different sampling rate. For the sake of simplicity we extend the `AudioSink` from the previous example.

```Java
// Convert from the WebRTC native rate 48 kHz to 32 kHz.
AudioResampler resampler = new AudioResampler(48000, 32000);

AudioSink sink = new AudioSink() {

	@Override
	public void onRecordedData(byte[] audioSamples, int nSamples,
			int nBytesPerSample, int nChannels, int samplesPerSec,
			int totalDelayMS, int clockDrift) {
		byte[] dst = new byte[nSamples * nBytesPerSample];

		int nResampled = resampler.resample(audioSamples, nSamples, dst);

		// write(dst, 0, nResampled * nBytesPerSample);
	}
};

```