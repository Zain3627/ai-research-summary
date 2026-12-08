---
type: paper
tags:
  - research/paper
  - research/computer-vision
year: 2021
status: read
---

# VICReg: Variance-Invariance-Covariance Regularization for Self-Supervised Learning

**Authors:** Adrien Bardes, Jean Ponce, and Yann LeCun
**Year:** 2021 (ICLR 2022)
**Arxiv / Link:** https://arxiv.org/abs/2105.04906
**Area:** Computer Vision, Representation Learning

---

## Problem
Joint-embedding methods learn image representations without labels. Two augmented views of the same image are passed through two encoders, and the model is trained so that their embeddings are close. The problem is that the easiest way to make the embeddings close is to output the same constant vector for every image. This is called **collapse**, and the model learns nothing useful.

---

## Challenges
- Contrastive methods (SimCLR, MoCo) avoid collapse by pushing different images apart, but they need many negative samples, so large batches or a memory bank.
- Methods like BYOL and SimSiam avoid collapse with architectural tricks (predictor, stop-gradient, momentum encoder). They work, but it is not clear why, and both branches must be almost identical.
- Even when the embeddings are not constant, the dimensions can all encode the same information. This is called **informational collapse**.

---

## Proposed Solution
The authors proposed VICReg, which prevents collapse explicitly through the loss function instead of the architecture. Each branch has an **encoder** (ResNet-50) that produces the representation $Y$, followed by an **expander** (3 linear layers of size 8192) that produces the embedding $Z$. The loss is computed on $Z$, and the expander is thrown away after training. ![image](images/vicreg_architecture.png)

The loss has three terms:
- **Invariance $s$:** the mean squared distance between the embeddings of the two views. This makes the two views agree.
- **Variance $v$:** a hinge loss that keeps the standard deviation of every embedding dimension (over the batch) above 1. If all embeddings became the same vector, the standard deviation would be 0, so this term directly prevents collapse. The authors use the standard deviation and not the variance, because the gradient of the variance becomes almost 0 near collapse.
- **Covariance $c$:** pushes the covariance between every pair of dimensions toward 0. This decorrelates the dimensions, so they don't carry the same information. This term is borrowed from Barlow Twins.

$$
\ell(Z, Z') = \lambda\, s(Z, Z') + \mu\,[v(Z) + v(Z')] + \nu\,[c(Z) + c(Z')]
$$

With $\lambda = \mu = 25$ and $\nu = 1$. The important detail is that variance and covariance are applied to **each branch separately**. Only the invariance term connects the two branches, so they don't need to share weights or even have the same architecture.

---

## Contributions
- A simple loss that prevents collapse explicitly, without negative samples, stop-gradient, predictor, momentum encoder or normalization.
- The variance term, which can also be added to other methods to make their training more stable.
- Showed that joint-embedding learning can work with two different encoders, which opens the door to multi-modal data (e.g. image and text).

---

## Experimental Results
VICReg was pretrained on ImageNet for 1000 epochs and evaluated with a linear classifier on frozen features and with semi-supervised fine-tuning on 1% and 10% of the labels. It reached 73.2% top-1, the same as Barlow Twins and close to BYOL and SwAV, without using any of their tricks. ![image](images/imagenet_results.png)

On transfer tasks, it performed on par with the best methods on classification (Places205, VOC07, iNat18), but was slightly behind them on object detection and segmentation. ![image](images/transfer_results.png)

On image-text retrieval on MS-COCO, where the two branches are completely different networks, VICReg outperformed both Barlow Twins and the contrastive VSE++ loss. ![image](images/retrieval_results.png)

The ablations showed two interesting results:
- Without the variance term VICReg collapses in every setting. Adding the variance term to SimSiam made it work even without its predictor or batch normalization. ![image](images/variance_in_other_methods.png)
- When the two branches have different weights or different architectures (ResNet-50 with ResNet-101 or ViT-S), VICReg drops much less than Barlow Twins, and BYOL can't be trained at all. ![image](images/weight_sharing.png)

---

## Strengths
- The loss is simple and every term has a clear job, so it is easy to understand what goes wrong during training.
- No negative samples, memory bank, or asymmetric tricks are needed.
- The branches can be different, which makes it usable for multi-modal learning.
- The variance term is modular and improves other methods as well.

---

## Weaknesses / Limitations
- It is not state of the art. It is behind BYOL and SwAV with multi-crop on ImageNet and on detection tasks.
- The expander is very large (8192 x 3), and the covariance matrix grows with the square of the embedding dimension, which adds memory and compute.
- The three loss coefficients were found by grid search, and it is not clear how well they transfer to other datasets.
- Only the linear evaluation was run with several seeds. The other experiments were run once, so small differences may not be meaningful.

---

## Personal Notes
- The main idea: collapse can be prevented with a loss term instead of an architectural trick. Variance stops everything collapsing to one point, and covariance stops everything collapsing onto a few dimensions.
- VICReg is close to Barlow Twins, but it moves the regularization from the correlation between the two branches to the statistics inside each branch. This small change is what allows different encoders.

---

## Reproducibility
The paper is highly reproducible. The loss, architecture, hyperparameters and augmentations are clearly described in the paper and appendices, and the authors released their code and pretrained weights. The full setup (1000 epochs on ImageNet with batch size 2048) is expensive, but the authors report that 100 epochs give consistent results, which makes a smaller reproduction realistic.
