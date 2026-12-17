<a id="top"></a>
<div align="center">

<h1>🎧 Awesome Continuous Audio VAE</h1>

<p><strong>A curated catalog of continuous audio VAEs and autoencoders for audio, music, singing, and speech.</strong></p>

<p>
<img src="https://img.shields.io/badge/models-87-4c78a8?style=flat-square" alt="87 models">
<img src="https://img.shields.io/badge/with_weights-64-2ca02c?style=flat-square" alt="64 with weights">
<img src="https://img.shields.io/badge/updated-2026--12--18-6f42c1?style=flat-square" alt="Updated 2026-12-18">
</p>

<p><a href="#audio">Audio / Sound</a> · <a href="#music">Music</a> · <a href="#singing">Singing</a> · <a href="#speech">Speech</a></p>

</div>

Papers, official implementations, pretrained weights, latent frame rates, dimensions, encoder/decoder architectures, and model I/O in one place.

<a id="audio"></a>
## 🔊 Audio / Sound

General audio, environmental sound, Foley, and multi-domain reconstruction. **42 models · 29 with weights.**

| Model and resources | Year–Month | Sample rate | Frame rate | Dim | Feature | Architecture |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| **Vidu-S3 Audio VAE**<br>[Paper](https://arxiv.org/abs/2612.05429) · [Code](https://github.com/shengshu-ai/Vidu-S3) · [Weights](https://huggingface.co/GensPI/Vidu-S3/tree/main/audio_vae) | 2026-12 | 48 kHz | 50 Hz | 64 | stereo waveform | CNN (DAC) |
| **NativeFOA-VAE**<br>[Paper](https://arxiv.org/abs/2612.03408) | 2026-12 | 44.1 kHz | 21.53 Hz | 64 | 4-channel FOA waveform | CNN (Oobleck) |
| **SkyAudio-V1 tokenizer**<br>[Paper](https://arxiv.org/abs/2612.11830) | 2026-12 | N/R | 25 Hz | 128 | stereo waveform | Transformer |
| **KVAE-Audio-Stereo**<br>[Paper](https://arxiv.org/abs/2611.36545) · [Code](https://github.com/kandinskylab/kvae) · [Weights](https://huggingface.co/kandinskylab/KVAE-Audio-Stereo) | 2026-11 | 48 kHz | 50 Hz | 128 | stereo waveform | CNN + attention |
| **LiveFoley VAE 16 kHz**<br>[Paper](https://arxiv.org/abs/2611.05988) | 2026-11 | 16 kHz | 25 Hz | 64 | mono waveform | Causal CNN (Oobleck) |
| **LiveFoley VAE 48 kHz**<br>[Paper](https://arxiv.org/abs/2611.05988) · [Code](https://github.com/dalision/livefoley) · [Weights](https://huggingface.co/Dalision/livefoley/blob/main/livefoley.safetensors) (decoder) | 2026-11 | 48 kHz | 50 Hz | 64 | stereo waveform | Causal CNN + Transformer |
| **AudioCodex**<br>[Paper](https://arxiv.org/abs/2611.12375) · [Code](https://github.com/SonyCSLParis/audiocodex) · [Weights](https://huggingface.co/SonyCSLParis/audiocodex) | 2026-11 | 44.1 / 48 kHz | 10.77 / 11.72 Hz | 64 / 128 / 256 / 512 | stereo log-magnitude STFT | CNN + Transformer |
| **SteerSound Audio VAE**<br>[Paper](https://arxiv.org/abs/2611.10630) · [Code](https://github.com/GeWu-Lab/SteerSound) · [Weights](https://huggingface.co/GeWu-Lab/SteerSound/tree/main/vae) | 2026-11 | 16 kHz | 12.5 Hz | 128 | mel spectrogram | CNN + attention |
| **FOA-VAE (Spatial Transfusion)**<br>[Paper](https://arxiv.org/abs/2611.02330) | 2026-11 | 16 kHz | 7.8 Hz | 512 | 4-channel complex STFT | CNN |
| **AMBIT VAE**<br>[Paper](https://arxiv.org/abs/2610.34415) · [Code](https://github.com/WJM-George/AMBIT) · [Weights](https://huggingface.co/WJM-George/AMBIT/blob/main/vae.safetensors) | 2026-10 | 44.1 kHz | 43.07 Hz | 64 | 4-channel FOA waveform | CNN (Oobleck) |
| **UNITE-AUDIO tokenizer**<br>[Paper](https://arxiv.org/abs/2609.28206) · [Code](https://github.com/RunwuShi/Unite-Audio) · [Weights](https://huggingface.co/RunwuShi/UNITE-AUDIO) (decoder) | 2026-09 | 16 kHz | 25 Hz | 64 | waveform | Transformer |
| **AuK-VAE**<br>[Paper](https://arxiv.org/abs/2609.08936) · [Code](https://github.com/Tencent-Hunyuan/AuK) · [Weights](https://huggingface.co/tencent/AuK/blob/main/vae.safetensors) | 2026-09 | 24 kHz | 50 Hz | 64 | waveform | CNN (BigVGAN) + Normalizing Flow |
| **MiniMax H3 AudioVAE**<br>[Code](https://github.com/MiniMax-AI/MiniMax-H3) · [Weights](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/main/audio_vae) | 2026-07 | 32 kHz | 40 Hz | 32 | stereo waveform | CNN + Transformer |
| **OmniVAE audio-only**<br>[Paper](https://arxiv.org/abs/2607.23855) · [Code](https://github.com/OpenMOSS/OmniVAE) · [Weights](https://huggingface.co/OpenMOSS-Team/OmniVAE) | 2026-07 | 48 kHz | 50 Hz | 128 | waveform | CNN |
| **Qwen-Audio-3 Shared VAE**<br>[Paper](https://arxiv.org/abs/2607.27011) | 2026-07 | 48 kHz | 25 Hz | 128 | stereo waveform | CNN |
| **Qwen-Audio-VAE**<br>[Paper](https://arxiv.org/abs/2607.11738) | 2026-07 | 24 kHz | 12.5 Hz | 128 | waveform | CNN + Transformer |
| **STFT-VAE**<br>[Code](https://github.com/fluxions-ai/stftvae) · [Weights](https://huggingface.co/fluxions/stftvae) | 2026-07 | 24 kHz | 3.125 Hz | 128 | complex STFT | Transformer |
| **AudioCALM Audio VAE**<br>[Paper](https://arxiv.org/abs/2606.23080) | 2026-06 | 44.1 kHz | ≈10.75 Hz | 64 | stereo waveform | CNN + Transformer |
| **KVAE-Audio**<br>[Paper](https://arxiv.org/abs/2608.05798) · [Code](https://github.com/kandinskylab/kvae) · [Weights](https://huggingface.co/kandinskylab/KVAE-Audio) | 2026-06 | 48 kHz | 50 Hz | 64 | mono waveform | CNN + attention |
| **STAR-VAE**<br>[Paper](https://arxiv.org/abs/2606.23064) | 2026-06 | 44.1 kHz | 21.5 Hz | N/R | stereo waveform | CNN + Mamba |
| **LoSATok**<br>[Paper](https://arxiv.org/abs/2605.27840) · [Code](https://github.com/wxzyd123/LoSATok) · [Weights](https://huggingface.co/wxzyd123/LoSATok) | 2026-05 | 16 kHz | 25 Hz | 128 | mel spectrogram | Transformer + CNN (Vocos) |
| **UniSonate Mel-VAE**<br>[Paper](https://arxiv.org/abs/2604.22209) | 2026-04 | 44.1 kHz | 43 Hz | 40 | mel spectrogram | CNN |
| **GenAE**<br>[Paper](https://arxiv.org/abs/2602.15749) | 2026-02 | 44.1 kHz | 13.125 Hz | N/R | multichannel waveform | CNN + Transformer |
| **Ming-omni-tts continuous tokenizer**<br>[Code](https://github.com/inclusionAI/Ming-omni-tts) · [Weights](https://huggingface.co/inclusionAI/Ming-omni-tts-tokenizer-12Hz) | 2026-02 | 44.1 kHz | 12.5 Hz | 64 | waveform | Transformer |
| **LTX-2 Audio VAE**<br>[Paper](https://arxiv.org/abs/2601.03233) · [Code](https://github.com/Lightricks/LTX-2) · [Weights](https://huggingface.co/Lightricks/LTX-2) | 2026-01 | 16 → 24 kHz | 25 Hz | 128 | stereo mel spectrogram | CNN |
| **Omni2Sound OOB/Wav VAE**<br>[Paper](https://arxiv.org/abs/2601.02731) · [Code](https://github.com/omni2sound/Omni2Sound) · [Weights](https://huggingface.co/Dalision/Omni2Sound) | 2026-01 | 16 kHz | 25 Hz | 64 | waveform | CNN |
| **SoundReactor VAE**<br>[Paper](https://arxiv.org/abs/2510.02110) · [Code](https://github.com/SonyResearch/soundreactor_vae) · [Weights](https://drive.google.com/drive/folders/1rlROnePyQU4b8GzjkB07W5vlb297p5_c?usp=sharing) | 2025-10 | 48 kHz | 30 Hz | 64 | stereo waveform | CNN (Oobleck) |
| **HunyuanVideo-Foley Audio VAE**<br>[Paper](https://arxiv.org/abs/2508.16930) · [Code](https://github.com/Tencent-Hunyuan/HunyuanVideo-Foley) · [Weights](https://huggingface.co/tencent/HunyuanVideo-Foley) | 2025-08 | 48 kHz | 50 Hz | 128 | waveform | CNN |
| **Kling-Foley Mel-VAE**<br>[Paper](https://arxiv.org/abs/2506.19774) | 2025-06 | 44.1 kHz | 43 Hz | 40 | mel spectrogram | CNN |
| **SoundCTM-DiT VAE**<br>[Paper](https://arxiv.org/abs/2405.18503) · [Code](https://github.com/SonyResearch/soundreactor_vae) · [Weights](https://huggingface.co/koichisaito/soundctm_dit/tree/main/utils_checkpoints/vae/gaussiandac) | 2025-03 | 44.1 kHz | 43.07 Hz | 64 | mono waveform | CNN (DAC) |
| **MMAudio VAE 16 kHz**<br>[Paper](https://arxiv.org/abs/2412.15322) · [Code](https://github.com/hkchengrex/MMAudio) · [Weights](https://huggingface.co/hkchengrex/MMAudio) | 2024-12 | 16 kHz | 31.25 Hz | 20 | mel spectrogram | CNN |
| **MMAudio VAE 44.1 kHz**<br>[Paper](https://arxiv.org/abs/2412.15322) · [Code](https://github.com/hkchengrex/MMAudio) · [Weights](https://huggingface.co/hkchengrex/MMAudio) | 2024-12 | 44.1 kHz | 43.07 Hz | 40 | mel spectrogram | CNN |
| **MultiFoley DAC-VAE**<br>[Paper](https://arxiv.org/abs/2411.17698) | 2024-11 | 48 kHz | 40 Hz | 64 | waveform | CNN |
| **DACVAE / Movie Gen Audio Autoencoder**<br>[Paper](https://arxiv.org/abs/2410.13720) · [Code](https://github.com/facebookresearch/dacvae) · [Weights](https://huggingface.co/facebook/dacvae-watermarked) | 2024-10 | 48 kHz | 25 Hz | 128 | waveform | CNN |
| **EzAudio 1-D VAE**<br>[Paper](https://arxiv.org/abs/2409.10819) · [Code](https://github.com/haidog-yaqub/EzAudio) · [Weights](https://github.com/haidog-yaqub/EzAudio) | 2024-09 | 24 kHz | 50 Hz | 128 | waveform | CNN |
| **StableAudio1.0 / Stable Audio Open VAE**<br>[Paper](https://arxiv.org/abs/2407.14358) · [Code](https://github.com/Stability-AI/stable-audio-tools) · [Weights](https://huggingface.co/stabilityai/stable-audio-open-1.0) | 2024-07 | 44.1 kHz | 21.5 Hz | 64 | waveform | CNN |
| **Wave-VAE (Stability AI)**<br>[Code](https://github.com/Stability-AI/stable-audio-tools) | 2024-07 | 44.1 kHz | 21 Hz | 64 | waveform | N/R |
| **Auffusion VAE**<br>[Paper](https://arxiv.org/abs/2401.01044) · [Code](https://github.com/happylittlecat2333/Auffusion) · [Weights](https://huggingface.co/auffusion/auffusion) | 2024-01 | 16 kHz | 12.5 Hz | 128 | mel-spectrogram image | CNN |
| **AudioLDM 2 VAE**<br>[Paper](https://arxiv.org/abs/2308.05734) · [Code](https://github.com/haoheliu/AudioLDM2) · [Weights](https://huggingface.co/cvssp/audioldm2/tree/main/vae) | 2023-08 | 16 kHz | 25 Hz | 128 | mel spectrogram | CNN |
| **Make-An-Audio 2 Audio VAE**<br>[Paper](https://arxiv.org/abs/2305.18474) · [Code](https://github.com/bytedance/Make-An-Audio-2) · [Weights](https://huggingface.co/ByteDance/Make-An-Audio-2) | 2023-05 | 16 kHz | 31.25 Hz | 20 | mel spectrogram | CNN + Transformer |
| **AudioLDM VAE**<br>[Paper](https://arxiv.org/abs/2301.12503) · [Code](https://github.com/haoheliu/AudioLDM) · [Weights](https://huggingface.co/cvssp/audioldm-s-full-v2) | 2023-01 | 16 kHz | 25 Hz | 128 | mel spectrogram | CNN |
| **Make-An-Audio VAE**<br>[Paper](https://arxiv.org/abs/2301.12661) · [Code](https://github.com/Text-to-Audio/Make-An-Audio) · [Weights](https://github.com/Text-to-Audio/Make-An-Audio) | 2023-01 | 16 kHz | 7.8 Hz | 40 | mel spectrogram | CNN |

<p align="right"><a href="#top">↑ Back to top</a></p>

<a id="music"></a>
## 🎵 Music

Autoencoders designed for music generation and representation. **20 models · 17 with weights.**

| Model and resources | Year–Month | Sample rate | Frame rate | Dim | Feature | Architecture |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| **MiguMusic Semantic VAE**<br>[Paper](https://arxiv.org/abs/2612.01638) | 2026-12 | 48 kHz | 25 Hz | N/R | stereo waveform | Stable Audio |
| **MSVAE**<br>[Paper](https://arxiv.org/abs/2610.17187) · [Code](https://github.com/ASLP-lab/MSVAE) · [Weights](https://huggingface.co/ASLP-lab/MSVAE) | 2026-10 | 24 → 48 kHz | 25 Hz | 64 | stereo waveform | Transformer (MuQ) + CNN (DAC / BigVGAN) |
| **YuE2 VAE**<br>[Paper](https://arxiv.org/abs/2609.33757) · [Code](https://huggingface.co/m-a-p/YuE2-Vae/blob/main/modeling_vae.py) · [Weights](https://huggingface.co/m-a-p/YuE2-Vae) | 2026-09 | 48 kHz | 25 Hz | 64 | stereo waveform | CNN (Oobleck) |
| **SAGE**<br>[Paper](https://arxiv.org/abs/2609.32755) · [Code](https://github.com/francescobrigante/SAGE) · [Weights](https://huggingface.co/francescobrigante/SAGE) | 2026-09 | 44.1 kHz | 21.53 Hz | 64 | stereo complex STFT | Swin V2 Transformer |
| **MuVAE**<br>[Code](https://huggingface.co/mrfakename/MuVAE/blob/main/modeling_vae.py) · [Weights](https://huggingface.co/mrfakename/MuVAE) | 2026-09 | 48 kHz | 25 Hz | 64 | stereo waveform | CNN (Oobleck) |
| **εar-VAE2**<br>[Paper](https://arxiv.org/abs/2608.19843) · [Code](https://github.com/Eps-Acoustic-Revolution-Lab/EAR_VAE2) · [Weights](https://huggingface.co/earlab/EAR_VAE2) | 2026-08 | 48 kHz | 25 Hz | 128 | stereo complex STFT | 2D CNN |
| **SAME-L**<br>[Paper](https://arxiv.org/abs/2605.18613) · [Code](https://github.com/Stability-AI/stable-audio-3) · [Weights](https://huggingface.co/stabilityai/SAME-L) | 2026-05 | 44.1 kHz | 10.77 Hz | 256 | waveform | Transformer |
| **SAME-S**<br>[Paper](https://arxiv.org/abs/2605.18613) · [Code](https://github.com/Stability-AI/stable-audio-3) · [Weights](https://huggingface.co/stabilityai/SAME-S) | 2026-05 | 44.1 kHz | 10.77 Hz | 256 | waveform | Transformer |
| **ACE-Step 1.5 VAE**<br>[Paper](https://arxiv.org/abs/2602.00744) · [Code](https://github.com/ace-step/ACE-Step-1.5) · [Weights](https://huggingface.co/ACE-Step/Ace-Step1.5) | 2026-02 | 48 kHz | 25 Hz | 64 | waveform | CNN |
| **εar-VAE 48 kHz**<br>[Paper](https://arxiv.org/abs/2509.14912) · [Code](https://github.com/Eps-Acoustic-Revolution-Lab/EAR_VAE) · [Weights](https://huggingface.co/earlab/EAR_VAE/blob/main/pretrained_weight/ear_vae_v2_48k.pyt) | 2025-12 | 48 kHz | 50 Hz | 64 | stereo waveform | CNN + Transformer |
| **DiffRhythm 2 Music VAE**<br>[Paper](https://arxiv.org/abs/2510.22950) · [Code](https://github.com/ASLP-lab/DiffRhythm) | 2025-10 | 24 kHz | 5 Hz | 64 | waveform | CNN + Transformer |
| **CoDiCodec continuous branch**<br>[Paper](https://arxiv.org/abs/2509.09836) · [Code](https://github.com/SonyCSLParis/codicodec) · [Weights](https://pypi.org/project/codicodec/) | 2025-09 | 44.1 kHz | 10.77 Hz | 64 | complex STFT | CNN + Transformer |
| **εar-VAE 44.1 kHz**<br>[Paper](https://arxiv.org/abs/2509.14912) · [Code](https://github.com/Eps-Acoustic-Revolution-Lab/EAR_VAE) · [Weights](https://huggingface.co/earlab/EAR_VAE/blob/main/pretrained_weight/ear_vae_44k.pyt) | 2025-09 | 44.1 kHz | 43 Hz | 64 | stereo waveform | CNN + Transformer |
| **ACE-Step DCAE**<br>[Paper](https://arxiv.org/abs/2506.00045) · [Code](https://github.com/ace-step/ACE-Step) · [Weights](https://huggingface.co/ACE-Step/ACE-Step-v1-3.5B) | 2025-06 | 32 kHz | 10.77 Hz | 128 | mel spectrogram | CNN |
| **DiffRhythm VAE**<br>[Paper](https://arxiv.org/abs/2503.01183) · [Code](https://github.com/ASLP-lab/DiffRhythm) · [Weights](https://huggingface.co/ASLP-lab/DiffRhythm-vae) | 2025-03 | 44.1 kHz | 21.53 Hz | 64 | waveform | CNN |
| **Music2Latent**<br>[Paper](https://arxiv.org/abs/2408.06500) · [Code](https://github.com/SonyCSLParis/music2latent) · [Weights](https://huggingface.co/SonyCSLParis/music2latent) | 2024-08 | 44.1 kHz | 10.77 Hz | 64 | complex STFT | CNN + Transformer |
| **Descript Audio VAE (community)**<br>[Code](https://github.com/innnky/descript-audio-vae) · [Weights](https://github.com/innnky/descript-audio-vae) | 2024-01 | 44.1 kHz | 86.13 Hz | 128 | waveform | CNN |
| **Moûsai Diffusion Autoencoder**<br>[Paper](https://arxiv.org/abs/2301.11757) · [Code](https://github.com/archinetai/audio-diffusion-pytorch) | 2023-01 | 48 kHz | N/R | 32 | magnitude spectrogram | CNN |
| **Musika autoencoder**<br>[Paper](https://arxiv.org/abs/2208.08706) · [Code](https://github.com/marcoppasini/musika) · [Weights](https://huggingface.co/marcop/musika_ae) | 2022-08 | 22.05 kHz | 11.89 / 23.78 Hz | 32 / 64 | magnitude spectrogram | CNN |
| **RAVE v2 (MusicNet)**<br>[Paper](https://arxiv.org/abs/2111.05011) · [Code](https://github.com/acids-ircam/rave) · [Weights](https://play.forum.ircam.fr/rave-vst-api/get_model/musicnet) | 2021-11 | 44.1 kHz | 21.53 Hz | 16 | waveform | CNN |

<p align="right"><a href="#top">↑ Back to top</a></p>

<a id="singing"></a>
## 🎤 Singing

Singing reconstruction, singing voice synthesis, and voice conversion. **6 models · 1 with weights.**

| Model and resources | Year–Month | Sample rate | Frame rate | Dim | Feature | Architecture |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| **Mureka-Synth VAE**<br>[Paper](https://arxiv.org/abs/2612.01613) | 2026-12 | 44.1 kHz | 43.07 Hz | 64 | mono complex STFT | CNN decoder |
| **FM-Singer**<br>[Paper](https://arxiv.org/abs/2601.00217) · [Code](https://github.com/alsgur9368/FM-Singer) · [Weights](https://github.com/alsgur9368/FM-Singer) | 2026-01 | 44.1 kHz | 86.13 Hz | 192 | score/lyrics + waveform | CNN |
| **CSSinger**<br>[Paper](https://arxiv.org/abs/2412.08918) | 2024-12 | 44.1 kHz | 86.13 Hz | 192 | score/lyrics + waveform | CNN |
| **UniSyn**<br>[Paper](https://arxiv.org/abs/2212.01546) | 2022-12 | 24 kHz | 80 Hz | N/R | score/lyrics + waveform | CNN |
| **VISinger 2**<br>[Paper](https://arxiv.org/abs/2211.02903) | 2022-11 | 44.1 kHz | N/R | 192 | score/lyrics + waveform | CNN |
| **VISinger**<br>[Paper](https://arxiv.org/abs/2110.08813) | 2021-10 | 24 kHz | N/R | N/R | score/lyrics + waveform | CNN |

<p align="right"><a href="#top">↑ Back to top</a></p>

<a id="speech"></a>
## 🗣️ Speech

Speech reconstruction and conditional text-to-speech VAEs. **19 models · 17 with weights.**

| Model and resources | Year–Month | Sample rate | Frame rate | Dim | Feature | Architecture |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| **Hojo-TTS-Light V2 AudioVAE**<br>[Paper](https://arxiv.org/abs/2612.20795) · [Code](https://github.com/HojoAI/Hojo-TTS-Light-V2) · [Weights](https://huggingface.co/HojoAI/Hojo-TTS-Light-V2/tree/main/cuda/audio_vae) | 2026-12 | 24 kHz | 12.5 Hz | 64 | mono waveform | Causal CNN (DAC) |
| **DC-Speech-VAE2 (v2.0)**<br>[Code](https://github.com/KdaiP/DC-Speech-VAE2-Inference) · [Weights](https://huggingface.co/KdaiP/DC-Speech-VAE2/tree/main/2_0) | 2026-10 | 48 kHz | 5 Hz | 256 | mel spectrogram | CNN (Oobleck) |
| **SphereVAE**<br>[Paper](https://arxiv.org/abs/2609.09903) · [Code](https://github.com/ASLP-lab/SphereVAE) · [Weights](https://huggingface.co/ASLP-lab/SphereVAE) | 2026-09 | 24 kHz | 25 Hz | 64 | mono waveform | CNN + Transformer |
| **CuteTTS Audio VAE**<br>[Paper](https://arxiv.org/abs/2608.08638) · [Code](https://github.com/OPPO-Mente-Lab/CuteTTS) · [Weights](https://huggingface.co/OPPOer/CuteTTS/tree/main/weights/audio_vae) | 2026-08 | 24 kHz | 12.5 Hz | 64 | mono waveform | Causal CNN (DAC) |
| **RedAE (FireRedAudio)**<br>[Paper](https://arxiv.org/abs/2608.24168) · [Code](https://github.com/FireRedTeam/FireRedAudio) · [Weights](https://huggingface.co/FireRedTeam/FireRedAudio/tree/main/RedAE_decoder) (decoder) | 2026-08 | 24 kHz | 25 Hz | 64 | waveform | Transformer + iSTFT |
| **dots.tts AudioVAE**<br>[Paper](https://arxiv.org/abs/2606.07080) · [Code](https://github.com/studio-dots-ai/dots.tts) · [Weights](https://huggingface.co/rednote-hilab/dots.tts-base) | 2026-06 | 48 kHz | 25 Hz | 128 | waveform | CNN |
| **VoxCPM2 AudioVAE**<br>[Paper](https://arxiv.org/abs/2606.06928) · [Code](https://github.com/OpenBMB/VoxCPM) · [Weights](https://huggingface.co/openbmb/VoxCPM2) | 2026-06 | 16 → 48 kHz | 25 Hz | 64 | waveform | CNN |
| **HoliTok**<br>[Paper](https://arxiv.org/abs/2605.29948) · [Code](https://github.com/bovod-sjtu/HoliTok) · [Weights](https://github.com/bovod-sjtu/HoliTok) | 2026-05 | 48 kHz | 25 Hz | 128 | waveform | CNN |
| **JMAS-VAE**<br>[Paper](https://arxiv.org/abs/2604.12383) · [Code](https://github.com/changhao-cheng/JMAS-VAE) · [Weights](https://huggingface.co/ch-cheng/JMAS-VAE) | 2026-04 | 16 kHz | 40 Hz | 64 | waveform | CNN (DAC / BigVGAN) |
| **Semantic-DACVAE-Japanese-32dim**<br>[Paper](https://arxiv.org/abs/2612.20156) · [Code](https://github.com/Aratako/Irodori-TTS) · [Weights](https://huggingface.co/Aratako/Semantic-DACVAE-Japanese-32dim) | 2026-03 | 48 kHz | 25 Hz | 32 | mono waveform | CNN (DAC) |
| **LongCat Wav-VAE**<br>[Paper](https://arxiv.org/abs/2603.29339) · [Code](https://github.com/meituan-longcat/LongCat-AudioDiT) · [Weights](https://huggingface.co/meituan-longcat/LongCat-AudioDiT-3.5B) | 2026-03 | 24 kHz | 11.72 Hz | 64 | waveform | CNN |
| **MingTok-Audio**<br>[Paper](https://arxiv.org/abs/2511.05516) · [Code](https://github.com/inclusionAI/Ming-UniAudio) · [Weights](https://huggingface.co/inclusionAI/MingTok-Audio) | 2025-11 | 16 kHz | 50 Hz | 64 | waveform | Transformer |
| **SALAD-VAE**<br>[Paper](https://arxiv.org/abs/2510.07592) | 2025-10 | N/R | 7.8 Hz | 64 / 128 | complex STFT | CNN |
| **Semantic-VAE**<br>[Paper](https://arxiv.org/abs/2509.22167) · [Code](https://github.com/ZhikangNiu/Semantic-VAE) · [Weights](https://huggingface.co/zkniu/Semantic-VAE) | 2025-09 | 16 kHz | 40 Hz | 64 | condition + waveform | CNN |
| **Semantic-VAE-600k**<br>[Paper](https://arxiv.org/abs/2509.22167) · [Code](https://github.com/ZhikangNiu/Semantic-VAE) | 2025-09 | 16 kHz | 40 Hz | 64 | condition + waveform | CNN |
| **Semantic-VAE-A16**<br>[Paper](https://arxiv.org/abs/2509.22167) · [Code](https://github.com/ZhikangNiu/Semantic-VAE) · [Weights](https://huggingface.co/zkniu/Semantic-VAE/tree/main/acoustic_vae_dim16) | 2025-09 | 16 kHz | 40 Hz | 16 | condition + waveform | CNN |
| **Semantic-VAE-A64**<br>[Paper](https://arxiv.org/abs/2509.22167) · [Code](https://github.com/ZhikangNiu/Semantic-VAE) · [Weights](https://huggingface.co/zkniu/Semantic-VAE/tree/main/acoustic_vae_dim64) | 2025-09 | 16 kHz | 40 Hz | 64 | condition + waveform | CNN |
| **VoxCPM AudioVAE**<br>[Paper](https://arxiv.org/abs/2509.24650) · [Code](https://github.com/OpenBMB/VoxCPM) · [Weights](https://huggingface.co/openbmb/VoxCPM-0.5B/blob/main/audiovae.pth) | 2025-09 | 16 kHz | 25 Hz | 64 | waveform | CNN |
| **VibeVoice Acoustic Tokenizer**<br>[Paper](https://arxiv.org/abs/2508.19205) · [Code](https://github.com/microsoft/VibeVoice) · [Weights](https://huggingface.co/microsoft/VibeVoice-AcousticTokenizer) | 2025-08 | 24 kHz | 7.5 Hz | 64 | waveform | CNN |

<p align="right"><a href="#top">↑ Back to top</a></p>
