---
layout: page
title: PVNet
description: An end-to-end framework for long-range object perception.
img: assets/img/pvnet/2.png
importance: 1
category: work
related_publications: false
---

<div class="d-flex justify-content-end mb-3">
  <button id="lang-toggle-btn" type="button" class="btn btn-sm btn-outline-primary" onclick="toggleLanguage()">
    中文
  </button>
</div>

<div id="content-en" markdown="1">

This post reviews an on-vehicle long-range object perception model project that I led in 2025.

In dynamic object perception, Bird's Eye View (BEV) modeling is the prevailing paradigm. It constructs features via uniform voxel sampling in 3D space, followed by 3D feature processing to perform dynamic object detection and attribute estimation. As the perception range increases, the feature sampling volume expands, driving up both compute (including costly 3D convolutions) and memory consumption. On resource-constrained vehicle hardware, the resulting high latency struggles to meet the real-time and safety requirements of high-speed driving for distant targets. Consequently, expensive 3D modeling is typically restricted to within roughly a hundred meters ahead of and behind the ego vehicle.

<video autoplay loop muted playsinline width="70%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/1.mp4" type="video/mp4">
</video>

To achieve effective long-range object perception within a limited compute budget, one approach is to perform lighter-weight 2D object detection and state estimation in the front view. Using telephoto visual sensors, the system can clearly image vehicles beyond 300 meters within a narrower field of view. Running long-range object detection on these zoomed-in images has become another mainstream approach for distant perception. In contrast to BEV, these models are commonly referred to as front-view or Perspective View models.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/2.png" title="Object detection on front-view images" width="60%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="caption">
    Object detection on front-view monocular (stereo) images.
</div>

Before I took on this project, the industry generally relied on modular pipelines similar to the one shown below. The figure illustrates a stereo vision pipeline composed of detection, tracking, and state estimation modules: the detector identifies 2D objects in the image; the tracker handles temporal association (optionally paired with 2D Kalman filtering on the image plane); the disparity estimation module performs stereo matching and scene depth estimation from stereo pairs; the object depth estimator infers target depth from the stereo point cloud; and the time-to-collision (TTC) estimator predicts TTC based on changes in the target across sequential frames.

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/3.mp4" type="video/mp4">
</video>

As shown above, this architecture requires maintaining multiple standalone submodules, with heavy reliance on hand-crafted rules both within and across modules, leading to high system complexity and maintenance overhead. Moreover, a cascaded pipeline suffers from information loss between stages—for instance, when estimating object depth, the model only uses the depth map produced by the stereo disparity module without direct access to the raw visual features. Following the paradigm shift in perception from separate task-specific models toward one end-to-end multi-task model, I spearheaded a new model architecture that takes raw stereo video directly as input and performs long-range object perception and state estimation within a single unified network.

The figure below illustrates this end-to-end stereo video understanding architecture, which is a multi-branch network. First, the stereo images at the current timestamp pass through a feature extractor to produce multi-scale dual-view features. In the depth estimation branch, the model combines these multi-scale stereo features in a coarse-to-fine manner, progressively constructing cost volumes and disparity features from smaller to larger scales to output multi-scale disparity predictions; using camera calibration parameters, these disparity predictions are converted into scene depth estimates. In the object detection branch, the multi-scale visual features from the left image are explicitly fused with the depth-enriched features from the depth branch to form RGBD features.

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/4.mp4" type="video/mp4">
</video>

The steps above describe feature processing for a single frame. The model executes this process at each timestamp and caches the resulting RGBD features in a history buffer. At the current step, a temporal fusion module combines the cached historical features with the current RGBD features to produce temporally aware RGBDT features. The downstream detection head then performs object detection and attribute estimation on these RGBDT features: the first stage generates initial proposals via a Region Proposal module, while the second stage extracts instance-level features via RoIAlign to predict object categories, disparity (convertible to depth), and temporal scale change rate (convertible to time-to-collision), among other attributes.

