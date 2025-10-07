# Digital Piano Synthesizer

This project was developed for the **Digital Signal Processing (DSP)** course and explores two key aspects of **musical signal processing**:

1. **Feature extraction** — automatic detection of onsets, pitch, and intensity from real instrument recordings.
2. **Sound synthesis** — using the extracted features to recreate the same melodies with a digital piano synthesizer that simulates realistic instrument behavior.

The system analyzes recorded audio of piano performances and synthesizes new versions using techniques such as **short-time Fourier transform (STFT)**, **autocorrelation**, and **ADSR envelopes**, while incorporating elements like **harmonic modeling**, **string detuning**, and **reverberation**.

### Authors:
- Eduardo Montes  
- Rita Pereira


## Technical Highlights
### 🎼 Feature Extraction
- **Onset detection**: spectral flux, RMS-based detection, and backtracking refinement.
- **Pitch detection**: autocorrelation with peak picking in stable signal regions.
- **Intensity estimation**: frame-based RMS computation for dynamic analysis.

### 🎹 Sound Synthesis
- **Waveform generation**: harmonic summation with region-dependent harmonic counts.
- **String simulation**: detuning and parallel string synthesis to emulate piano timbre.
- **ADSR envelope**: realistic amplitude evolution for each note (Attack, Decay, Sustain, Release).
- **Reverb effect**: convolution with a real impulse response recorded in a concert hall.

## 📂 Project Structure
```arduino
├── File.wav                    # Example audio recording for testing
├── File.mid                    # Example MIDI files for reference
├── hammer_noise.npy            # Simulated hammer strike sound
├── requirements.txt            # Python dependencies
├── piano_synthesizer.ipynb     # Final Jupyter Notebook implementation
└── README.md                   # Project documentation
```

## 🚀 Usage
1. **Clone this repository**  
```bash
git clone https://github.com/<your-username>/piano-synthesizer.git
```

2. **Run the notebook**
```bash
pip install -r requirements.txt
```

3. **Run the solver**  

Open `piano_synthesizer.ipynb` in **Jupyter** or **Google Colab** and execute all cells in order. 

**Note:** Some sample recordings are provided, but feel free to use your own recordings.

## 📹 Demonstration Video
A 5-minute video showcasing the code and synthesis results is available here:  
[YouTube Demo – Digital Piano Synthesizer](https://www.youtube.com/watch?v=kdGRcO_2nXM$0)