# 节点级 `X_r` 模式到 `H_r` 表示空间映射说明（v2）

这版图像使用显式宋体字体文件 `C:\Windows\Fonts\simsun.ttc` 重新导出，修复了旧版图中的中文乱码与 PDF 显示问题。

## 图像

节点级 PCA 论文版：

![node pca paper v2](/C:/Users/A/Desktop/时空数据预测源代码/ST-SSDL/ST-SSDL/model_PEMSBAY/analysis_xr_pattern_repr_association_metrla_decor1/hr_repr_node_mapping_with_xr_prototypes_pca_paper_v2.png)

节点级 t-SNE 论文版：

![node tsne paper v2](/C:/Users/A/Desktop/时空数据预测源代码/ST-SSDL/ST-SSDL/model_PEMSBAY/analysis_xr_pattern_repr_association_metrla_decor1/hr_repr_node_mapping_with_xr_prototypes_tsne_paper_v2.png)

对应 PDF：

- [hr_repr_node_mapping_with_xr_prototypes_pca_paper_v2.pdf](/C:/Users/A/Desktop/时空数据预测源代码/ST-SSDL/ST-SSDL/model_PEMSBAY/analysis_xr_pattern_repr_association_metrla_decor1/hr_repr_node_mapping_with_xr_prototypes_pca_paper_v2.pdf)
- [hr_repr_node_mapping_with_xr_prototypes_tsne_paper_v2.pdf](/C:/Users/A/Desktop/时空数据预测源代码/ST-SSDL/ST-SSDL/model_PEMSBAY/analysis_xr_pattern_repr_association_metrla_decor1/hr_repr_node_mapping_with_xr_prototypes_tsne_paper_v2.pdf)

## 解释

这两张图展示的是**节点级** `X_r` 残差模式在 `H_r` 表示空间中的映射关系。做法是先对每个 `(sample, node)` 的 `X_r` 时间窗口聚成 6 个模式，然后把对应的节点级 `H_r` 投影到二维空间。左侧散点和右侧原型曲线使用完全相同的颜色，因此同一种颜色表示同一种残差模式；右侧每条曲线就是该模式对应的 `X_r` 聚类中心。

从图中可以直观看到，不同 `X_r` 模式在 `H_r` 空间中具有相对稳定的区域分布。同一模式的节点级样本不会完全随机散开，而是更倾向于落在相近的位置，这说明 `H_r` 保留了节点级残差模式的类别结构。同时，若干模式之间仍然存在部分重叠，这表明 `H_r` 学到的并不是刚性离散分区，而更像是一个带有局部连续性的残差模式流形。

可直接用于论文的小节表述：

> To visualize how node-level residual patterns are organized in the residual representation space, we cluster node-level `X_r` windows into six modes and project the corresponding `H_r` representations into two dimensions. Each color consistently denotes the same residual mode, and the prototype curve of that mode is shown on the right. The results indicate that node-level samples sharing similar residual patterns tend to occupy nearby regions in the `H_r` space, suggesting that `H_r` preserves residual mode structure rather than serving as an unorganized magnitude code. At the same time, partial overlap among nearby modes reveals that the learned space is better interpreted as a structured residual manifold than as a rigid one-to-one partition of raw residual curves.
