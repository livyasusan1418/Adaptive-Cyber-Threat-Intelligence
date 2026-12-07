# Experimental Results and Performance Analysis

This folder contains experimental results, training graphs and model performance comparisons generated during Capstone Review 1.

## Model Performance Comparison

Results obtained on the separate NSL-KDD test dataset:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Random Forest | 77.11% | 96.77% | 61.86% | 75.47% |
| ANN | 79.01% | 92.77% | 68.47% | 78.79% |
| Hybrid Autoencoder-ANN | 79.12% | 92.79% | 68.65% | 78.91% |

## Experimental Findings

- The hybrid model achieved the highest accuracy.
- Random Forest achieved the highest precision.
- The hybrid model achieved the highest recall and F1-score.
- Hybrid feature fusion showed a small improvement over the standard ANN.

## Result Files

- ann_accuracy_graph.png
- ann_loss_graph.png
- ann_training_history.csv
- random_forest_comparison.png
- random_forest_performance.csv
- final_model_comparison.png
- final_model_comparison.csv

## Future Evaluation

- Adaptive threshold performance
- False alarm reduction
- Modern cybersecurity dataset evaluation
- Integrated system performance testing

## Conclusion

The initial experimental results support further investigation of the hybrid deep learning approach. Additional validation is required before real-world deployment.
