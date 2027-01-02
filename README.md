# Daily ZPD Learning — 每日最近发展区跨学科深度笔记

> 基于维果茨基 **最近发展区（Zone of Proximal Development, ZPD）** 理论构建的个人每日认知拓展与深度学习花园。  
> 核心原则：**拒绝浅层鸡汤与黑话堆砌，从已知舒适区搭桥跨向未知高杠杆边界；每一篇均有真实可核实的顶会/期刊原典、失效边界反例、跨学科结构同构与 3 道非开放性检验题。**
>
> 完整动态认知画像、答题复盘校准与检验题参考答案见：[profile-and-log.md](profile-and-log.md)

---

## 学习主题与文章目录

| 期号 | 日期 | 文章标题 | 跨学科领域 | 核心机制与关键词 |
| :--- | :--- | :--- | :--- | :--- |
| **Day 1** | 2026-12-23 | [为什么“管得越死”的系统，往往崩得越快？——必要多样性定律、信息论控制极限与结构降维](articles/2026-12-23-requisite-variety-information-limits-of-control.md) | 控制论 × 信息论 × 统计物理/免疫学 | Ashby 必要多样性定律、互信息 $I(D;R)$、Touchette–Lloyd 闭环熵减极限、好调节器定理、多样性放大与衰减 |
| **Day 2** | 2026-12-23 | [为什么“多加一个过滤条件”，反而会把数据结论彻底看反？——因果图、辛普森悖论与对撞偏差](articles/2026-12-23-day2-causal-graphs-collider-bias-simpson-paradox.md) | 统计因果推断 × 图模型（DAG） × 流行病学 | 辛普森悖论、伯克森对撞偏差、Pearl 因果三结构（链/分叉/对撞）、d-分离控制法则、实验后留存偏差 |
| **Day 3** | 2026-12-23 | [为什么大家总在“虚报工时、注水预算、压价博弈”？——机制设计、激励相容与 VCG 外部性定价](articles/2026-12-23-day3-mechanism-design-vcg-incentive-compatibility.md) | 机制设计 × 博弈论 × 组织与广告经济学 | 维克里二价拍卖、占优策略激励相容（DSIC）、Google GSP vs VCG 外部性定价、迈尔森-萨特思韦特不可能性定理 |
| **Day 4** | 2026-12-24 | [为什么手机小喇叭发不出 100 Hz 的男低音，你的大脑却“听见”了？——临界频带、缺失基频、听觉场景分析与感知编码边界](articles/2026-12-24-day4-psychoacoustics-missing-fundamental-auditory-scene-analysis.md) | 心理声学 × 听觉神经科学 × 感知信号编码 | ERB 临界频带、缺失基频与非谐波音高漂移、Bregman 听觉场景分析（ASA）、音素恢复、Pre-echo 与 CMR |
| **Day 5** | 2026-12-24 | [为什么搜推系统不能端到端跑一个大模型，非要拆成“双塔召回 + 精排”？——解耦架构的表达瓶颈、LogQ 负采样陷阱与全链路样本选择偏差（SSB）](articles/2026-12-24-day5-search-recsys-two-tower-bottleneck-ssb-logq.md) | 信息检索（IR） × 推荐系统（RecSys） × 深度学习架构 | Bi-Encoder vs Cross-Encoder、BM25 与稠密实体碰撞、ColBERT 晚交互、In-batch 负采样与 LogQ 纠偏、ESMM 全曝光乘法链 |
| **Day 6** | 2026-12-25 | [为什么 GPT/BERT 能反复训 10 轮，搜推模型一进第 2 轮就当场雪崩？——One-Epoch 现象、大脑“海马体 vs 新皮层”与特征工程隐蔽杀手](articles/2026-12-25-day6-one-epoch-phenomenon-cls-feature-leakage.md) | 推荐系统训练 × 认知神经科学（CLS） × 特征工程 | One-Epoch 单轮过拟合、MEDA 多轮重置 Embedding、海马体 vs 新皮层互补学习、数据时间穿越（Leakage）、训练-推理不一致（Skew） |
| **Day 7** | 2026-12-26 | [为什么“人人都很包容”，最后却长出了最极端的隔离？以及为什么“连接越密”的网络反而越传不动危机？——复杂系统、阈值相变与级联窗口](articles/2026-12-26-day7-complex-systems-threshold-cascades-schelling-watts.md) | 复杂系统 × 统计物理（渗流相变） × 网络动力学 | 谢林隔离相变、Granovetter 阈值多米诺断层、Watts 随机网络级联双相变窗口、Haldane–May 鲁棒但脆弱悖论 |
| **Day 8** | 2026-12-27 | [为什么排第 1 的平庸商品也能骗走最多点击，然后把精排越训越傻？——眼动位置偏差、反事实纠偏（IPS/PAL）与老虎机探索](articles/2026-12-27-day8-position-bias-counterfactual-ips-pal-bandits.md) | 人因工程（眼动） × 因果反事实排序 × 在线序贯决策 | 眼动暴露/信任偏差、跳过上方相对偏好、IPS 逆倾向加权与截断、华为 PAL 位置解耦塔、LinUCB 与汤普森采样 |
| **Day 9** | 2026-12-28 | [为什么“看得越多，视觉神经元反而越沉默”？以及为什么“正常大脑反而更容易被空心面具骗”？——预测加工、残差编码与精度失衡边界](articles/2026-12-28-day9-predictive-coding-residual-brain-precision-weighting.md) | 计算神经科学 × 认知科学 × 信息压缩编码 | Rao & Ballard 视觉预测编码、V1 端抑效应、贝叶斯精度加权（Precision）、空心面具错觉、暗室悖论与主动推理 |
| **Day 10** | 2026-12-29 | [为什么“离线 AUC 涨了 12 个点”，模型上线却被老板叫停？——全局 AUC 骗局（GAUC）、延迟转化“假负样本”与古德哈特定律](articles/2026-12-29-day10-global-auc-trap-gauc-delayed-feedback-goodhart.md) | 信息检索评估 × 生存分析（右删失） × 度量哲学 | 全局 AUC 混比骗局、GAUC 分组加权（DIN 2018）、延迟反馈假负样本与正样本重放（Chapelle 2014）、Hand 2009 AUC 非一致性、古德哈特定律四变体 |
| **Day 11** | 2026-12-30 | [为什么“下重罚、搞一刀切中心化监管”，反而把原本好好的系统彻底管崩了？——奥斯特罗姆公地治理、多中心秩序与“罚款即标价”挤出效应](articles/2026-12-30-day11-ostrom-commons-polycentric-governance-crowding-out.md) | 制度经济学 × 行为博弈论 × 平台与分布式治理 | 公地悲剧外部性算术、奥斯特罗姆公地自治原则（清晰边界/本地互监/阶梯惩罚/多中心嵌套）、制度挤出效应与“罚款即标价”、匿名与不可观测边界 |
| **Day 12** | 2026-12-31 | [为什么用户刚买过机械键盘和婴儿纸尿裤，千万不能把他的历史行为“求平均”？——语境激活记忆、工作记忆极限与序列特征演化（DIN / MIND / SIM）](articles/2026-12-31-day12-context-memory-cowan4-din-mind-sim-sequential-features.md) | 认知心理学 × 搜推特征工程 × Transformer 序列建模 | 潜水员情境依赖记忆（Godden & Baddeley 1975）、Cowan 工作记忆 4±1 极限、Mean Pooling 坍缩 vs DIN 局部激活、MIND 多兴趣胶囊、SASRec 因果自注意力与 SIM 终身序列 |
| **Day 13** | 2027-01-01 | [为什么雄孔雀要长出累死自己的大尾巴，小海龟却会集体爬向高速公路赴死？——障碍原理、红皇后假说与进化陷阱](articles/2027-01-01-day13-evolutionary-biology-handicap-principle-red-queen-trap.md) | 演化生物学 × 博弈信号理论 × 算法抗漂移 | 扎哈维障碍原理与差异成本单交叉（Spence 1973 / Grafen 1990）、红皇后共演化军备竞赛（Van Valen 1973）、进化陷阱与超常刺激（Schlaepfer 2002） |
| **Day 14** | 2027-01-02 | [为什么把“价格 5999 元”和“销量 100 万”直接喂进深度学习，反而打不过树模型？——数值特征编码（AutoDis / PLE）、FM 冷门交叉与 MLP 的“乘法盲区”](articles/2027-01-02-day14-numerical-features-autodis-fm-dcnv2-mlp-multiplication.md) | 搜推特征工程 × 深度学习归纳偏置 × 心理物理学 | 韦伯-费希纳对数缩放、硬分桶 SBD/DBS 死穴、AutoDis 软分桶、周期数值编码（NeurIPS 2022）、FM 冷门组合泛化与 Rendle 2020 / DCN-v2 显式乘法交叉 |

---

## 笔记结构规范

每篇学习笔记统一遵循以下脚手架结构：
1. **ZPD 坐标**：明确所属学科、动态难度与跨领域搭桥路径；
2. **反直觉案例与核心反问**：以可核实的真实实验或工业事故制造认知冲突；
3. **核心原理拆解（脚手架递进）**：从直觉模型到核心机制，重点标定**失效边界与反例**及现场诊断检核动作；
4. **跨学科联想与迁移**：建立至少 2 条深层结构同构，并诚实指出类比失效之处；
5. **真实可核实的参考来源**：全部附可点击 DOI / arXiv / 顶级会议期刊原链；
6. **核心原理理解度检验**：3 道非开放性检验题，确保知识内化而非“看懂错觉”。