While this end-to-end architecture is straightforward in design, training such a complex multi-task model effectively poses significant challenges. Because the network includes multiple prediction heads requiring supervision, an ideal training dataset would contain accurate ground-truth labels for every task. However, as the number of tasks grows, the cost and time required for high-quality annotation scale up accordingly, making such 'all-in-one' datasets extremely scarce. At the same time, a strong training set requires balanced data distributions and broad scenario coverage, creating an inherent trade-off between scene richness and label completeness. Consider two common dataset types, each with clear strengths yet unable to cover all supervision needs on its own: the first is human-annotated 2D image datasets, which offer high 2D bounding box and semantic accuracy without missing distant small objects, but generally lack accurate depth and velocity labels for dynamic targets; the second is LiDAR point cloud datasets, where auto-labeling pipelines provide accurate depth and velocity measurements, yet sparse LiDAR returns at long range—combined with cross-sensor calibration and synchronization errors—often lead to missed distant objects or inaccurate projected 2D boxes.

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/5.mp4" type="video/mp4">
</video>

To expand training scenario coverage, it is essential to make effective use of these imperfect datasets, which motivated the weakly supervised multi-source training scheme illustrated below. The pipeline incorporates three types of datasets providing stereo pseudo-depth (generated by a foundation teacher model), fine-grained 2D bounding box annotations, and LiDAR 3D bounding box annotations, respectively. During training, the model runs forward passes on all three dataset types and applies a grouped supervision strategy (with supervised outputs highlighted in bold in the figure): for the first group, only disparity prediction is supervised; for the second group, object detection and depth-related predictions are supervised; and for the third group, predicted detections are first associated with back-projected 3D ground truth to filter for high-confidence matches, after which high-quality depth and velocity supervision is applied to those matched objects. This design capitalizes on the strengths of each dataset while mitigating the negative impact of their respective limitations.

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/6.mp4" type="video/mp4">
</video>

Furthermore, to run within tight on-vehicle compute budgets, this training pipeline can incorporate Quantization-Aware Training (QAT) to optimize the quantized multi-task computation graph, jointly tuning both task-level model weights and quantization parameters to yield an efficient quantized multi-task network.

The examples below demonstrate PV-NET operating in highway scenarios. Under both standard highway conditions and long-tail scenarios, it achieves reliable depth estimation and long-range object perception.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/demo.jpg" title="PV-NET qualitative results in standard highway scenarios" width="100%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/highway.jpg" title="PV-NET qualitative results in long-tail scenarios" width="100%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="caption">
    Qualitative results of PV-NET in standard highway (top) and long-tail (bottom) scenarios. Top-left: left-camera images with 2D detection results. Bottom-left: predicted stereo depth maps. Bottom-right: object detection results in Bird's Eye View (BEV).
</div>

The example below illustrates an active safety scenario in which the ego vehicle approaches a stationary target at a constant speed of 20 m/s, plotting PV-NET's estimated target depth and velocity over time. As shown, PV-NET accurately captures the motion characteristics of distant targets.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/AS.png" title="PV-NET depth and velocity estimation over time" width="100%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="caption">
    Estimated target depth and relative velocity over time as the ego vehicle approaches a stationary target at 20 m/s.
</div>

Across all large-scale machine learning projects, there is always a tension between scenario coverage and annotation quality; effective weakly supervised training strategies help maximize cross-scenario generalization within limited time and resources.

</div>

<div id="content-zh" style="display: none;" markdown="1">

这篇文章回顾我在2025年领导的一个车端远距离目标感知模型项目。

在动态目标感知中，基于 Bird’s Eye View（BEV）的建模是当前的主流范式。它在三维空间中通过均匀体素采样构建特征，经过三维特征处理后完成动态目标的检测与属性估计。随着感知距离的增加，特征采样范围扩大，模型消耗的计算量（包含部分昂贵的三维卷积）和显存都会明显上升。在计算资源有限的车端场景下，这类方案的高时延难以满足高速行车对远距离目标感知的及时性与安全性要求。因此，昂贵的三维建模通常限制在本车前后百米左右。

