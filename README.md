# Deepfake-Audio-Video-Detection1
This project is a deep learning-based pipeline designed to verify the authenticity of digital media. It uses a combination of spatial feature extraction and LSTM (Long Short-Term Memory) networks to analyze temporal patterns, making it effective at catching subtle inconsistencies that occur over time in synthetic "deepfake" content.

🚀 The Concept
Most deepfakes look or sound "okay" in a single frame or a split second, but they often fail to maintain consistency across a sequence. By using LSTMs, this system doesn't just look at one image or one sound bite; it looks at the sequence of frames and audio frequencies to detect unnatural transitions or artifacts.

🛠️ Tech Stack
Language: Python

Deep Learning: PyTorch 

Audio Processing: Librosa (for MFCC extraction)

Computer Vision: OpenCV 

Backend/API: Flask


📂 Project Architecture
1. Video Analysis
Preprocessing: Video is broken down into sequences of frames. We use OpenCV to detect faces and crop them to a standard size.

Feature Extraction: A pre-trained CNN (like ResNet or Inception) acts as the "encoder," turning images into numerical vectors.

Temporal Classification: The LSTM layer processes these vectors in order to find glitches or "flickers" typical of deepfake generators.

2. Audio Analysis
Preprocessing: Audio is extracted from the video and converted into Mel-Frequency Cepstral Coefficients (MFCCs).

Detection: Similar to the video side, an LSTM analyzes the spectral features over time to identify robotic artifacts or synthetic speech patterns.
