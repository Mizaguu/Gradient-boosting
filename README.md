Gradient Boosting is a powerful ensemble technique that, like AdaBoost, builds models one after another. However, it uses a different approach to correct previous mistakes:

Residual Learning: Instead of changing the weights of misclassified data points, it fits the new model to the residual errors (the difference between the predicted and actual values) of the previous model.

Gradient Descent: It uses a gradient descent algorithm to minimize the "loss" (the error). Each new tree "steps" in the direction that reduces the loss the most.
+1

Sequential Improvement: Each new tree is added to the ensemble to compensate for the shortcomings of all previous trees combined.

Shrinkage (Learning Rate): To prevent overfitting, each tree's contribution is scaled by a learning rate (alpha), ensuring the model learns slowly and generalizes better