<video autoplay loop muted playsinline width="70%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/1.mp4" type="video/mp4">
</video>

为了在有限的计算成本下实现有效的远距离目标感知，一种方式是在前视图上进行计算量更小的二维目标检测与状态估计。利用长焦视觉传感器，系统可以对一定视场角内、300米外的车辆有效成像。在这些变焦图像上进行远距离目标检测，成为远距离感知的另一条主流路线。与 BEV 相对，这类模型通常称为前视图或透视图模型（Perspective View models）。

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/2.png" title="前视图单目（双目）图像上的目标检测" width="60%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="caption">
    前视图单目（双目）图像上的目标检测结果。
</div>

在我开始领导这个项目之前，业界普遍采用类似下图的模块化管线。下图展示了一个双目系统中的管线，由检测、跟踪和状态估计等模块组成：检测模型负责从图像中检出2D目标；跟踪模块负责时序关联（可选配图像平面上的 KF 滤波）；视差估计模块负责从双目图像进行立体匹配和场景深度估计；目标深度估计模型负责从双目点云中估算目标深度；碰撞时间估计模型则根据目标在时序图像上的变化估算碰撞时间。

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/3.mp4" type="video/mp4">
</video>

可以看到，这套架构需要独立维护多个子模块，模块内部及模块之间依赖大量人工规则，带来了较高的系统复杂度和维护成本。此外，级联架构也受限于信息传递损失——例如，在进行目标深度估计时，模型只利用了双目视差模块计算的深度图，未能直接利用原始视觉模态信息。顺应当时感知技术从多个独立小模型向端到端多任务模型演进的趋势，我推动设计了一套新的模型架构，直接以原始双目视频为输入，用单个模型完成远距离目标的感知和状态估计。

下图展示了这个端到端的双目视频理解架构，它是一个包含多个分支的复杂模型。首先，当前时刻的双目图像经过特征提取器，得到多尺度的双视角特征。在深度估计分支中，模型结合多尺度双目视觉特征，采用从粗到精的策略，从小尺度到大尺度逐步构建代价立方体（cost volume）与视差特征，并输出多尺度的视差预测；通过标定参数，视差预测即可转换为场景的深度预测。在目标检测分支中，左图的多尺度视觉特征与深度估计分支中富含深度信息的特征进行显式融合，得到 RGBD 特征。

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/4.mp4" type="video/mp4">
</video>

上述流程描述了单帧时刻的特征处理。模型在每个时刻都会执行这一过程，并将生成的 RGBD 特征存入历史缓存。在当前时刻，时序融合模块将历史缓存特征与当前 RGBD 特征融合，得到包含时序信息的 RGBDT 特征。随后的目标检测部分基于 RGBDT 特征完成物体检测与属性估计：第一阶段通过 Region Proposal 模块生成初始候选框；第二阶段通过 RoIAlign 提取目标实例级特征，并预测目标类别、视差（可换算为深度）以及时序尺度变化率（可换算为碰撞时间）等属性。

虽然这一端到端架构在设计上直截了当，但要高效训练这样一个复杂的多任务模型颇具挑战。上述架构包含多个需要监督训练的预测任务，理想的训练数据集应当具备所有任务的精准标签。然而，随着任务数量增加，高质量标注的耗时也会同步增加，导致这类“全能”数据集的数量极其有限。与此同时，优质训练集还要求数据分布足够均匀、覆盖场景足够多，这与标注的完整性和精细度之间形成了天然矛盾。以下面两种类型的数据集为例，它们各有优势，但都无法单独满足全部监督需求：第一种是人工标注的 2D 图像数据集，具备优秀的 2D 框和语义标注精度，对远距离小目标也不漏标，但通常缺乏精准的动态目标深度和速度标签；第二种是激光雷达采集的点云数据集，利用点云自动标注技术可以获取动态目标的精准深度和速度，但由于激光雷达对远距离目标的采集点较为稀疏，加之传感器间的标定同步误差，容易导致远处小目标漏标或投影生成的 2D 框不够准确。

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/5.mp4" type="video/mp4">
</video>

