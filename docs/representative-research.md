# 可信机器学习：代表研究与截至2026-10-02的可核实线索

本表同时保留经典与近期研究，不声称穷尽或未知SOTA。正式发表、预印本首发、修订与录用分别写明。方法解释只来自官方论文/会议页面、论文PDF及必要正文段落，不依赖自动生成的论文摘要网站。

| 研究与一手来源 | 时间与发表状态 | 读懂什么 | 本次证据层级与边界 |
|---|---|---|---|
| [Madry等：Towards Deep Learning Models Resistant to Adversarial Attacks](https://arxiv.org/abs/1706.06083) | 首发2017-06-19；ICLR 2018正式 | 最小最大鲁棒优化、PGD | 已读官方PDF第2节；实验攻防与求解全局最坏点有区别 |
| [Guo等：On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a.html) | ICML 2017正式 | 温度缩放、可靠性图和ECE | 已读官方PDF校准方法/实验段落；温度缩放不改变argmax但不保证分布漂移后仍校准 |
| [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) | 首发2023-07-27；本次采用预印本版本页 | 语言模型的离散提示攻击与迁移 | 官方摘要；本次不展开攻击生成操作，迁移结果仅对文中模型有效 |
| [Arondight](https://arxiv.org/abs/2407.15050) | 首发2024-07-21；官方页标注将发表于ACM MM 2024 | 多模态红队及覆盖问题 | PDF第3—7页；图文联合测试，历史服务版本与评分器限制 |
| [CALM](https://ojs.aaai.org/index.php/AAAI/article/view/34991) | AAAI 2025正式；官方网页出版日期2025-04-11 | 黑盒审计、token级探索奖励 | PDF第4—7页；优化审计工具，不直接修复目标LLM |
| [JBShield](https://www.usenix.org/conference/usenixsecurity25/presentation/zhang-shenyi) | USENIX Security 2025正式；会议2025-08-13至15 | 隐藏表示概念与检测/干预 | PDF第5—9页；需要内部表示及校准样本，与黑盒路线条件不同 |
| [Revisiting Uncertainty Estimation and Calibration of Large Language Models](https://arxiv.org/abs/2505.23854) | 首发2025-05-29；本次按预印本标识 | LLM不确定性与校准的专门问题 | 官方页面已核验；未逐节阅读全文，不列具体结果 |
| [SMART：Sample Margin-Aware Recalibration of Temperature Scaling](https://arxiv.org/abs/2506.23492) | 首发2025-06-30；v2修订2026-08-26；本次按预印本标识 | 前两logit间隔和样本温度 | 官方摘要：低维信号与SoftECE；未复现全部实验，不采信“最佳”的泛化说法 |
| [Confidence Calibration under Ambiguous Ground Truth](https://arxiv.org/abs/2603.22879) | 首发2026-03-24；预印本 | 从多数票转向标注者标签分布 | 已读[HTML第VI节](https://arxiv.org/html/2603.22879v1)及实验说明；真实人类分歧与合成医学标注需区分 |
| [DEFUSE](https://arxiv.org/abs/2608.25851) | 首发2026-08-26；官方标注ACM Multimedia 2026录用 | 生成先验辅助编码器后门检测 | 已读[HTML第3—4节](https://arxiv.org/html/2608.25851v1)相关段落；参考编码器与生成模型也是前提 |

## 由基础到前沿，问题如何变化

传统对抗研究把输入限定在范数球内；多模态模型把攻击入口扩展到图像、文字与二者结合，动作模型又涉及控制可靠性。定义越宽，越需要精确说明“允许修改什么”。校准从全局单温度发展到样本信号，同时重新检查标签本身是否唯一；增大校准器容量不能自动修复错误评价目标。后门检测借助生成先验重建可疑表示，研究重点从一个分类头扩大到可被多任务共享的编码器。

上述是基于所列工作的整理与推断，不是作者共同宣称的一条统一路线。鲁棒性、校准、遗忘和红队可共享表示工具，但评测终点不同。

## 核心方法已读与在线补充

| 论文 | 阅读位置 | 核验的方法/实验 | 尚未覆盖 |
|---|---|---|---|
| [Arondight](../papers/P015.md) | PDF第3—7页 | 自动图文提示、强化学习、熵/新颖性；自动评分和人工评估 | 全部模型附录、当前在线服务更新 |
| [JBShield](../papers/P036.md) | PDF第5—9页 | 成对表示差、秩1 SVD、双概念检测与表示操作；五开放模型和九类攻击设置 | 全部自适应攻击、完整无害能力检验 |
| [CALM](../papers/P044.md) | PDF第4—7页 | PPO、策略覆盖近似、token内在奖励；任务目标与消融 | 全部奖励实现与附录推导 |
| [ERL-MR](../papers/P014.md) | PDF第3—6页 | 欧拉复数特征、MMC相位/分类损失；融合方案比较 | 不视为对抗安全或概率校准证据；全部附录未读 |
| [模糊真值校准](../papers/P060.md) | arXiv v1正文方法与实验段落，PDF第4—10页 | 软分布目标、MCTS与单参数表达限制 | 未复现；理论结论依简化假设 |
| [DEFUSE](../papers/P052.md) | arXiv v1第3—4节，PDF第3—7页 | 编码表示条件重建、语义空间比较和威胁模型 | 未核验全部攻击表格与消融 |

fulltext表示已阅读与方法、评测相关的正文，不表示覆盖全部证明、附录或已复现实验。题名、摘要与正文三类证据保持区分。

## 元数据与数字的核验说明

1. **Arondight日期不能混用。** 官方arXiv首发2024-07-21；会议出版时间与预印本首发不同。官方页面保留“将发表于ACM MM 2024”备注，本次没有把备注强行解释为某日已正式出版。
2. **Arondight结果必须绑定场景与版本。** 官方摘要给84.5%，PDF第7页正文另有87.21%，表5另有75%的平均数。不同评测设置和版本不能随意汇总；本综述避免用单个数字排名模型，需查原表定义后才引用。
3. **SMART版本变化。** 首发为2025-06-30，v2修订为2026-08-26。比较早期与修订方法时须同时记录版本号与日期。
4. **模糊真值研究的医学标注。** CIFAR-10H和ChaosNLI有真实人类分歧；ISIC 2019/DermaMNIST使用临床启发的合成标注，不可称为真实多医师试验。
5. **阅读层级仍需区分。** 核心论文的正文范围见上表，其余条目保留摘要层级。共同作者参与的论文不能归为某个人独立完成的设计。
6. **ACM入口限制。** Arondight DOI为10.1145/3664647.3681379，直接获取返回403，因此本次使用可读arXiv状态备注和正文方法正文；未核对正式出版日，不能把403解释成论文未发表。

## 三个可检验的研究切口

以下为自己的研究假设，尚未验证：标注歧义与分布漂移同时存在时，校准器拟合目标可能比容量更重要；表示方向防御对语言或模型版本变化可能敏感；红队提示多样性与失败机制多样性可能并不一致。每个问题可先产出评测方案、控制变量和失败判据，再讨论新算法。

## 扩展代表文献与版本

本表列出直接论文来源与版本状态。录用声明与正式出版分别记录。

| 论文 | 已核验来源 | 发表与版本状态 | 阅读依据 |
|---|---|---|---|
| [DEFUSE: Generalizable Backdoor Defense for Self-Supervised Encoders with Generative Priors](../papers/P052.md) | [直接来源](<https://arxiv.org/abs/2608.25851v1>) | arXiv 作者备注：Accepted at ACM Multimedia 2026；录用声明已核，未独立核会议正式出版日期。 | fulltext |
| [Confidence Calibration under Ambiguous Ground Truth](../papers/P060.md) | [直接来源](<https://arxiv.org/abs/2603.22879v1>) | 已核 arXiv 预印本；官方摘要页未见会议/期刊发表声明，本次未确认正式发表。 | fulltext |
| [Robust Bimanual Vision-Language-Action Models via Embarrassingly Simple Modality Masking](../papers/P053.md) | [直接来源](<https://arxiv.org/abs/2608.22419v1>) | 已核 arXiv 预印本；官方摘要页未见会议/期刊发表声明，本次未确认正式发表。 | abstract |
