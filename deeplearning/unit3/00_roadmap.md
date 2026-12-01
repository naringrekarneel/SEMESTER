# Deep Learning — Unit 3: Convolutional Neural Networks (CNN) Roadmap

> **Target Directory:** `SEMESTER/deeplearning/unit3/`  
> **Syllabus Scope:** Convolution Operation, Padding, Stride, Pooling, CNN Architecture Design, Classic Architectures (LeNet, AlexNet, ZF-Net, VGGNet, GoogLeNet, ResNet), Width and Depth of Neural Networks, Transfer Learning, Data Augmentation Techniques, Object Detection (YOLO/R-CNN), Image Segmentation (U-Net), Visualization of CNN, Evaluation for Image Models.

---

## Complete Learning Sequence

| Order | File Name | Topic Title | Core Focus Areas |
| :---: | :--- | :--- | :--- |
| **00** | `00_roadmap.md` | **Unit 3 Syllabus Roadmap** | Complete study sequence & checkpoints |
| **01** | `01_convolution_operation.md` | **Convolution Operation** | Cross-correlation vs convolution, kernels, feature maps, RGB multi-channel conv, parameter sharing |
| **02** | `02_padding_stride_and_pooling.md` | **Padding, Stride, and Pooling** | Valid/Same padding, stride, spatial output dimension formula, receptive fields, Max/Avg/Global pooling |
| **03** | `03_cnn_architecture_design.md` | **CNN Architecture Design** | Conv-ReLU-Pool blocks, $1\times 1$ convolutions, tensor shape tracking, parameter & FLOP calculation |
| **04** | `04_classic_architectures_part1.md` | **Classic CNNs I: LeNet, AlexNet, ZF-Net** | Evolution from LeNet-5 to AlexNet (ReLU, Dropout, GPUs) and ZF-Net (DeconvNet hyperparameter tuning) |
| **04a** | `04a_revision_sheet.md` | **Revision Checkpoint I (Topics 01–04)** | Consolidated summary, conceptual connections & mini quiz |
| **05** | `05_classic_architectures_part2.md` | **Classic CNNs II: VGGNet, GoogLeNet, ResNet** | Stacked $3\times 3$ filters (VGG), Inception modules ($1\times 1$ bottleneck), Residual skip connections |
| **06** | `06_width_and_depth_of_neural_networks.md` | **Width and Depth of Neural Networks** | Expressiveness vs degradation problem, WideResNet, EfficientNet compound scaling |
| **07** | `07_transfer_learning_and_data_augmentation.md` | **Transfer Learning & Data Augmentation** | Feature extraction vs fine-tuning, layer freezing, geometric/photometric transforms, Mixup/CutMix |
| **08** | `08_object_detection_yolo_and_rcnn.md` | **Object Detection: R-CNN Family & YOLO** | Two-stage (R-CNN, Fast/Faster R-CNN, RPN) vs single-stage (YOLO), anchors, NMS |
| **08a** | `08a_revision_sheet.md` | **Revision Checkpoint II (Topics 05–08)** | Consolidated summary, architectural trade-offs & mini quiz |
| **09** | `09_image_segmentation_and_unet.md` | **Image Segmentation & Introduction to U-Net** | Semantic vs Instance segmentation, encoder-decoder, transposed convolution, U-Net skip connections |
| **10** | `10_visualization_of_cnn.md` | **Visualization of CNNs** | Filter/feature map visualization, DeconvNet, Occlusion sensitivity, Saliency maps, Grad-CAM |
| **11** | `11_evaluation_for_image_models.md` | **Evaluation for Image Models** | Accuracy/F1, IoU, Precision-Recall, AP & mAP (COCO/VOC), Pixel Accuracy, Mean IoU, Dice score |
| **11a** | `11a_revision_sheet.md` | **Final Revision Checkpoint (Topics 09–11)** | Full unit wrap-up, metric formulas & final mock quiz |

---

## Navigation Commands

* `next` — Generate & push the next topic in the sequence.
* `confused` — Simplify the current topic with extra intuition and update its Markdown file.
* `advance` — Expand the current topic with deeper mathematical derivations / advanced details.
* `skip` — Skip the current topic and jump immediately to the next one.