为了提升训练场景的覆盖度，必须充分利用好这些不完美的数据集，由此催生了下图所示的基于弱监督学习的多数据源训练方案。方案中引入了三类数据集，分别提供双目伪深度（由基础 teacher 模型生成）、精细的 2D 框标注以及点云 3D 框标注。模型针对三类数据集分别进行前向推理，并采用分组监督策略（图中受监督的预测项以粗体表示）：对于第一组预测，仅监督视差预测；对于第二组预测，监督目标检测和深度相关预测；对于第三组预测，先将目标检测结果与 3D 真值的反投影关联，筛选出高置信度的监督信号，再对这些目标施加高质量的深度与速度监督信号进行参数优化。这一训练方案充分发挥了不同数据集的优势，同时抑制了它们固有缺陷对模型训练的负面影响。

<video autoplay loop muted playsinline width="100%" style="display: block; margin: 0 auto; border-radius: 6px;">
  <source src="/assets/img/pvnet/6.mp4" type="video/mp4">
</video>

此外，在车端算力有限的场景下，上述训练流程还可以引入量化感知训练（QAT），对量化后的多任务计算图进行优化，联合优化任务级别的模型参数与量化参数，从而得到高效运行的量化多任务网络。

下面的示例展示了 PV-NET 在高速场景下的运行效果。无论是在正常的高速场景还是长尾的眩光场景下，它都能完成高质量的深度估计和远距离目标感知。

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/demo.jpg" title="PV-NET 在常规高速场景下的定性结果" width="100%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/highway.jpg" title="PV-NET 在长尾场景下的定性结果" width="100%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="caption">
    PV-NET 在常规高速场景（上）与长尾场景（下）下的定性结果。左上：带有 2D 检测结果的左目图像；左下：预测的双目深度图；右下：鸟瞰图（BEV）下的目标检测结果。
</div>

下面的示例展示了在主动安全场景下，当本车以 20 m/s 速度匀速驶向静止目标时，PV-NET 输出的目标深度和速度估计随时间的变化曲线。可以看到，PV-NET 有效地完成了远距离目标的运动特性估计。

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/pvnet/AS.png" title="PV-NET 目标深度与速度随时间变化估计曲线" width="100%" class="img-fluid rounded z-depth-1 mx-auto d-block" zoomable=false %}
    </div>
</div>
<div class="caption">
    当本车以 20 m/s 速度驶向静止目标时，模型估计的目标深度和相对速度随时间的变化曲线。
</div>

在所有大规模机器学习项目中，都会面对场景覆盖和标注质量的矛盾，有效的弱监督训练策略能帮助模型在有限时间内最大限度地提升跨场景的泛化性。

</div>

<script>
function setLanguage(lang) {
  const enBlock = document.getElementById("content-en");
  const zhBlock = document.getElementById("content-zh");
  const btn = document.getElementById("lang-toggle-btn");

  if (lang === "zh") {
    enBlock.style.display = "none";
    zhBlock.style.display = "block";
    btn.textContent = "English";
  } else {
    enBlock.style.display = "block";
    zhBlock.style.display = "none";
    btn.textContent = "中文";
  }
}

function toggleLanguage() {
  const enBlock = document.getElementById("content-en");
  const nextLang = enBlock.style.display === "none" ? "en" : "zh";
  setLanguage(nextLang);
}

document.addEventListener("DOMContentLoaded", function () {
  const params = new URLSearchParams(window.location.search);
  setLanguage(params.get("lang") === "zh" ? "zh" : "en");
});
</script>