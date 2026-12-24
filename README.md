# Awesome Diffusion Models for Video Super-Resolution

> A curated list of resources for **Video Super-Resolution (VSR)** using **Diffusion Models**.  
> 一个关于 **基于扩散模型的视频超分辨率 (VSR)** 精选资源的列表。

> ⚡️ **Note:** This list is updated **daily** by following arXiv. If you find anything missing, feel free to open an issue! 😊
---

## 📖 Table of Contents / 目录
- [Introduction / 简介](#introduction)
- [Papers / 论文](#papers)
  - [2026](#2026-papers)
  - [2025](#2025-papers)
  - [2024](#2024-papers)
- [Datasets / 数据集](#datasets)
---

<a id="introduction"></a>
## 🌟 Introduction / 简介
This repository focuses on collecting resources related to **Video Super-Resolution (VSR)** using **Diffusion Models**, including papers, open-source code and datasets. It serves as a one-stop reference for researchers and developers interested in this field.

本仓库专注于收集 **基于扩散模型 (Diffusion Models)** 的 **视频超分辨率 (VSR)** 相关资源，包括论文、开源代码、数据集，为对该领域感兴趣的研究者和开发者提供一站式参考资料。

---

<a id="papers"></a>
## 📄 Papers / 论文

> The following papers are arranged in chronological order based on their posting time on arXiv.  
> 以下的论文排列顺序是按照在 arXiv 上发布的时间顺序排列的。

> TODO: VSR models inherent in video foundation models.

<a id="2026-papers"></a>
### 2026
| Title                                                                                 | Published                                             | Code                                                    | Keywords                      |
|---------------------------------------------------------------------------------------|-------------------------------------------------------|---------------------------------------------------------|-------------------------------|
| **OSDEnhancer**: Taming Real-World Space-Time Video Super-Resolution with One-Step Diffusion | [Arxiv2026(Jan)](https://arxiv.org/abs/2601.20308) | [Demo](https://www.youtube.com/watch?v=Qp93HvXNAi4&feature=youtu.be)      | T2V(CogVideoX1.5-5B)-based, one-step |
| **LSGQuant**: Layer-Sensitivity Guided Quantization for One-Step Diffusion Real-World Video Super-Resolution | [ICML2026(Feb)](https://arxiv.org/abs/2602.03182) | [Github](https://github.com/zhengchen1999/LSGQuant)      | T2V(Wan2.1-1.3B)-based, quantization for one-step VSR|
| **Tiled Prompts**: Overcoming Prompt Underspecification in Image and Video Super-Resolution | [ECCV2026(Feb)](https://arxiv.org/abs/2602.03342) |      | I2V(I2VGen-XL)-based, Use Qwen3-VL-8B-Instruct for stronger prompt|
| **D^2-VR**: Degradation-Robust and Distilled Video Restoration with Synergistic Optimization Strategy | [Arxiv2026(Feb)](https://arxiv.org/abs/2602.08395) |    | T2I(SD x4 Upscaler)-based|
|Improved Adversarial Diffusion Compression for Real-World Video Super-Resolution | [ICLR2026(Feb)](https://arxiv.org/abs/2603.00458) |    | T2I(SD2.1)-based, one-step|
| **SparkVSR**: Interactive Video Super-Resolution via Sparse Keyframe Propagation | [ECCV2026(Mar)](https://arxiv.org/abs/2603.16864) | [Github](https://github.com/taco-group/SparkVSR)   | I2V(CogVideoX1.5-5B-I2V)-based, one-step|
| **DUO-VSR**: Dual-Stream Distillation for One-Step Video Super-Resolution | [CVPR2026(Mar)](https://arxiv.org/abs/2603.22271) | [Github](https://github.com/cszy98/DUO-VSR)   | T2V(Wan2.1-1.3B)-based, one-step|
| **InstaVSR**: Taming Diffusion for Efficient and Temporally Consistent Video Super-Resolution | [Arxiv2026(Mar)](https://arxiv.org/abs/2603.26134) |    | T2I(SD2.1)-based, one-step|
| NTIRE2026 Challenge on Short-form UGC Video Restoration in the Wild with Generative Models: Datasets, Methods and Results | [NTIRE2026(Apr)](https://arxiv.org/abs/2604.10551) |    | UGC video, mainly T2V-based and one-step|
| **DiffST**: Spatiotemporal-Aware Diffusion for Real-World Space-Time Video Super-Resolution | [Arxiv2026(May)](https://arxiv.org/abs/2605.13182) | [Github](https://github.com/zhengchen1999/DiffST)   | T2V(Wan2.1-1.3B)-based, one-step|
| **DTG-Restore**: Training-Free Diffusion Refinement for Generative Video Super-Resolution | [CVPR2026(Jun)](https://arxiv.org/abs/2605.30431) |    | T2V(Wan)-based, training-free|
| **LiteVSR**: Lightweight Adaptation of Frozen Diffusion Transformers for Video Super-Resolution | [ICML2026(Jun)](https://arxiv.org/abs/2606.09250) |    | T2V(Wan2.2-TI2V-5B)-based|
| **SwiftVR**: Real-Time One-Step Generative Video Restoration | [Arxiv2026(Jun)](https://arxiv.org/pdf/2606.09516) |  [Github](https://github.com/H-oliday/SwiftVR)  | T2V(Wan2.2-TI2V-5B)-based, one-step|
| **RGFVR**: Reference-Guided Face Video Restoration with Flow Matching | [Arxiv2026(Jun)](https://arxiv.org/abs/2606.16401) |    | T2V(Wan2.1-1.3B)-based, face restoration|
| **SATB-VR**: Training Few-Step Video Restoration Diffusion Model using SNR-Aware Trajectory Blending | [Arxiv2026(Jun)](https://arxiv.org/abs/2606.28677) | [Github](https://github.com/chenxx89/SATB-VR)   | T2V(CogVideoX1.5-5B)-based|
| **DTI**: Dynamic Trajectory Initialization for Generative Face Video Super-Resolution | [ECCV2026(Jun)](https://arxiv.org/abs/2606.29198) | [Github](https://github.com/MediaX-SJTU/DTI)   | T2V(Wan2.1-1.3B)-based, face restoration|
| **AVSR-Diff**: Scale-Agnostic Diffusion Priors for Temporally Consistent Arbitrary-Scale Video Super-Resolution | [ECCV2026(Jul)](https://arxiv.org/abs/2607.00987) | [Github](https://kaist-viclab.github.io/AVSR-Diff/)   | T2I(SD x4 Upscaler)-based |
| **FADRA**: Frequency-Aware Diffusion with Residual Adaptation for Video Face Restoration | [Arxiv2026(Jul)](https://arxiv.org/abs/2607.06389) |    | T2V(Wan2.1-1.3B)-based, face restoration |
| **LPM**: Industrial-Scale Generative Video Restoration | [Arxiv2026(Jul)](https://arxiv.org/abs/2607.13460) |    | Train from scratch |
| **TRaM-VSR**: Importance-Aware Token Routing and Merging for One-Step Diffusion Video Super-Resolution | [Arxiv2026(Jul)](https://arxiv.org/abs/2607.22231) |  [Github](https://github.com/Ree1s/TRaM-VSR)  | Plug-and-play module |
| **PS-SR**:Pseudo-Single-StepVideoSuper-ResolutionviaSpeculativeDiffusion | [CVPR2026(Jul)](https://openaccess.thecvf.com/content/CVPR2026/papers/Wu_PS-SR_Pseudo-Single-Step_Video_Super-Resolution_via_Speculative_Diffusion_CVPR_2026_paper.pdf) |  [Github](https://github.com/HiDream-ai/PS-SR)  | T2V(Wan2.1-T2V-1.3B)-based |
| **LoCoVSR**: Local Context Diffusion Posterior Sampling for Video Super-Resolution | [Arxiv2026(Sep)](https://arxiv.org/abs/2609.32742) |    | Based on pretrained DDPM, face restoration |
| **RelayVSR**: Large–small Model Collaboration for Efficient Rea-world Video Superresolution | [Arxiv2026(Sep)](https://arxiv.org/abs/2609.37850) | [Github](https://github.com/kopperx/RelayVSR)   | TI2V(Wan2.2-TI2V-5B)-based, one-step |
| **ReCaVSR**: One-Step Streaming Diffusion Video Super-Resolution with Recycled Latents and Learned Cache Routing | [Arxiv2026(Sep)](https://arxiv.org/abs/2609.37831) | [Github](https://github.com/kopperx/ReCaVSR)   | TI2V(Wan2.2-TI2V-5B)-based, one-step streaming |
| **FastVR**: Efficient Streaming Video Restoration with One-Step Diffusion | [Arxiv2026(Sep)](https://arxiv.org/abs/2609.36757) | [Github](https://github.com/chenxx89/FastVR)   | TI2V(Wan2.2-TI2V-5B)-based, one-step streaming |
| **SoL-Refiner**: Speed-of-Light One-Step Refinement for High-Resolution Video | [Arxiv2026(Sep)](https://arxiv.org/abs/2609.37969) | [Github](https://github.com/NVlabs/Sana/tree/sol-engine/models/sol-refiner)   | TI2V(LTX-2.3-Refiner)-based, one-step streaming |
| High-Throughput Generative Video Super-Resolution on a Single Consumer GPU | [Arxiv2026(Oct)](https://arxiv.org/abs/2610.13179) |    | T2I(SD2.1)-based, one-step, training-free |
| Streaming-Aware Diffusion for Real-Time Video Super-Resolution via Cross-Step Attention | [Arxiv2026(Oct)](https://arxiv.org/abs/2610.11746) |    | T2I-based, streaming |
| **FlashVSR+**: Efficient Video Super-Resolution via Hybrid Attention and Reward-Yield Distribution Matching | [Arxiv2026(Oct)](https://arxiv.org/abs/2610.17552) | [Github](https://github.com/OpenImagingLab/FlashVSR_Plus) | FlashVSR-based, one-step streaming, reward-guided distillation |
| **SCOPE-VSR**: A Broad-Coverage Training Dataset for Video Super-Resolution | [Arxiv2026(Oct)](https://arxiv.org/abs/2610.24604) | [Github](https://github.com/gyliao2768/SCOPE-VSR) | Proposed dataset contains 27,351 high-quality video; proposed method is T2V(Wan2.1-1.3B)-based.|
| Harnessing Image Diffusion Prior for Photo-Realistic Video Restoration | [NIPS2026(Nov)](https://arxiv.org/pdf/2611.22874) | [Project](https://super-generative-prior.github.io/papers/hypi2vr) | T2I(HYPIR-Flux-dev)-based, one-step.|
| FlexVSR: Continuous-Scale Super-Resolution for Streaming Video Generation | [Arxiv2026(Nov)](https://arxiv.org/abs/2611.26178v1) |  | T2V(Wan2.1-1.3B)-based |
| **SMORE**: Scene Modeling Regularization for Zero-Shot Video Restoration | [Arxiv2026(Dec)](https://arxiv.org/abs/2612.06916) |  | T2I(FLUX.2 [dev])-based |
| **StreamST**: Real-Time Streaming Space-Time Video Super-Resolution with Diffusion Models | [Arxiv2026(Dec)](https://arxiv.org/abs/2612.14373) |  | TI2V(Wan2.2-5B)-based, one-step streaming |
| **VOVR**: Effective Vision-Only Video Restoration | [Arxiv2026(Dec)](https://arxiv.org/abs/2612.37737) | [Github](https://github.com/PolyU-VCLab/VOVR) | Train from scratch, vision-only, one-step|

<a id="2025-papers"></a>
### 2025
| Title                                                                                 | Published                                             | Code                                                    | Keywords                      |
|---------------------------------------------------------------------------------------|-------------------------------------------------------|---------------------------------------------------------|-------------------------------|
| **SeedVR**: Seeding Infinity in Diffusion Transformer Towards Generic Video Restoration | [CVPR2025(Jan)](https://arxiv.org/abs/2501.01320) | [GitHub](https://github.com/ByteDance-Seed/SeedVR)      | Start from Stable Diffusion3, and train the full model on 256 NVIDIA H100-80G GPUs |
| **DiffVSR**: Enhancing Real-World Video Super-Resolution with Diffusion Models for Advanced Visual Quality and Temporal Consistency | [ICCV2025(Jan)](https://arxiv.org/abs/2501.10110v2) | [GitHub](https://github.com/xh9998/DiffVSR)      | T2I(SD x4 Upscaler)-based |
| **STAR**: Spatial-Temporal Augmentation with Text-to-Video Models for Real-World Video Super-Resolution | [ICCV2025(Feb)](https://arxiv.org/abs/2501.02976) | [GitHub](https://github.com/NJU-PCALab/STAR)      | T2V(CogVideoX-5B)-based |
| **UltraVSR**: Achieving Ultra-Realistic Video Super-Resolution with Efficient One-Step Diffusion Space | [ACMMM2025(May)](https://arxiv.org/abs/2505.19958) | [GitHub](https://github.com/yongliuy/UltraVSR)     | T2I(SD)-based, one-step |
| **DOVE**: Efficient One-Step Diffusion Model for Real-World Video Super-Resolution | [NIPS2025(May)](https://arxiv.org/abs/2505.16239) |   [GitHub](https://github.com/zhengchen1999/DOVE/)   | T2V(CogVideoX1.5-5B)-based, one-step |
| **LiftVSR**: Lifting Image Diffusion to Video Super-Resolution via Hybrid Temporal Modeling with Only 4×RTX4090s | [Arxiv2025(Jun)](https://arxiv.org/abs/2506.08529) |   [GitHub](https://github.com/kopperx/LiftVSR)   | T2I(PixArt-α)-based |
| **DLoRAL**: One-Step Diffusion for Detail-Rich and Temporally Consistent Video Super-Resolution | [NIPS2025(Jun)](https://arxiv.org/abs/2506.15591) |   [GitHub](https://github.com/yjsunnn/DLoRAL)   | T2I(SD2.1)-based, one-step |
| **SeedVR2**: One-Step Video Restoration via Diffusion Adversarial Post-Training | [ICLR2026(Jun)](https://arxiv.org/abs/2506.05301) | [GitHub](https://github.com/ByteDance-Seed/SeedVR)      | Based on [SeedVR](https://arxiv.org/abs/2501.01320), one-step |
| **SimpleGVR**: A Simple Baseline for Latent-Cascaded Video Super-Resolution | [	ICLR2026(Jun)](https://arxiv.org/abs/2506.19838) |     | T2V-intialized, train on 16 NVIDIA H800-80G GPUs |
| **DAM-VSR**: Disentanglement of Appearance and Motion for Video Super-Resolution | [SIGGRAPH2025(Jul)](https://arxiv.org/abs/2507.01012) | [GitHub](https://github.com/kongzhecn/DAM-VSR)      | I2V(Stable Video Diffusion)-based |
| **TurboVSR**: Fantastic Video Upscalers and Where to Find Them | [ICCV2025(Jul)](https://arxiv.org/abs/2506.23618) |      | I2V(LTX-Video)-based |
| **RealisVSR**: Detail-enhanced Diffusion for Real-World 4K Video Super-Resolution | [Arxiv2025(Jul)](https://arxiv.org/abs/2507.19138) |  [Github](https://zws98.github.io/RealisVSR-project/)    | T2V(Wan2.1-1.3B)-based |
| Semantic and Temporal Integration in Latent Diffusion Space for High-Fidelity Video Super-Resolution | [ICME2025(Aug)](https://arxiv.org/abs/2508.00471) |      | T2I(SD2.1)-based |
| **Vivid-VR**: Distilling Concepts from Text-to-Video Diffusion Transformer for Photorealistic Video Restoration | [ICLR2026(Aug)](https://arxiv.org/abs/2508.14483) | [Github](https://github.com/csbhr/Vivid-VR)     | T2V(CogVideoX1.5-5B)-based |
| **OS-DiffVSR**: Towards One-step Latent Diffusion Model for High-detailed Real-world Video Super-Resolution | [Arxiv2025(Sep)](https://arxiv.org/abs/2509.16507) |     | T2I(SD2.1)-based, one-step |
| Towards Redundancy Reduction in Diffusion Models for Efficient Video Super-Resolution | [Arxiv2025(Sep)](https://arxiv.org/abs/2509.23980) |  [Github](https://github.com/jp-guo/OASIS)   | T2V(Wan2.1-1.3B)-based, one-step |
| Asymmetric VAE for One-Step Video Super-Resolution Acceleration | [Arxiv2025(Sep)](https://arxiv.org/abs/2509.24142) |   [Github](https://github.com/JianzeLi-114/FastVSR)  | T2V(CogVideoX1.5-5B)-based, one-step |
| **PatchVSR**: Breaking Video Diffusion Resolution Limits with Patch-wise Video Super-Resolution | [CVPR2025(Sep)](https://arxiv.org/abs/2509.26025) | [Project](https://shiandu.github.io/PatchVSR-website/)    | T2V-based |
| **L∀TINO**: Latent Video Consistency Inverse Solver for High Definition Video Restoration | [ICLR2026(Oct)](https://arxiv.org/abs/2510.01339) |    |     |
| **InfVSR**: Breaking Length Limits of Generic Video Super-Resolution | [ICML2026(Oct)](https://arxiv.org/abs/2510.00948) |  [Github](https://github.com/Kai-Liu001/InfVSR)   | T2V(Wan2.1-1.3B)-based, one-step |
| **UniMMVSR**: A Unified Multi-Modal Framework for Cascaded Video Super-Resolution | [Arxiv2025(Oct)](https://arxiv.org/abs/2510.08143) |  [GitHub](https://github.com/ShianDu/UniMMVSR)   | T2V-based, hybrid-modal conditions |
| **MoA-VR**: A Mixture-of-Agents System Towards All-in-One Video Restoration | [JSTSP2025(Oct)](https://arxiv.org/abs/2510.08508) |  [GitHub](https://github.com/MediaX-SJTU/MoA-VR)   | Agent-based video restoration |
| **FlashVSR**: Towards Real-time Diffusion-based Streaming Video Super-Resolution | [CVPR2026(Oct)](https://arxiv.org/abs/2510.12747) | [GitHub](https://github.com/OpenImagingLab/FlashVSR)    | T2V(Wan 2.1–1.3B)-based, one-step |
| Rethinking Diffusion Model-Based Video Super-Resolution: Leveraging Dense Guidance from Aligned Features | [CVPR2026(Nov)](https://arxiv.org/abs/2511.16928) | [Github](https://github.com/tszssong/DGAF-VSR)    | T2I(SD x4 Upscaler)-based   |
| **STCDiT**: Spatio-Temporally Consistent Diffusion Transformer for High-Quality Video Super-Resolution | [CVPR2026(Nov)](https://arxiv.org/abs/2511.18786) |  [GitHub](https://github.com/JyChen9811/STCDiT)   | T2V(Wan2.1 T2V-1.3B and Wan 2.1 I2V-14B)-based   |
| **CreativeVR**: Diffusion-Prior-Guided Approach for Structure and Motion Restoration in Generative and Real Videos | [Arxiv2025(Dec)](https://arxiv.org/abs/2512.12060) |  [Project](https://daveishan.github.io/creativevr-webpage/)   | T2V(Wan2.1-1.3B)-based   |
| **Stream-DiffVSR**: Low-Latency Streamable Video Super-Resolution via Auto-Regressive Diffusion | [ECCV2026(Dec)](https://arxiv.org/abs/2512.23709) | [GitHub](https://github.com/jamichss/Stream-DiffVSR)      | T2I(SD x4 Upscaler)-based |



<a id="2024-papers"></a>
### 2024
| Title                                                                                                  | Published | Code                                                    | Keywords                      |
|--------------------------------------------------------------------------------------------------------|-----------|---------------------------------------------------------|-------------------------------|
| **Upscale-A-Video**: Temporal-Consistent Diffusion Model for Real-World Video Super-Resolution         | [CVPR2024(Dec)](https://arxiv.org/abs/2312.06640) | [GitHub](https://github.com/sczhou/Upscale-A-Video)     | T2I(SD x4 Upscaler)-based                     |
| **MGLD-VSR**: Motion-Guided Latent Diffusion for Temporally Consistent Real-world Video Super-resolution             | [ECCV2024(Dec)](https://arxiv.org/abs/2312.00853) | [GitHub](https://github.com/IanYeung/MGLD-VSR)          | T2I(SD2.1)-based                     |

---

<a id="datasets"></a>
## 📊 Datasets / 数据集
### Train
- [LSDIR](https://huggingface.co/ofsoundof/LSDIR/tree/main) - High-quality image dataset that contains 84,991 training images, 1,000 validation images, and 1,000 test images.
- [REDS](https://seungjunnah.github.io/Datasets/reds.html) - 300 video sequences with resolution of 720×1280, and each video has 100 frames.  
- [OpenVid-1M](https://huggingface.co/datasets/nkp37/OpenVid-1M) - A high-quality text-to-video dataset, and all videos in the OpenVid-1M dataset have resolutions of at least 512×512.  
- [WebVid-2M](https://opendatalab.com/OpenDataLab/WebVid-2M) - A large-scale dataset containing 2.5M text-video pairs with resolution of 336×596.
- [YouHQ-Train](https://drive.google.com/file/d/1f8g8gTHzQq-cKt4s94YQXDwJcdjL59lK/view) - 38,576 videos witwh resolution of 1080 × 1920 for training, each of which has around 32 frames.
- [UltraVideo](https://huggingface.co/datasets/APRIL-AIGC/UltraVideo) - A high-quality test-to-video dataset, containing 42K short videos (3∼10 seconds) and 17K long videos (≥10 seconds) with 4k/8k resolution.
- [SpatialVID](https://huggingface.co/datasets/SpatialVID/SpatialVID) - A large-scale video dataset containing 2.7M 1280x720 clips. A subset of it [SpatialVID-HQ](https://huggingface.co/datasets/FelixYuan/SpatialVID-HQ) owns 365k clips with higher criterion on aesthetics and motion quality.
- [Sekai](https://huggingface.co/datasets/Lixsp11/Sekai-Project) - A large-scale long video dataset containing Sekai-Real and Sekai-Game datasets, which provides 6620 hours of 720p real-world videos and 60 hours of 720p game-synthesized videos, respectively.

### Test
- [RealVSR](https://github.com/IanYeung/RealVSR) - The dataset consists of 500 LR-HR sequence pairs with **real degradation**, each of which has 50 frames in length and 1024×512 pixels in size.
- [YouHQ-Test](https://drive.google.com/file/d/1rkeBQJMqnRTRDtyLyse4k6Vg2TilvTKC/view) - 40 video clips for evaluation, each of which has around 32 frames.
- [RealisVideo-4K-Test](https://huggingface.co/datasets/WisonZws/RealisVideo-4K) - 1,000 high-definition video(4K)-text pairs. 
- [SPMCS](https://github.com/jiangsutx/SPMC_VideoSR) - 30 different videos, each of them contains 31 frames.
- [UDM10](https://drive.google.com/file/d/1G4V4KZZhhfzUlqHiSBBuWyqLyIOvOs0W/edit) - 10 video sequences, each containing 32 consecutive frames with a resolution of 720x1272.
- [VideoLQ](https://drive.google.com/drive/folders/1-1iJRNdqdFZWOnoUU4xG1Z1QhwsGwMDy) - 50 video sequences, with each sequence containing a variable number of frames ranging from 33 to 100.
---

:star: If it is helpful to your videos or projects, please help star this repo. Thanks! :hugs:

<div>
    <a href="https://github.com/yjsunnn/Awesome-video-super-resolution-diffusion/" target="_blank" style="text-decoration: none;">
        <img src="https://visitor-badge.laobi.icu/badge?page_id=yjsunnn/Awesome-video-super-resolution-diffusion">
    </a>
</div>
