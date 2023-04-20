## Welcome to the Federated Learning wiki!

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e9/Federated_learning_%28centralized_vs_decentralized%29.png/800px-Federated_learning_%28centralized_vs_decentralized%29.png" width=800>

****

### What is Federated Learning

[Federated Learning (FL)](https://en.wikipedia.org/wiki/Federated_learning) is a machine learning technique that trains a model on a set of decentralized data without the need to share the data. This is done by having each device train a local model on its own data, and then sending the updates to a central server. The central server then aggregates the updates and sends the updated model back to the devices. This process is repeated until the model converges.

FL has a number of advantages over traditional machine learning techniques:

* _Privacy_: FL protects the privacy of the data, as the data is never shared with the central server.
* _Efficiency_: FL is more efficient than traditional machine learning techniques, as the model is trained on the devices themselves, which can save on bandwidth and computing costs.
* _Scalability_: FL is more scalable than traditional machine learning techniques, as it can be used to train models on large datasets that would be too large to fit on a single device.

FL has a number of potential applications in healthcare, including:

* [_Personalized medicine_](https://en.wikipedia.org/wiki/Personalized_medicine): FL can be used to train personalized medicine models that can recommend the best treatment options for individual patients.
* [_Fraud detection_](https://en.wikipedia.org/wiki/Insurance_fraud): FL can be used to train fraud detection models that can identify fraudulent claims and prevent fraud.
* [_Disease prediction_](https://en.wikipedia.org/wiki/Predictive_medicine): FL can be used to train disease prediction models that can identify patients who are at risk of developing a disease.
* [_Drug discovery_]: FL can be used to train drug discovery models that can identify new drugs and treatments for diseases.

FL is a promising new technology that has the potential to revolutionize healthcare by improving the accuracy, efficiency, and scalability of machine learning models.

****

### Most popular algorithms used in Federated Learning

Some of the most popular federated learning algorithms used currently:

* _Federated Averaging (FedAvg_): FedAvg is a simple and efficient algorithm for federated learning. It works by having each client train a local model on its own data, and then sending the updates to a central server. The central server then aggregates the updates and sends the updated model back to the clients. This process is repeated until the model converges.
* _Federated Stochastic Gradient Descent (FedSGD)_: FedSGD is a more sophisticated algorithm for federated learning. It works by having each client train a local model using [stochastic gradient descent](https://en.wikipedia.org/wiki/Stochastic_gradient_descent). The local models are then aggregated at the central server using a weighted average. This process is repeated until the model converges.
* _Federated Adam_: Federated Adam is a variant of [Adam](https://en.wikipedia.org/wiki/Stochastic_gradient_descent#Adam) that is designed for federated learning. It works by having each client train a local model using Adam. The local models are then aggregated at the central server using a weighted average. This process is repeated until the model converges.
* _CryptoNets_: CryptoNets is a federated learning algorithm that uses [cryptography](https://en.wikipedia.org/wiki/Cryptography) to protect the privacy of the data. It works by encrypting the data before it is sent to the central server, and then decrypting it after it is received. This helps to protect the privacy of the data, as it cannot be read by anyone who does not have the decryption key.
* _FL-PI_: FL-PI is a federated learning algorithm that uses [differential privacy](https://en.wikipedia.org/wiki/Differential_privacy) to protect the privacy of the data. Differential privacy is a technique that adds noise to the data, making it difficult to identify individual data points. This helps to protect the privacy of the data, as it cannot be used to identify individual users.

These are just a few of the many federated learning algorithms that are available. The choice of algorithm will depend on the specific application and the available resources.

****
## General References

* [An Introduction to Federated Computation](https://dl.acm.org/doi/pdf/10.1145/3514221.3522561). Akash Bharadwaj & Graham Cormode. SIGMOD '22, ACM.
* [Federated Machine Learning: Concept and Applications](https://dl.acm.org/doi/pdf/10.1145/3298981). Qiang Yang, Yang Liu, Tianjian Chen, and Yongxin Tong. 2019. ACM Trans. Intell. Syst. Technol. 10, 2, Article 12 (January 2019).
* [Federated Learning for Healthcare Domain - Pipeline, Applications and Challenges](https://dl.acm.org/doi/pdf/10.1145/3533708). Madhura Joshi, Ankit Pal, and Malaikannan Sankarasubbu. 2022. ACM Trans. Comput. Healthcare 3, 4, Article 40 (October 2022).

***

Created: 04/20/2023 (C. Lizarraga); 
Last update: 04/20/2023 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">


